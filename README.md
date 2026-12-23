# keel-contract

Pure-Keel out-of-core interface contract & Z3-backed `opaque` legal-representation verifier for [Keel](https://github.com/keellang/keel).

## Capabilities

1. **Interface & dirty-boundary verification** against `keel --dump-api-json` (`keel.api.v1`):
   - Declared public exports, `opaque` boundaries, and `Data`/`Sendable`/`structural_eq` guarantees
   - Structured `type_ast` matchers and effect-row upper bounds
   - Transitive `unsafe` reachability and `unknown_reachability` budgets
   - Dirty-to-clean `String`/`Bytes` -> `opaque` smart-constructor ingress rules
2. **Z3-backed legal-representation verification** against `keel --dump-ir-json` (`keel.ir.v1`, failing closed unless `"ir_status": "verified"`):
   - Attaches pure `/ {}` invariants (`InvExpr`) to `opaque` nominals
   - Proves via `z3 -smt2 -in` across every defining-module `Construct`/`Variant`/`Copy`/`BuilderFreeze`/`FieldSet` site, falsifying unguarded sites with concrete models

## Usage

Add to `keel.toml`:

```toml
[dependencies]
std = { builtin = "std" }
keel_contract = { git = "https://github.com/keellang/keel-contract.git", tag = "v0.1.0" }
```

## Test

```sh
keel test
```

## License

MIT + NO CLAUDE License (MITNC-1.0, `LicenseRef-MITNC-1.0`) — see [LICENSE](LICENSE).
