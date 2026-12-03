# Governance Validation

How can a validator verify that Cardano governance authorized an application action
when its script context describes only the current transaction? Cardano governance can
ratify and enact changes to protocol parameters, including Plutus cost models. An
application registers a proposed action alongside a target cost model. A later
transaction **records passage** by proving that the model is in effect. This creates
a one-use approval that a separate transaction can consume to execute the action.
[Cardano governance actions and enactment][cip-1694]

## What counts as approval

A cost model is an ordered collection of integers used to calculate script execution
costs. The proposer selects one entry for a Plutus language and requests an increase
or decrease of exactly one, preserving every other entry. A shared registry pairs
that **complete target model** with the application action. Each entry names a stable
withdrawal script recognized by the governed contract and a proposal-specific
withdrawal script. The second hash commits to the action's rules and any parameters
applied to that script.

**The proof establishes which cost model is live.** Treating one registry as canonical
is a social assumption. Governance participants must recognize it and review the
application action along with the change to execution costs. A different governance
action that enacts the identical model supplies the same evidence. A difference at any
other index prevents a match, even if the selected entry has the requested value.
Identifying a particular governance action ID or its voting history would require
separate evidence.

```mermaid
flowchart TD
    S["Submit the registry entry and governance action together"] --> A["Active proposal"]
    A -->|Prove the target model before expiry| P["Approval UTxO"]
    P -->|Burn the approval and run both scripts| F["Application action executed"]
    A -->|Remove the entry after expiry| E["Proposer reimbursed"]
```

## Submit the proposal

Initialize the registry by consuming a designated one-time input to mint its root NFT.
Each active entry is keyed by a cost-model index. Insertion consumes and recreates
the preceding registry UTxO and creates a proposal UTxO. The ordered registry admits
at most one active proposal per index.

In that **same transaction**, submit one CIP-1694 governance action whose sole protocol
parameter update is the cost model for the selected language. The proposal datum records
the proposer, both withdrawal script hashes, the deadline, the requested entry value and
two CBOR fragments. The prefix contains the array header and all complete integers
before the selected index. The suffix contains the entries after it. The builder
supplies the current entry value in the minting redeemer so the validator can
reconstruct both models.

```text
baseline model = prefix || CBOR(current value)   || suffix
target model   = prefix || CBOR(requested value) || suffix
```

Check that the array includes the selected index and that the prefix ends after exactly
that many integers. Verify the one-unit difference and compare the reconstructed
target with the model in the governance action. Authenticate the **baseline** against
the submitting transaction's language view using the hash checks below. The proposal
procedure establishes what governance is being asked to change. The baseline proof
establishes the starting point for that change. The governance deposit's return
credential must match the proposer's staking credential.

### Proposal expiry

At submission, the registry checks that the deadline in the proposal datum equals the
upper bound of the transaction's validity interval plus the configured lifespan. The
submission interval spans at most ten minutes. The lifespan should cover the ratification
period plus an epoch for enactment and recording passage, with time for any expected
delays. Each proposal keeps the deadline recorded at submission.

**Design weakness.** The registry verifies the configuration NFT in a reference input
and reads the lifespan from that output's inline datum. It trusts that integer without
checking it against the ledger's governance-action lifetime. While a multisig controls the
configuration UTxO, its quorum can change the lifespan for new proposals. If the
lifespan is too short, a proposal can expire before passage can be recorded. If it is
too long, the proposal can reserve its cost-model index beyond the intended window,
and a later enactment of the same complete model can still count as passage.

CIP-212 is a pending proposal to address this weakness. A transaction could list the
expected governance action ID in `required_enactments`. For a transaction marked
valid, the ledger would check the list in phase 1 against its record of actions
enacted since activation. A contract could then check for the expected ID in Plutus
`TxInfo` and prove passage without relying on a multisig-set lifespan or a cost-model match.
[Plutus Core Required Governance Enactments][cip-212]

## Authenticate the live cost model

When the ledger validates a Plutus transaction, it calculates a **script-data hash**
using the redeemers, any datum witnesses, and the language views for the scripts being run.
A language view includes that language's live cost model. The transaction body commits
to the hash in field `11`. Plutus receives the transaction ID in its context. A validator
can therefore verify the following two equalities from the transaction's CBOR bytes.
[Conway script-data hash and language views][ledger-hash]

```text
BLAKE2b-256(redeemer bytes || datum witness bytes || language view bytes) = claimed script-data hash
BLAKE2b-256(reconstructed body with that hash in field 11)                = transaction ID from context
```

The builder puts the claimed hash in the new proposal's inline datum at submission and
in the new approval's inline datum at passage. The first equality checks the supplied
model against that claim. The second binds the claim to the body the ledger actually
validated. A builder who supplies different data and computes a matching first hash
would also have to reproduce the ledger-supplied transaction ID.

### Reconstruct the script-data hash

| Input to the hash | Submission | Recording passage |
| --- | --- | --- |
| Redeemers (witness-set field `5`) | Read each purpose and its data from the context. The builder supplies the context position, ledger pointer index, and declared memory and CPU budget for each entry. Derive the pointer tag from the purpose. | Reconstruct exactly three entries. The predecessor and proposal spends use the registry's fixed spending redeemer and the two supplied spending indices. The registry mint uses the current mint redeemer at mint index zero. The builder supplies all three budgets. |
| Redeemer encoding | Use the builder's encoding flag and ledger pointer order (tag, then index). Ledger list entries encode `[tag, index, data, [memory, steps]]`. Ledger map entries map `[tag, index]` to `[data, [memory, steps]]`. | Use the declared list or map form for the three entries. The choice affects the bytes even when the redeemer values agree. |
| Datum witnesses (witness-set field `4`) | Outputs that carry data use inline datums. The absent witness field contributes zero bytes. | Same. The new approval's inline datum is encoded in the body output. |
| Language views | Encode the **baseline** model under ledger language ID `2` for Plutus V3. The builder supplies the IDs and complete CBOR values of any other supported languages in use. Encode the map in canonical order. | Encode the **target** model recovered from the authenticated active entry. This transaction shape executes only Plutus V3 scripts. |

### Reconstruct the transaction body

The following keys are decimal Conway body keys. The validator uses the fields visible
in its context and the builder supplies values or exact CBOR fragments for fields the
context omits. The transaction-ID comparison authenticates the assembled bytes, including
the opaque fragments. [Conway transaction-body layout][ledger-body]

| Body field | Source of its encoded value | Submission and passage |
| --- | --- | --- |
| `0` spending inputs, `18` reference inputs | Encode the transaction ID and output index of each context input in ledger order, with the set tag. | Both use the input references. Resolved outputs are available for on-chain checks. |
| `1` outputs, `2` fee | Encode the ordered context outputs and fee. Use the deployment's network tag when rebuilding addresses. | Both use two-element arrays for datum-free outputs and maps for inline-datum outputs. |
| `3` upper validity slot, `8` lower validity slot | The context exposes a time interval. The builder supplies the actual slot integers from the body. | Submission includes both bounds. Passage includes the upper slot. |
| `4` certificates, `19` voting procedures | The context establishes whether each collection is present. The builder supplies its complete encoded value when present. | Optional at submission. Omitted at passage. |
| `5` withdrawals, `21` current treasury value, `22` treasury donation | Rebuild withdrawals from context credentials and amounts using the network tag. Read the treasury values from the context. | Included at submission when present. Omitted at passage. |
| `7` auxiliary-data hash | The builder supplies the optional hash. | Optional at submission. Omitted at passage. |
| `9` mint, `14` required signers | Read asset quantities and required signer key hashes from the context. | Both contain registry minting or burning. Submission includes signers when present. The passage body includes field `14`. |
| `11` script-data hash | Insert the hash verified against the new output datum. | Baseline proof at submission, target proof at passage. |
| `13` collateral inputs, `16` collateral return, `17` total collateral | The builder supplies the encoded field values. Insert those bytes verbatim. | All three fields occur in both supported body shapes. |
| `20` proposal procedures | Rebuild the one parameter-change procedure from the deposit, return credential, optional previous governance-action ID, verified target model and optional guardrails policy. The builder supplies the proposal metadata anchor's URL and data hash. | Required at submission. Omitted at passage. |

Byte-for-byte reproduction depends on the transaction shape. This profile uses
shortest-form CBOR headers, tagged sets, Shelley-format addresses, and ordinary outputs
with no attached reference script. It omits the optional body network-ID field `15`.
Datum-hash ordinary outputs, datum witnesses, and the legacy Plutus V1 language-view
encoding fall outside the supported shapes. A builder using a different body layout
needs a verifier that can reproduce that layout.

## Record passage, finalize, or remove an expired entry

**Record passage.** Once governance enacts the target, use a transaction whose entire
validity interval falls before the deadline. Repeat the two hash checks with the complete
target model. Remove the active entry, reconnect the registry, burn its node token,
and mint one approval token under the registry policy. Put it at the proposal's script
address in a separate UTxO carrying at least the removed entry's ADA. The token name
binds the stable withdrawal script's hash, and the datum retains the proposer and the
proposal-specific script hash. Approvals for the same governed contract can share a
token name. Each approval output carries its own final action. Removing the active
entry frees the cost-model index immediately.

**Finalize.** Anyone can submit a finalization transaction, including after the original
deadline. It must consume the approval UTxO, burn its token, and reimburse the proposer
with an ADA-only output covering at least the ADA held in the approval UTxO. Two
distinct withdrawal scripts must execute in this transaction.

- The governed contract delegates its spend to its **stable withdrawal script**. That
  script verifies the recognized registry policy is finalizing and burning an approval
  whose token name identifies this contract's withdrawal script.
- The **proposal-specific withdrawal script** enforces the application action against
  the actual inputs and outputs. A valid approval can therefore authorize only the
  transition that this script accepts.

Include both registered script credentials in the transaction's withdrawals. The ledger
requires both scripts to succeed even for zero-amount withdrawals. The application
keeps its assets at its own contract and enforces its state invariants there. The
approval UTxO preserves the passage proof across later changes to the live cost model.

**Expire.** Once the deadline passes, anyone can remove an entry still in the active
registry and reimburse its proposer from the entry's ADA. This also covers enactments
whose passage was never recorded in time. Cardano handles the governance-action deposit
separately through its return credential.

## Example implementation in Aiken

At revision `808d7df`, `governance_validation` implements the registry and both hash
checks. After `Init` creates the registry, its four transitions are `AddProposal`,
`MintPassedProposal`, `FinalizePassedProposal` and `RemoveExpiredProposal`.
The approval token's name is the bytes of `PASS` followed by the stable withdrawal
script's hash. The passed-proposal datum carries the proposal-specific script hash.
[Registry and proof implementation][implementation] ·
[CBOR and language-view serialization][serialization] · [Governed contract example][subject]

The `governance_parameters` multisig sets the initial lifespan in the UTxO carrying
the `GOV_ACTION_LIFESPAN` NFT. Its quorum can update the datum while the NFT is held
there. The controller accepts any integer.
[Lifespan controller][lifespan-controller] · [Lifespan tests][lifespan-tests]

The signed SanchoNet example uses application fee doubling as its final action. Its
Plutus V3 cost model has 350 entries. Index 294 changes from 1,964,219 to 1,964,220.
The identifiers and hashes below show their first 16 hexadecimal digits. The linked
records include the complete signed CBOR. [Fee-doubling withdrawal script][fee-action]

| Transaction | What to check in the signed bytes |
| --- | --- |
| [11. Submission][submit] · `d4d7889e83c7bf64` | Body field `20` contains the target model. Witness-set field `5` uses list encoding. Hashing those redeemers with the **baseline** view produces body field `11`, `8fceabbcd632fe38…`. The registry creates the active proposal. |
| [12. Passage][pass] · `bff3d1434a69188c` | Consumes transaction 11's proposal at output 1. The spend pointers are `(0,0)` and `(0,1)`. The mint pointer `(1,0)` declares `[1559000, 572538462]` memory units and steps. With the **target** view, field `11` is `87c9311a1fe8790f…`. Field `9` burns the node token and mints the approval. |
| [13. Finalization][finalize] · `01e676bc9bd52f03` | Consumes transaction 12's approval at output 1. Body field `9` burns the approval and field `5` contains both withdrawals. The application output carries the authenticated configuration NFT and the new 2,000,000-lovelace fee, double the previous 1,000,000. |

To reproduce the first two proofs, take the original encoded redeemer collection from
witness-set field `5`. Neither record has datum witnesses. Append the canonical
language-view map with the V3 model under key `2` and hash the concatenation. For
transaction 11, take the proposed model from its proposal procedure (protocol-parameter
key `18`) and restore entry 294 to the current value carried by its minting redeemer.
Use the proposed model as-is for transaction 12. Compare each digest with the one
in output 1's inline datum and insert it in body field `11`. Hash each reconstructed
body to reproduce its transaction ID. Swapping the two models changes the digests.
For transaction 13, hash the body from the signed CBOR and inspect the burn and both
withdrawals in that body.

[cip-1694]: https://cips.cardano.org/cip/CIP-1694
[cip-212]: https://github.com/cardano-foundation/CIPs/pull/1326
[ledger-body]: https://github.com/IntersectMBO/cardano-ledger/blob/1210d37fe6bdef32e85179ae08b7e1e8cfd75273/eras/conway/impl/cddl/data/conway.cddl#L107-L128
[ledger-hash]: https://github.com/IntersectMBO/cardano-ledger/blob/1210d37fe6bdef32e85179ae08b7e1e8cfd75273/eras/conway/impl/cddl/data/conway.cddl#L553-L582
[implementation]: https://github.com/Anastasia-Labs/aiken-design-patterns/blob/808d7dfec9571671567b862fb1c78d5e31ac6d57/lib/aiken-design-patterns/governance-validation.ak
[lifespan-controller]: https://github.com/Anastasia-Labs/aiken-design-patterns/blob/808d7dfec9571671567b862fb1c78d5e31ac6d57/validators/governance-validation.ak#L185-L229
[lifespan-tests]: https://github.com/Anastasia-Labs/aiken-design-patterns/blob/808d7dfec9571671567b862fb1c78d5e31ac6d57/validators/tests/contracts/governance-validation/parameters.ak#L916-L954
[serialization]: https://github.com/Anastasia-Labs/aiken-design-patterns/blob/808d7dfec9571671567b862fb1c78d5e31ac6d57/lib/aiken-design-patterns/transaction-serialization.ak#L38-L148
[subject]: https://github.com/Anastasia-Labs/aiken-design-patterns/blob/808d7dfec9571671567b862fb1c78d5e31ac6d57/validators/examples/governance-validation.ak#L34-L97
[fee-action]: https://github.com/Anastasia-Labs/aiken-design-patterns/blob/808d7dfec9571671567b862fb1c78d5e31ac6d57/validators/examples/governance-validation.ak#L158-L204
[submit]: https://github.com/Anastasia-Labs/aiken-design-patterns/blob/808d7dfec9571671567b862fb1c78d5e31ac6d57/GOVERNANCE_VALIDATION_SANCHONET_E2E_TRANSACTIONS.md#11-submit-the-cost-model-governance-proposal
[pass]: https://github.com/Anastasia-Labs/aiken-design-patterns/blob/808d7dfec9571671567b862fb1c78d5e31ac6d57/GOVERNANCE_VALIDATION_SANCHONET_E2E_TRANSACTIONS.md#12-mint-the-passed-proposal-state
[finalize]: https://github.com/Anastasia-Labs/aiken-design-patterns/blob/808d7dfec9571671567b862fb1c78d5e31ac6d57/GOVERNANCE_VALIDATION_SANCHONET_E2E_TRANSACTIONS.md#13-finalize-the-passed-proposal-and-double-the-fee
