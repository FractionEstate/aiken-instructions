# Validator Module Instructions

These instructions apply to `.ak` files under `smartcontracts/validators/`.
For shared conventions (formatting, CLI, naming, types) see `../AGENTS.md`.

---

## Scope

- This folder contains **on-chain entrypoints only** — validator blocks with handler functions.
- Do **not** turn validator files into general-purpose utility modules.
- Move reusable predicates, shared types, serializers, and transaction helpers into `../lib/`.

## Validator Structure

A validator is a named block containing one or more **handlers** plus an optional **fallback**:

```aiken
validator my_script {
  spend(datum: Option<MyDatum>, redeemer: MyRedeemer, utxo: OutputReference, self: Transaction) {
    …
  }

  else(_) {
    fail @"unsupported purpose"
  }
}
```

### Handler Signatures

Every handler is a **predicate** — it must return `Bool` (or halt via `fail` / invalid `expect`).

| Handler   | Arg 1 (extra)         | Arg 2 (redeemer) | Arg 3 (target)          | Arg 4 (`Transaction`) |
|-----------|-----------------------|-------------------|-------------------------|-----------------------|
| `spend`   | `Option<Datum>`       | user-defined      | `OutputReference`       | `Transaction`         |
| `mint`    | —                     | user-defined      | `PolicyId`              | `Transaction`         |
| `withdraw`| —                     | user-defined      | `Credential`            | `Transaction`         |
| `publish` | —                     | user-defined      | `Certificate`           | `Transaction`         |
| `vote`    | —                     | user-defined      | `Voter`                 | `Transaction`         |
| `propose` | —                     | user-defined      | `ProposalProcedure`     | `Transaction`         |

- `spend` is the only handler with four arguments (the optional datum is first).
- Each handler may have a **different redeemer type**.
- All handlers receive a `Transaction` as the last argument — this is the script execution context.

### Fallback (`else`)

- `else(ctx: ScriptContext)` catches any purpose not covered by an explicit handler.
- When no explicit fallback is provided, Aiken auto-generates `else(_) { fail }`.
- **Always** include an explicit `else(_) { fail }` (or `else(_) { fail @"unsupported purpose" }`) when a validator defines only a subset of handlers, to make rejection visible.

### Parameters

Validators can be parameterised. Parameters are prepended to every handler call:

```aiken
validator my_script(utxo_ref: OutputReference) {
  mint(redeemer: Data, policy_id: PolicyId, self: Transaction) {
    expect list.any(self.inputs, fn(input) { input.output_reference == utxo_ref })
    todo @"rest of the logic"
  }
}
```

- Parameters must be serialisable (non-opaque) types.
- Once applied, parameters are baked into compiled code and affect the validator hash/address.
- Common pattern: parameterise with a UTxO reference to guarantee one-shot minting.

## Datum / Redeemer Conventions

- **Datum** = contract state locked in a UTxO. Define its type in `lib/` when shared.
- **Redeemer** = caller action. Use descriptive enum variants (e.g. `AddTip`, `Claim`, `Close`).
- When a datum is required, enforce it early: `expect Some(datum) = datum_opt`.
- Type-cast opaque `Data` with `expect my_datum: MyDatum = raw_data` — crashes if shape mismatches.
- Use `if/is` for safe casting when you need a fallback instead of a crash.

## Common Imports

```aiken
// Transaction context
use cardano/transaction.{Transaction, OutputReference, Input, Output, InlineDatum}
use cardano/address.{Address, Credential, Script, VerificationKey}
use cardano/assets.{Value, PolicyId, AssetName, Lovelace}
use cardano/assets              // for assets.lovelace_of, assets.has_nft, etc.

// Governance (Plutus V3)
use cardano/governance.{ProposalProcedure, Voter, Vote, GovernanceActionId}
use cardano/certificate.{Certificate}

// Utilities
use aiken/collection/list
use aiken/collection/dict
use aiken/interval
use aiken/crypto.{VerificationKeyHash, Blake2b_224, Hash}
use aiken/cbor
```

- Prefer stdlib helpers over manual plumbing: `transaction.find_input`, `transaction.find_script_outputs`, `assets.lovelace_of`, `assets.quantity_of`, `assets.has_nft`, `assets.merge`, `list.has`, `list.filter`, `list.find`.
- Use `transaction.placeholder` as a base for building test transactions.

## Validation Style

- Write validators as **pure predicates** over datum, redeemer, target, and transaction.
- Keep asset checks, signer checks, validity-range checks, and output checks **explicit and auditable**.
- Use `expect` when the pattern is part of the contract invariant.
- Use tracing sparingly: `trace @"label": value` — only when diagnostics are needed. Control at build time with `--trace-level` and `--filter-traces`.
- Use the `?` operator to trace an expression when it evaluates to `False`.
- Prefer combining boolean conditions with `and { cond1?, cond2?, … }` for clear per-condition failure traces.

## Testing Validators

- Call handlers in tests via `{validator_name}.{handler_name}(params…, redeemer, target, transaction)`.
- For parameterised validators, prepend the parameter: `my_script.mint(utxo_ref, redeemer, policy_id, tx)`.
- Only **test modules** (modules with no public definitions) can import validators as qualified names.
- Build test transactions by modifying `transaction.placeholder`:

```aiken
let tx = Transaction { ..transaction.placeholder, extra_signatories: [owner] }
```

- Cover both **success** and **failure** paths. Use `test name() fail { … }` for expected failures.
- Add **property tests** for arithmetic, value-preserving, or structural invariants.
- Tests report CPU + MEM execution units — treat them as lightweight cost benchmarks.

## Pitfalls

- Forgetting `else(_) { fail }` can silently allow unsupported script purposes.
- Using opaque types as datum or redeemer is a compile error — keep datum/redeemer types non-opaque.
- `todo` compiles but triggers a compiler warning and crashes at runtime — replace before shipping.
- Over-complex validators bloat script size and execution cost — extract logic into `lib/` helpers.