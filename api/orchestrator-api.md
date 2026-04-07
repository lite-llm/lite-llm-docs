# Orchestrator API

## Crate
- `../lite-llm`

## Public Surface
The orchestration API is centered around `LiteLlm` and supporting config/handle types.

### Bootstrap
```rust
let orchestrator = LiteLlm::bootstrap(config)?;
```

Bootstrap wires:

- runtime lifecycle and deterministic router
- distributed topology/collectives/transport/recovery coordinator
- storage snapshot/cache/checksum verifier
- security access/audit/key/sandbox/compliance/hardening components
- contract compatibility checks

### Core Accessors
- profile/tuning access
- contract report access
- stack references (`runtime`, `distributed`, `storage`, `security`)
- active-mode inspection

### Entrypoints
- `start_training(...)`
- `start_inference(...)`
- `start_replay(...)`
- `start_recovery(...)`

Each entrypoint sets orchestrator active mode and returns a mode-specific handle.

## Shared Contracts
The orchestrator enforces compatibility checks before mode startup:

- `TierId` width parity across crates
- `ExpertKey` encode/parse parity across crates
- deterministic hash parity (`fnv64`) across crates

## Error Surface
`LiteLlmError` unifies errors from all dependent crates and adds integration-level errors:

- contract drift
- invalid profile
- invalid mode
- runtime/distributed/storage/training/inference/security wrappers

## Related Files
- `../lite-llm/src/orchestrator.rs`
- `../lite-llm/src/contracts.rs`
- `../lite-llm/src/mode.rs`
- `../lite-llm/src/error.rs`
