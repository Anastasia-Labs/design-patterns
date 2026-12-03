## Onchain Parameter Application

When writing onchain code you might encounter a situation where you want to be able to check that a script hash is an instantiation of an unparameterised script.
It is common for smart contracts to accept parameters (e.g. fees, references to other scripts, magical numbers). Perhaps the most well known example of such a script is the
one-shot minting policy script, that enforces that the minting policy can only ever succeed once (ie. for NFTs, or fixed-supply fungible tokens).

```haskell
-- Check that a specific UTxO was spent in the transaction.
oneShotValidate :: TxOutRef -> ScriptContext -> Bool
oneShotValidate oref ctx = any (\input -> txInInfoOutRef input == oref) inputs
  where
    txInfo = scriptContextTxInfo ctx
    inputs = txInfoInputs txInfo
```

To check that `scriptHashToCheck` is the `CurrencySymbol` of the one-shot policy applied to a given `TxOutRef`, use this Plinth comparison with a sample application of the same parameter width.

```haskell
let plutusVersion = 3
    versionHeader = integerToByteString BigEndian 1 plutusVersion
    scriptHeader = versionHeader <> prefix <> param
    final_res = scriptHeader <> postfix
in CurrencySymbol (blake2b_224 final_res) == scriptHashToCheck
```

Here `param` is `serialiseData (toBuiltinData oref)`. The `prefix` and `postfix` are the bytes of the singly CBOR-wrapped sample script before and after its serialized reference.

Apply the parameter once to the outer function so that if the parameter is used multiple times it doesn't need to be spliced in everywhere.

Given a plutus script that accepts parameters (in the above example, a `TxOutRef`), with this design pattern you can verify onchain that a given script hash is an instance of that script with a specific parameter applied.

# Examples and Implementation

We maintain a standard library that provides a high-level abstraction for onchain parameter validation and many other design patterns. See the `aiken-design-patterns` v1.9.0 [base helper](https://github.com/Anastasia-Labs/aiken-design-patterns/blob/v1.9.0/lib/aiken-design-patterns/parameter-validation.ak), [advanced helper](https://github.com/Anastasia-Labs/aiken-design-patterns/blob/v1.9.0/lib/aiken-design-patterns/parameter-validation/advanced.ak), and [off-chain prefix generator](https://github.com/Anastasia-Labs/aiken-design-patterns/blob/v1.9.0/tools/advanced-parameter-prefix/src/generate.ts).

# Considerations

The transaction ID is always 32 bytes. The output index takes more CBOR bytes at certain boundaries. With the same transaction ID, Plutus V3 `serialiseData` gives these sizes.

| Output index | Serialized `TxOutRef` |
| --- | ---: |
| 0 or 23 | 39 bytes |
| 24 or 255 | 40 bytes |
| 256 | 41 bytes |

At index 23 the sample prefix contains the Flat chunk length `0x27` (39 bytes). At index 24 the chunk length must be `0x28` (40 bytes) and the outer CBOR length must also increase. Reusing the old prefix gives the wrong policy ID.

For a fixed-width parameter, the one-shot policy can take the 28-byte Blake2b-224 digest of the serialized reference. The policy serializes and hashes the reference supplied in its redeemer, checks the digest, and calls `oneShotValidate`. If the parameter is already a hash, insert its bytes directly into a prefix prepared for that hash's width.

## Arbitrary Data parameters

The policy can also take the `TxOutRef` itself across index widths. Off-chain, apply a sample reference as a `Data` constant to the compiled policy and unwrap the result to raw Flat bytes.
For an index-23 sample, verify and strip the suffix consisting of `0x27`, the 39 bytes of reference CBOR, and `00 01`. Keep the remaining script-specific prefix in the checking validator.

On-chain, append the actual reference's canonical `serialiseData` bytes to that prefix in chunks of up to 255 bytes, each preceded by its one-byte length.
A 255-byte payload has one chunk of length `ff`. At 256 bytes the chunk lengths are `ff` and `01`. Append the chunk terminator `00` and the script tail `01`.
Wrap the complete Flat script in one definite-length CBOR byte string, prepend the Plutus V3 language tag `03`, and hash with Blake2b-224. The off-chain application must use the same canonical parameter CBOR.

If you found this design pattern useful, please consider supporting the [builtinApplyParams CIP](https://github.com/cardano-foundation/CIPs/pull/934) which proposes the introduction of a new builtin that would make this pattern much more accessible and robust.
