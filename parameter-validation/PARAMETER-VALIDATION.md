# Onchain Parameter Application

A validator can recognize a one-shot minting policy by reconstructing the script
for the expected `TxOutRef` and comparing its hash with the asset's `CurrencySymbol`.
In Plinth, the policy's V3 entry point uses `check` to enforce this Boolean
predicate on the transaction's spending inputs.

```haskell
{-# LANGUAGE NoImplicitPrelude #-}

import PlutusLedgerApi.V3
  ( CurrencySymbol (..), ScriptContext, TxOutRef
  , scriptContextTxInfo, txInInfoOutRef, txInfoInputs
  )
import PlutusTx.Builtins (ByteOrder (BigEndian), serialiseData)
import PlutusTx.List (any)
import PlutusTx.Prelude

{-# INLINABLE oneShotValidate #-}
oneShotValidate :: TxOutRef -> ScriptContext -> Bool
oneShotValidate ref ctx =
  any (\input -> txInInfoOutRef input == ref) (txInfoInputs (scriptContextTxInfo ctx))
```

A UTxO can be spent only once, so this policy instance can authorize minting in
at most one transaction. To enforce a particular token name or quantity, the
policy must also check the minted value.

## Fixed-width parameters

Compile the policy as a function, then apply its parameter as a single outermost
UPLC `Data` argument. This gives the parameter one location in the script even if
the policy uses it several times. For a fixed-width argument, a checking
validator can keep the bytes before and after that location from a sample script
and substitute the expected value.

A ledger transaction ID always occupies 32 bytes. The CBOR width of the output
index changes at integer boundaries. With the same transaction ID, Plutus V3
`serialiseData (toBuiltinData ref)` gives these sizes for the complete reference.

| Output index | Index in CBOR (hex) | Serialized `TxOutRef` |
| --- | --- | ---: |
| 0 or 23 | `00` or `17` | 39 bytes |
| 24 or 255 | `18 18` or `18 ff` | 40 bytes |
| 256 | `19 01 00` | 41 bytes |

At index 23, a fixed prefix for the raw reference already contains the Flat
chunk length `0x27` (39 bytes) and the outer CBOR script length. The reference
at index 24 needs a chunk length of `0x28` (40 bytes). The outer CBOR header
must also record the extra byte. Reusing the old prefix gives the wrong policy ID.

To keep a fixed width, the one-shot policy can take the 28-byte Blake2b-224
digest of the serialized reference. The policy decodes the reference from its
redeemer, verifies the digest, and checks that the transaction spends it.

```haskell
{-# INLINABLE oneShotWithDigest #-}
oneShotWithDigest :: BuiltinByteString -> TxOutRef -> ScriptContext -> Bool
oneShotWithDigest digest redeemerRef ctx =
  blake2b_224 (serialiseData (toBuiltinData redeemerRef)) == digest
    && oneShotValidate redeemerRef ctx
```

Take the prefix from a sample application wrapped in one CBOR byte string. It
ends immediately before the digest and includes the CBOR header `58 1c` for its
28 bytes. Given a `TxOutRef`, the checking validator computes the same digest as
`oneShotWithDigest` and inserts it there. A policy can also take an existing
hash as its parameter. The checking validator inserts those bytes directly into
a prefix prepared for that hash's width. In either case,
append the suffix `00 01`, prepend the Plutus V3 language byte `0x03`, and hash
the result with Blake2b-224 to obtain the policy ID.

## Arbitrary Data parameters

The one-shot policy can also take the reference itself at every index width.
Give it an outer `BuiltinData` argument and decode it to `TxOutRef` before
calling `oneShotValidate`. Derive the prefix off-chain from this compiled policy.

1. Apply a sample reference, for example one with index 23. Unwrap the CBOR
   byte strings returned by the application tool until you reach raw Flat bytes.
2. Check the end of the Flat script against the sample's encoded argument and
   script tail. For the 39-byte sample the suffix is `27`, the sample's CBOR,
   then `00 01`. Remove that entire suffix. The remaining prefix ends immediately
   before the first chunk-length byte. Embed it as a constant in the checking
   validator and reuse it for every reference applied to this compiled policy.

On-chain, serialize the actual parameter with `serialiseData`. The off-chain
policy instance must use the same canonical Plutus Data CBOR because the script
hash commits to those exact bytes. Encode the CBOR as Flat chunks of up to 255
bytes, each preceded by its one-byte length. In the release fixtures, a list of
253 zeros serializes to 255 bytes and takes one chunk of length `0xff`. A list
of 254 zeros serializes to 256 bytes and takes two chunks of lengths `0xff` and
`0x01`. In both cases `0x00` terminates the chunks and the final `0x01` is the
script tail.

```haskell
{-# INLINABLE flatChunks #-}
flatChunks :: BuiltinByteString -> BuiltinByteString
flatChunks bytes
  | n == 0 = consByteString 0 emptyByteString
  | otherwise =
      consByteString n (takeByteString n bytes <> flatChunks (dropByteString n bytes))
  where
    n = min 255 (lengthOfByteString bytes)
```

Wrap the complete Flat script in one definite-length CBOR byte string. Its
header records the new script length. Hash the V3 language byte followed by
that wrapper, then compare `appliedPolicyId flatPrefix (toBuiltinData ref)`
with the policy ID in the transaction.

```haskell
{-# INLINABLE appliedPolicyId #-}
appliedPolicyId :: BuiltinByteString -> BuiltinData -> CurrencySymbol
appliedPolicyId flatPrefix parameter =
  let chunks = flatChunks (serialiseData parameter)
      flat = flatPrefix <> chunks <> consByteString 0x01 emptyByteString
  in CurrencySymbol (blake2b_224 (consByteString 0x03 (cborByteString flat)))

{-# INLINABLE cborByteString #-}
cborByteString :: BuiltinByteString -> BuiltinByteString
cborByteString bytes
  | n < 24          = consByteString (0x40 + n) bytes
  | n < 0x100       = withLength 0x58 1
  | n < 0x10000     = withLength 0x59 2
  | n < 0x100000000 = withLength 0x5a 4
  | otherwise       = withLength 0x5b 8
  where
    n = lengthOfByteString bytes
    withLength tag width =
      consByteString tag (integerToByteString BigEndian width n <> bytes)
```

## Examples and Implementation

The `aiken-design-patterns` v1.9.0 release provides the following implementations.

- For fixed-width parameters, `apply_param` hashes the serialized preimage and
  `apply_prehashed_param` inserts a supplied hash directly. [Base helper][base]
- For arbitrary Data, `advanced.apply_param` rebuilds the script from its Flat
  prefix and computes the hash. [Advanced helper][advanced] · [Boundary fixtures][fixtures]
- The off-chain generator checks the suffix of a sample application and extracts
  the prefix for that compiled script. [Prefix generator][generator]

The `builtinApplyParams` proposal discusses adding on-chain parameter application
as a Plutus builtin. [CIP discussion][cip]

[base]: https://github.com/Anastasia-Labs/aiken-design-patterns/blob/v1.9.0/lib/aiken-design-patterns/parameter-validation.ak
[advanced]: https://github.com/Anastasia-Labs/aiken-design-patterns/blob/v1.9.0/lib/aiken-design-patterns/parameter-validation/advanced.ak
[fixtures]: https://github.com/Anastasia-Labs/aiken-design-patterns/blob/v1.9.0/env/default.ak#L65-L83
[generator]: https://github.com/Anastasia-Labs/aiken-design-patterns/blob/v1.9.0/tools/advanced-parameter-prefix/src/generate.ts
[cip]: https://github.com/cardano-foundation/CIPs/pull/934
