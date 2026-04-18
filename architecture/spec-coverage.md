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
  - Modules: `async_process`, `async_routing`, `compute`, `config`, `error`, `process`, `routing`, `state_machine`

### Distributed
- `lite-llm-distributed`: `SPEC-011` to `SPEC-020`
  - Modules: `collective_ops`, `collectives`, `consensus`, `error`, `fault_tolerance`, `grpc_client`, `grpc_service`, `grpc_transport`, `parallelism`, `proto`, `transport`

### Storage
- `lite-llm-storage`: `SPEC-021` to `SPEC-030`
  - Modules: `cache`, `checkpoint`, `cloud_backend`, `error`, `placement`, `snapshot`, `types`

### Training
- `lite-llm-training`: `SPEC-031` to `SPEC-040`
  - Modules: `accumulation`, `checkpoint`, `curriculum`, `error`, `gpu_training`, `load_balancing`, `optimizer`, `precision`, `replay`, `starvation`, `trainer`, `types`, `versioning`

### Inference
- `lite-llm-inference`: `SPEC-041` to `SPEC-050`
  - Modules: `checkpoint`, `cost_adaptive`, `engine`, `error`, `gpu_backend`, `kv_cache`, `model`, `modern_layers`, `pipeline`, `prefetch`, `prometheus_exporter`, `sampler`, `streaming`, `telemetry`, `tenant`, `tierset_selection`, `tokenizer`, `types`

### Security
- `lite-llm-security`: `SPEC-051` to `SPEC-060`
  - Modules: `access_control`, `audit`, `compliance`, `encryption`, `error`, `hardening`, `integrity`, `key_management`, `memory_safety`, `sandbox`, `types`, `zeroization`

### New Modules in v0.2.0
The following modules were added in v0.2.0 and are covered by the existing spec gate assertions:

| Module | Crate | Spec Domain |
|--------|-------|-------------|
| `grpc_transport` | lite-llm-distributed | SPEC-015 (transport) |
| `grpc_client` | lite-llm-distributed | SPEC-015 (transport) |
| `grpc_service` | lite-llm-distributed | SPEC-015 (transport) |
| `cloud_backend` | lite-llm-storage | SPEC-023 (checkpoint persistence) |
| `gpu_training` | lite-llm-training | SPEC-033 (optimization) |
| `gpu_backend` | lite-llm-inference | SPEC-043 (routing pipeline) |
| `modern_layers` | lite-llm-inference | SPEC-043 (routing pipeline) |
| `prometheus_exporter` | lite-llm-inference | SPEC-048 (telemetry) |
| `encryption` (upgraded) | lite-llm-security | SPEC-055 (encryption) |
| `integrity` (upgraded) | lite-llm-security | SPEC-051 (integrity) |
| `async_training` | lite-llm | SPEC-001 (lifecycle) |
| `async_process` | lite-llm-runtime | SPEC-002 (process model) |
| `async_routing` | lite-llm-runtime | SPEC-004 (routing) |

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
