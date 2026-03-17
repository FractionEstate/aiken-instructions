---
applyTo: "**/*.ak"
description: "Use when editing or creating Aiken (.ak) files. Enforces test hygiene: run aiken check after edits, use transaction.placeholder for test transactions, add tests alongside behaviour changes."
---

# Aiken Testing Hygiene

## After Every Edit

- Run `aiken check` after modifying any `.ak` file to catch type errors and run tests in one step.
- If `aiken check` reports warnings, fix them before moving on unless the task explicitly tolerates `todo` placeholders.
- Run `aiken fmt` if any formatting drift is introduced.

## Writing Tests

- Add or update tests for every behaviour change — co-located in the same file or a sibling test module.
- Build test transactions from `transaction.placeholder` rather than constructing `Transaction` records from scratch:

```aiken
use cardano/transaction

let tx = Transaction {
  ..transaction.placeholder,
  extra_signatories: [signer],
  mint: my_mint_value,
}
```

- Cover both **success** and **failure** paths. Use `test name() fail { … }` for expected-failure assertions.
- Use property tests (`via fuzzer()`) for invariants: value preservation, ordering, arithmetic identities.
- Keep fixtures as `const` values local to the module under test.

## Test Filtering

- Run a specific module's tests: `aiken check -m "module_path"`.
- Run a specific test: `aiken check -e -m "exact_test_name"`.
- Increase property-test iterations: `aiken check --max-success=1000`.

## Cost Awareness

- Tests report CPU and MEM execution units. Compare before/after when optimising helpers or validators.
- Prefer `aiken check` over `aiken build` during iterative development — it is faster and sufficient for correctness.
