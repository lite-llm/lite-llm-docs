# Recovery Playbook

## Goal
Restore service after crash/fault while preserving deterministic behavior and state continuity.

## Layers Involved
- Runtime lifecycle restore (`lite-llm-runtime`)
- Distributed failure classification/action (`lite-llm-distributed`)
- Snapshot/manifest restore and shard verification (`lite-llm-storage`)
- Orchestrator recovery entrypoint (`lite-llm`)

## Recovery Sequence
1. Enter runtime recovery state.
2. Record/process distributed failure event and determine recovery action.
3. Re-parse manifest and execute load phases in strict order.
4. Re-activate TierSet and optionally resume active serving mode.
5. Optionally restore snapshot payloads with per-shard verification.
6. Confirm resumed state equality invariants.

## State Equality Checks
Minimum checks performed by release gate:

- routing seed unchanged pre/post recovery
- runtime state preserved after resume
- model load stage preserved
- active tiers preserved
- restored snapshot manifest and shard bytes exactly match committed values

## Operational Notes
- Always validate shard checksums before promoting restored snapshot state.
- Keep failure descriptions explicit for deterministic failure-action tracing.
- Use stable checkpoint/snapshot IDs in replayable environments.

## References
- `../lite-llm/src/orchestrator.rs`
- `../lite-llm/src/spec_gate.rs`
- `../lite-llm-runtime/src/process.rs`
- `../lite-llm-storage/src/snapshot.rs`
