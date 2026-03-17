---
description: "Scaffold a new Aiken validator with a matching test file. Provide the handler purpose (spend, mint, withdraw, publish, vote, propose), a validator name, and redeemer variants."
---

# Scaffold Validator

Create a new Aiken validator and its corresponding test module using the parameters below.

## Parameters

- **Validator name**: `${{validatorName}}` (snake_case, e.g. `token_lock`)
- **Handler purpose**: `${{purpose}}` (one of: spend, mint, withdraw, publish, vote, propose)
- **Redeemer type variants**: `${{redeemerVariants}}` (comma-separated PascalCase constructors, e.g. `Lock, Unlock, Claim`)
- **Needs datum** (spend only): `${{needsDatum}}` (yes/no — if yes, define a datum type)
- **Parameterised**: `${{parameterised}}` (yes/no — if yes, add a UTxO-ref parameter for one-shot pattern)

## Instructions

1. **Create the validator file** at `smartcontracts/validators/${{validatorName}}.ak`:
   - Add standard imports (`cardano/transaction`, `cardano/assets`, `aiken/collection/list`, etc.) as needed for the chosen purpose.
   - Define the `Redeemer` type using the provided variants.
   - If `needsDatum` is yes, define a `Datum` type with sensible placeholder fields and use `expect Some(datum) = datum_opt` inside the handler.
   - If `parameterised` is yes, add the UTxO-ref parameter to the validator block and assert it is spent inside the handler.
   - Add an `else(_) { fail @"unsupported purpose" }` fallback.
   - Leave `todo @"implement validation logic"` inside each handler body where business logic belongs.

2. **Create the test module** at `smartcontracts/validators/${{validatorName}}_test.ak`:
   - Import the validator: `use ${{validatorName}}`.
   - Write one passing test stub per redeemer variant that calls the handler with `transaction.placeholder`.
   - Write one `fail`-expected test stub per variant for the rejection case.
   - Use `todo @"complete test scenario"` where real assertion logic should go.

3. **Run validation**: execute `aiken check` and confirm the scaffold type-checks and all `todo` tests are reported as warnings (not errors).

## Example usage

```
/scaffold-validator validatorName=gift_card purpose=mint redeemerVariants=Mint,Burn needsDatum=no parameterised=yes
```
