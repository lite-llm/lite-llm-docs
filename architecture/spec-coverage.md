# Spec Coverage and Mapping

## Required Range
This implementation and documentation set covers required specs:

- `SPEC-001` through `SPEC-060`

Out of scope by default:

- `SPEC-061` through `SPEC-075`

## Mapping Model
Canonical code mapping and gate assertions are maintained in:

- `../lite-llm/src/spec_gate.rs`

Each required spec is mapped to:

- a module path implementing the behavior
- one or more test references validating behavior

## Coverage by Crate

### Core Runtime
- `lite-llm-runtime`: `SPEC-001` to `SPEC-010`

### Distributed
- `lite-llm-distributed`: `SPEC-011` to `SPEC-020`

### Storage
- `lite-llm-storage`: `SPEC-021` to `SPEC-030`

### Training
- `lite-llm-training`: `SPEC-031` to `SPEC-040`

### Inference
- `lite-llm-inference`: `SPEC-041` to `SPEC-050`

### Security
- `lite-llm-security`: `SPEC-051` to `SPEC-060`

## Release Gate Expectations
Release gate must pass before release:

1. Every `SPEC-001`..`SPEC-060` is present in the matrix.
2. Mapping entries point to existing module paths.
3. Determinism gate passes for identical seed/input/topology.
4. Security gate passes for integrity/authz/audit checks.
5. Recovery gate passes for restore/resume state equivalence.

## Practical Verification
From `../lite-llm`:

```bash
cargo test
```

Primary gate tests live in `src/spec_gate.rs` and execute as part of the crate test suite.
