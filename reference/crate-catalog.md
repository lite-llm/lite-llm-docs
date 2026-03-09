# Crate Catalog

## Integration
### `lite-llm`
- Orchestrated API across all component crates.
- Startup profiles and mode-specific entrypoints.
- Shared contract drift checks.
- Release spec-compliance gate.

## Core Runtime
### `lite-llm-runtime`
- Runtime lifecycle and process model.
- Deterministic routing and compute bounds.
- Runtime state machine and error model.

## Distributed
### `lite-llm-distributed`
- DP/TP/PP/EP topology.
- Routing consensus and deterministic collectives.
- Tagged transport abstraction.
- Failure/recovery domain handling.

## Storage
### `lite-llm-storage`
- Tier placement policies and cache management.
- Lazy expert loading and deterministic eviction.
- Checkpoint manifest schema and shard verification hooks.
- Snapshot commit/restore atomicity and validation.

## Training
### `lite-llm-training`
- Curriculum scheduler and tier expansion.
- Load-balancing loss and starvation controls.
- Optimizer abstraction, precision, accumulation ordering.
- Distributed checkpointing, replay, version compatibility.

## Inference
### `lite-llm-inference`
- TierSet selection and budget solver.
- Token routing pipeline and deterministic packing/dispatch.
- Prefetch, KV cache, and streaming runtime.
- Cost-adaptive routing, telemetry, tenant isolation.

## Security
### `lite-llm-security`
- Memory-safety and unsafe/FFI audit policies.
- Secure model loading integrity checks.
- Encryption, zeroization, authorization.
- Deterministic audit logging.
- Key management, sandboxing, compliance, hardening.
