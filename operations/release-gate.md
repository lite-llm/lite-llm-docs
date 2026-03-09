# Release Gate

## Objective
Block release unless required compliance and behavioral guarantees pass.

## Required Gates
1. Spec mapping gate:
   - Every `SPEC-001`..`SPEC-060` mapped to module + tests.
2. Determinism gate:
   - Same seed/input/topology yields identical outputs and logs.
3. Security gate:
   - Signature/hash verification, authz enforcement, audit-chain verification.
4. Recovery gate:
   - Snapshot restore and resumed runtime state equivalence.

## Canonical Implementation
All four gates are implemented in:

- `../lite-llm/src/spec_gate.rs`

## Execution
From `../lite-llm`:

```bash
cargo test
```

Gate tests executed:

- `required_spec_matrix_maps_001_to_060_only`
- `determinism_gate_same_seed_input_topology_produces_identical_outputs_and_logs`
- `security_gate_validates_manifest_authz_and_audit_chain`
- `recovery_gate_snapshot_restore_returns_identical_resumed_state`

## Policy Note
`SPEC-061` to `SPEC-075` are excluded from the required release gate unless explicitly requested.
