# Proxy / Dynamic Parameters

Changing a parameter embedded in a spending validator changes its script hash. Funds
already locked at the original address still have to satisfy the original validator.
A protocol can make selected parameters updatable by giving that validator a stable
identifier for the configuration it should read. The same mechanism lets a validator
act as a proxy when the configuration identifies which script should enforce an
operation.

## Reading and updating parameters

Mint one configuration NFT under a one-shot policy and parameterize the target
validator with its **asset class** (policy ID and token name). Place the NFT in a
UTxO with the current parameters in its inline datum. The NFT identifies the
authoritative configuration. The output's payment credential determines who can
change it.

For an ordinary operation, the transaction builder includes the UTxO as a reference
input. The target validator verifies the asset class and quantity, decodes the datum
using the protocol's schema, and applies the parameters to the operation. Many
transactions can read the same configuration because a reference input is available
to scripts without being spent. [Reference inputs (CIP-31)][reference-inputs] ·
[Inline datums (CIP-32)][inline-datums]

In Plinth, the target can call `readParameters nft (txInfoReferenceInputs info)` at
its expected parameter type. It rejects the operation if the lookup or decoding
returns `Nothing`.

```haskell
{-# INLINABLE readParameters #-}
readParameters :: FromData params => AssetClass -> [TxInInfo] -> Maybe params
readParameters _ [] = Nothing
readParameters nft (ref : refs)
  | assetClassValueOf (txOutValue output) nft == 1 =
      case txOutDatum output of
        OutputDatum (Datum raw) -> fromBuiltinData raw
        _                       -> Nothing
  | otherwise = readParameters nft refs
  where
    output = txInInfoResolved ref
```

An authorized update spends the configuration UTxO and creates a successor with
the same NFT and the new datum. Each subsequent transaction references that
successor. The protocol defines which changes are permitted and which datum
schema the deployed validators can read.

## Delegating validation through a proxy

A parameter can be a script hash. A spending validator acts as a proxy by reading
the active hash from the authenticated datum and requiring the selected script to
validate the operation in the same transaction. For example, it can look up a
withdrawal redeemer for that script credential and check that the redeemer
identifies the input being spent and the requested action. The withdrawal validator
checks the transaction against the rules for that action.
[Plinth and Plutarch delegation examples][delegation]

To upgrade the rules, prepare the replacement validator and authorize an update to
the hash in the configuration. For a withdrawal validator, register its credential
before activating it. The next spend from the proxy, including a spend of funds
locked before the upgrade, must satisfy the newly selected validator.

## From multisig control to governance

At launch, a multisig is a practical way to give a protocol updatable parameters.
A quorum of operators can approve changes while the protocol is gaining adoption.
When the community is ready to govern updates, the quorum spends the configuration
UTxO and sends the **same NFT, with the current parameters**, to a governance-controlled
validator. Consumers know the NFT's asset class, so they can authenticate the
configuration at its new address.

For subsequent updates, the governance validator requires evidence of an enacted
decision and checks that the successor output implements the authorized change.
[Governance Validation](../governance-validation/README.md) walks through one such proof.

## Example implementation in Aiken

The Aiken library's `multisig_parameters` demonstrates quorum-controlled updates
and transfer of the configuration NFT to another validator. [Multisig parameters][multisig]

Its `governance_validation` implementation associates a proposed application
change with a Cardano governance action that increments or decrements a single
Plutus cost-model entry by one. Matching the complete enacted model before expiry
provides the approval signal for the registered proposal. In the SanchoNet example,
the action authorized at finalization doubles an application fee.
[Governance validation][governance] · [Fee-change example][fee-change] ·
[SanchoNet transaction record][sanchonet]

[reference-inputs]: https://cips.cardano.org/cip/CIP-0031
[inline-datums]: https://cips.cardano.org/cip/CIP-0032
[delegation]: ../../../merkelized-validators/merkelized-validators.md
[multisig]: https://github.com/Anastasia-Labs/aiken-design-patterns/blob/808d7dfec9571671567b862fb1c78d5e31ac6d57/lib/aiken-design-patterns/multisig-parameters.ak#L72-L110
[governance]: https://github.com/Anastasia-Labs/aiken-design-patterns/blob/808d7dfec9571671567b862fb1c78d5e31ac6d57/lib/aiken-design-patterns/governance-validation.ak#L3-L35
[fee-change]: https://github.com/Anastasia-Labs/aiken-design-patterns/blob/808d7dfec9571671567b862fb1c78d5e31ac6d57/validators/examples/governance-validation.ak#L158-L204
[sanchonet]: https://github.com/Anastasia-Labs/aiken-design-patterns/blob/808d7dfec9571671567b862fb1c78d5e31ac6d57/GOVERNANCE_VALIDATION_SANCHONET_E2E_TRANSACTIONS.md#environment-summary
