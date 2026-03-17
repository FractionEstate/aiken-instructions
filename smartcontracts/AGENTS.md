# Aiken Smart-Contract Development Instructions

These instructions apply to everything under `smartcontracts/`.
Folder-specific rules live in `validators/AGENTS.md` and `lib/AGENTS.md`.

---

## Project Layout

```
smartcontracts/
├── aiken.toml            # package metadata, dependencies, plutus version, env config
├── lib/                  # reusable helpers, shared types, pure utilities
│   └── {project}/        # modules namespaced under the project name
├── validators/           # on-chain validator modules (.ak files with `validator` blocks)
├── env/                  # conditional environment modules (default.ak, preprod.ak, …)
│   └── default.ak        # used when no --env flag is given
├── plutus.json           # GENERATED — CIP-0057 blueprint; never hand-edit
└── build/                # GENERATED — compiler output; never hand-edit
```

- `aiken.toml` declares `name`, `version`, `plutusVersion` (`v1`|`v2`|`v3`), `licence`, `description`, `repository`, and `[[dependencies]]`.
- The stdlib dependency should always be present: `name = "aiken-lang/stdlib"`.
- Environment modules (`env/`) export constants that vary per network (e.g. admin keys). Reference them as `use env` regardless of filename. Selection is driven by `--env <name>`.
- Static per-env constants can also live in `[config.default]` / `[config.preprod]` etc. inside `aiken.toml` and be imported via `use config`.

## CLI Workflow

| Task | Command | Key flags |
|------|---------|-----------|
| **Format** | `aiken fmt` | `--check` (CI-safe, non-mutating) |
| **Type-check + run tests** | `aiken check` | `-D` deny warnings · `-m "module.{name}"` filter tests · `-e` exact match · `-w` watch |
| **Compile + blueprint** | `aiken build` | `-u` dump UPLC · `-o FILE` output path · `-w` watch · `--trace-level verbose\|compact\|silent` |
| **Generate docs** | `aiken docs` | `--include-dependencies` |
| **Manage deps** | `aiken packages add owner/repo` | `--version TAG` |
| **Blueprint utils** | `aiken blueprint address\|hash\|policy\|apply\|convert` | |
| **Simulate** | `aiken tx simulate` | `--script-override` |

**Routine**: `aiken fmt` → `aiken check` → `aiken build` (only when blueprint is needed).

## Language Conventions

### Naming
- Functions and values: `snake_case`.
- Types, constructors, and modules: `PascalCase` for types/constructors; lowercase path segments for modules.
- Module names are derived from file paths: `lib/myproject/utils.ak` → `use myproject/utils`.

### Imports
```aiken
use aiken/collection/list                          -- qualified
use aiken/crypto.{VerificationKeyHash, Blake2b_224} -- unqualified selective
use cardano/transaction.{Transaction, OutputReference}
use animal/dog.{Dog, stroke} as kitty              -- alias + unqualified combo
```
- Prefer **qualified** imports for clarity; reserve unqualified for frequently used types.
- Use `as` to resolve name collisions.

### Control Flow
- `when … is` for exhaustive pattern matching.
- `expect` for non-exhaustive patterns that should crash on mismatch — idiomatic in validators.
- `if/is` for safe casting from `Data` without crashing (falls back to `else`).
- `fail` to intentionally halt; `todo` to mark unfinished code (compiler warns on `todo`).
- `fail @"reason"` / `todo @"reason"` for trace messages.
- Pipe operator `|>` for left-to-right data flow.
- Recursion instead of loops.

### Types
- Primitives: `Int`, `ByteArray`, `String` (only for traces), `Bool`, `Data`, `Void`.
- Custom types via `pub type Name { … }` with named or positional fields.
- Type aliases: `pub type Lovelace = Int`.
- Opaque types (`pub opaque type`) hide constructors — cannot be used as datum/redeemer.
- `Option<a>` for optional values; always pattern-match or `expect` them explicitly.

### Formatting & Documentation
- Let `aiken fmt` own layout (2-space indent, ~80-char lines). Do not hand-format.
- `///` (triple slash) for public API doc comments — included in `aiken docs` output.
- `////` (quadruple slash) for module-level documentation.
- Start module docs with `@hidden` to exclude from generated docs.

## Testing

- Use the `test` keyword for both unit and property tests; they execute on the same Plutus VM as production code.
- **Unit test**: `test name() { expr == expected }` — returns `Bool`.
- **Property test**: `test name(x via fuzzer()) { property }` — a `Fuzzer<T>` generates random inputs; the framework auto-shrinks counterexamples.
- **Expected failure**: `test name() fail { … }`. For properties, `fail` means ALL runs must fail; `fail once` means stop at first failure.
- **Labelling**: use `fuzz.label(@"…")` inside property tests to inspect distribution of generated inputs.
- Run subset: `aiken check -m "module.{test_prefix}"` or `aiken check -e -m exact_test_name`.
- Tests report **CPU and memory execution units** — use them as lightweight benchmarks.
- `aiken check` is the single command that type-checks AND runs tests; prefer it over `aiken build` during development.

## Authoring Rules

1. Keep validators **small and deterministic**. Push reusable logic into `lib/`.
2. Prefer stdlib (`aiken/*`, `cardano/*`) over ad-hoc reimplementation.
3. Do not add non-deterministic behavior, network I/O, or off-chain framework code to on-chain modules.
4. Do not hand-edit generated artifacts (`plutus.json`, `build/`).
5. Use `aiken/fuzz` from the companion fuzz library for property-based generators.
6. Avoid broad refactors unless the task specifically requires them.

## References

- Aiken docs: https://aiken-lang.org
- Standard library: https://aiken-lang.github.io/stdlib/
- Prelude: https://aiken-lang.github.io/prelude/
- Playground: https://play.aiken-lang.org/
- Design patterns: https://github.com/Anastasia-Labs/design-patterns