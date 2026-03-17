# Shared Library Instructions

These instructions apply to reusable Aiken modules under `smartcontracts/lib/`.
For shared conventions (formatting, CLI, naming, types) see `../AGENTS.md`.

---

## Scope

- Use this folder for **shared types**, **helper functions**, **serializers**, **comparison helpers**, and **reusable validation utilities**.
- Prefer putting logic here when it can be tested independently of a validator entrypoint.
- Keep business rules that are reused across validators in `lib/` and call them from validator handlers.
- **Do not** define `validator` blocks in `lib/` — only `validators/` may contain on-chain entrypoints.

## Module Organisation

```
lib/
└── {project}/
    ├── types.ak          # shared datum, redeemer, parameter types
    ├── value_utils.ak    # Value / asset helpers
    ├── address_utils.ak  # address & credential helpers
    ├── tx_utils.ak       # transaction-inspection helpers
    └── …                 # group by concern
```

- Module names and file names must be aligned: `lib/myproject/utils.ak` → `use myproject/utils`.
- Keep modules small and focused on one concern.
- Expose only genuinely shared helpers with `pub`. Leave internal helpers private (no `pub`).
- Use `pub opaque type` when implementation details (constructors/fields) should be hidden. Remember: opaque types **cannot** be used as validator datums or redeemers.

## Naming

- Functions and values: `snake_case` — e.g. `find_nft`, `must_be_signed_by`.
- Types and constructors: `PascalCase` — e.g. `OrderDatum`, `Action`, `Claim`.
- Type aliases for domain clarity: `pub type Lovelace = Int`, `pub type CustomerId = VerificationKeyHash`.
- Constants: `snake_case` — e.g. `pub const min_ada = 2_000_000`.

## Standard Library Usage

Prefer stdlib modules over hand-rolled equivalents. Key modules:

### Collections
| Module | Common helpers |
|--------|---------------|
| `aiken/collection/list` | `has`, `find`, `filter`, `map`, `foldr`, `foldl`, `any`, `all`, `head`, `push`, `count`, `at`, `unique` |
| `aiken/collection/dict` | `get`, `insert`, `delete`, `keys`, `to_pairs`, `from_ascending_pairs`, `union_with`, `empty` |
| `aiken/collection/pairs` | pair-based utilities for ordered on-chain data |

### Cardano domain
| Module | Common helpers |
|--------|---------------|
| `cardano/assets` | `zero`, `from_lovelace`, `from_asset`, `add`, `merge`, `negate`, `lovelace_of`, `quantity_of`, `tokens`, `policies`, `flatten`, `has_nft`, `has_any_nft`, `has_nft_strict`, `without_lovelace`, `is_zero`, `match`, `reduce`, `restricted_to` |
| `cardano/transaction` | `find_input`, `resolve_input`, `find_datum`, `find_script_outputs`, `placeholder` |
| `cardano/address` | `Address`, `Credential`, `Script`, `VerificationKey` |
| `cardano/governance` | `Voter`, `Vote`, `GovernanceActionId`, `ProposalProcedure` |
| `cardano/certificate` | `Certificate` variants |

### Primitives & utilities
| Module | Purpose |
|--------|---------|
| `aiken/crypto` | `VerificationKeyHash`, `ScriptHash`, `Hash`, `blake2b_256`, BLS12-381 submodules |
| `aiken/interval` | `everything`, `empty`, `contains`, `is_entirely_before`, `is_entirely_after` |
| `aiken/cbor` | `serialise` — deterministic CBOR encoding for hashing / token name generation |
| `aiken/math` | `abs`, `sqrt`, `is_sqrt`, `log`, `pow2` |
| `aiken/math/rational` | Arbitrary-precision rational arithmetic |
| `aiken/option` | `or_try`, `map`, `and_then` |
| `aiken/fuzz` | `int`, `bytearray`, `bool`, `list`, `option`, `label` — property-test generators |

### Conventions
- Prefer stdlib **constants** over zero-arg factory functions: `dict.empty` not `dict.new()`, `assets.zero` not `assets.from_lovelace(0)`, `interval.everything`.
- Use module-specific `compare` functions when ordering matters (e.g. `credential.compare`, `voter.compare`).

## Types & APIs

- Put shared datum, redeemer, and parameter types here when multiple validators depend on them.
- Keep public APIs narrow: export only what other modules consume.
- Add `///` doc comments when exporting new helpers or types.
- Mark internal helpers private (omit `pub`).
- Start module docs with `////` (quadruple slash). Use `@hidden` to exclude from generated docs when a module is purely internal.

## Testing

- Add **unit tests** for helper behaviour and edge cases — `test name() { … }`.
- Use **property tests** (`via fuzzer()`) for invariants: encoding round-trips, ordering, collection properties, arithmetic identities.
- Use `test name() fail { … }` to assert expected failures.
- Keep test **fixtures** as `const` values — simple and local to the module.
- Use `transaction.placeholder` as a base when building test transactions:

```aiken
let tx = Transaction { ..transaction.placeholder, extra_signatories: [signer] }
```

- Prefer testing helpers **directly** in `lib/` instead of only through validator tests. This isolates bugs and keeps test scope tight.
- Tests report CPU + MEM execution units — compare before/after when optimising helpers.

## Boundaries

- Do **not** define `validator` blocks in `lib/`.
- Do **not** duplicate helper logic across multiple validator files — factor it here.
- Do **not** import validator modules from `lib/` — import direction is `validators → lib`, never the reverse.
- Do **not** add off-chain or framework-specific code (Mesh, Lucid, etc.) here — keep modules suitable for on-chain reuse.