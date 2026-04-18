# Crate Catalog

## Integration
### `lite-llm`
- Orchestrated API across all component crates.
- Startup profiles and mode-specific entrypoints.
- Shared contract drift checks.
- Release spec-compliance gate.
- **New (v0.2.0):** Async training and inference handles (`AsyncTrainingHandle`, `AsyncInferenceHandle`).
- **New (v0.2.0):** `ClusterOrchestrator` for distributed training/inference across workers.
- **New (v0.2.0):** Distributed training and inference configuration types.

**Key dependencies:** tokio, async-trait, serde, serde_json, clap

**Feature flags:** none (all features enabled by default)

**Modules:** `async_training`, `contracts`, `error`, `mode`, `orchestrator`, `profile`, `spec_gate`, `types`

**Test modules:** 6 (async_training, contracts, lib integration, spec_gate, types, main)

## Core Runtime
### `lite-llm-runtime`
- Runtime lifecycle and process model.
- Deterministic routing and compute bounds.
- Runtime state machine and error model.
- **New (v0.2.0):** Async process lifecycle (`AsyncRuntimeLifecycle`, `AsyncCheckpointManifest`).
- **New (v0.2.0):** Async routing with serde-serializable route representations.

**Key dependencies:** tokio, serde, serde_json

**Feature flags:** none (all features enabled by default)

**Modules:** `async_process`, `async_routing`, `compute`, `config`, `error`, `process`, `routing`, `state_machine`

**Test modules:** 8 (compute, async_process, state_machine, async_routing, config, process, routing, error)

## Distributed
### `lite-llm-distributed`
- DP/TP/PP/EP topology.
- Routing consensus and deterministic collectives.
- Tagged transport abstraction.
- Failure/recovery domain handling.
- **New (v0.2.0):** gRPC transport backend (`GrpcTransport`, `AsyncTransport` trait) using tokio + tonic.
- **New (v0.2.0):** Async send/recv/barrier operations with tagged message passing.

**Key dependencies:** tokio, async-trait, tonic, prost, bytes

**Feature flags:**
- `grpc-transport` (optional) -- enables tonic/prost for gRPC node-to-node communication

**Modules:** `collective_ops`, `collectives`, `consensus`, `error`, `fault_tolerance`, `grpc_client`, `grpc_service`, `grpc_transport`, `parallelism`, `proto`, `transport`

**Test modules:** 8 (parallelism, fault_tolerance, collective_ops, grpc_transport, transport, collectives, consensus, error)

## Storage
### `lite-llm-storage`
- Tier placement policies and cache management.
- Lazy expert loading and deterministic eviction.
- Checkpoint manifest schema and shard verification hooks.
- Snapshot commit/restore atomicity and validation.
- **New (v0.2.0):** Async storage backends (`AsyncBackend` trait).
- **New (v0.2.0):** `FilesystemBackend` with atomic writes via tokio::fs.
- **New (v0.2.0):** `S3Backend` for AWS S3, GCS, and MinIO via AWS SDK.
- **New (v0.2.0):** `StorageBackendConfig` with factory function `build_backend()`.

**Key dependencies:** tokio, async-trait, serde, serde_json, url, aws-sdk-s3 (optional), aws-config (optional)

**Feature flags:**
- `cloud-backends` (optional) -- enables aws-sdk-s3 and aws-config for S3/GCS/MinIO support

**Modules:** `cache`, `checkpoint`, `cloud_backend`, `error`, `placement`, `snapshot`, `types`

**Test modules:** 6 (cache, cloud_backend, snapshot, checkpoint, placement, error)

## Training
### `lite-llm-training`
- Curriculum scheduler and tier expansion.
- Load-balancing loss and starvation controls.
- Optimizer abstraction, precision, accumulation ordering.
- Distributed checkpointing, replay, version compatibility.
- **New (v0.2.0):** GPU training ops (`GpuTrainingStep`) with automatic mixed precision (AMP).
- **New (v0.2.0):** Async checkpoint save/load (`save_checkpoint_async`, `load_checkpoint_async`).
- **New (v0.2.0):** Training metrics tracker (`TrainingMetrics`, `StepMetrics`).
- **New (v0.2.0):** Deterministic checkpoint fingerprinting.

**Key dependencies:** rand, tokio, serde, serde_json, lite-llm-inference

**Feature flags:** none (GPU backend controlled by lite-llm-inference `cuda` feature)

**Modules:** `accumulation`, `checkpoint`, `curriculum`, `error`, `gpu_training`, `load_balancing`, `optimizer`, `precision`, `replay`, `starvation`, `trainer`, `types`, `versioning`

**Test modules:** 12 (curriculum, optimizer, precision, trainer, checkpoint, replay, accumulation, load_balancing, starvation, versioning, gpu_training, error)

## Inference
### `lite-llm-inference`
- TierSet selection and budget solver.
- Token routing pipeline and deterministic packing/dispatch.
- Prefetch, KV cache, and streaming runtime.
- Cost-adaptive routing, telemetry, tenant isolation.
- **New (v0.2.0):** CUDA GPU backend (`Tensor` with device placement, `GpuDeviceManager`, `CublasHandle`).
- **New (v0.2.0):** Modern transformer layers: RoPE, RMSNorm, SwiGLU, Grouped-Query Attention (GQA).
- **New (v0.2.0):** `ModernFeedForward` combining RMSNorm + SwiGLU architecture.
- **New (v0.2.0):** `cuda_info()` for GPU device discovery and reporting.

**Key dependencies:** serde, rand, log, cudarc (optional), tokio

**Feature flags:**
- `cuda` (optional) -- enables cudarc with cublas for CUDA-accelerated tensor operations

**Modules:** `checkpoint`, `cost_adaptive`, `engine`, `error`, `gpu_backend`, `kv_cache`, `model`, `modern_layers`, `pipeline`, `prefetch`, `prometheus_exporter`, `sampler`, `streaming`, `telemetry`, `tenant`, `tierset_selection`, `tokenizer`, `types`

**Test modules:** 16 (prefetch, checkpoint, tokenizer, kv_cache, model, tierset_selection, engine, telemetry, tenant, sampler, modern_layers, gpu_backend, cost_adaptive, streaming, types, pipeline)

## Security
### `lite-llm-security`
- Memory-safety and unsafe/FFI audit policies.
- Secure model loading integrity checks.
- Encryption, zeroization, authorization.
- Deterministic audit logging.
- Key management, sandboxing, compliance, hardening.
- **New (v0.2.0):** AES-256-GCM authenticated encryption replacing XOR-stream cipher.
- **New (v0.2.0):** SHA-256/SHA-512 cryptographic digests replacing FNV hash.
- **New (v0.2.0):** Ed25519 digital signatures for model manifest signing.
- **New (v0.2.0):** `SecureModelManifest`, `SecureModelLoader`, `SignatureVerifier`.
- **New (v0.2.0):** Per-tier key derivation with deterministic nonce encoding.

**Key dependencies:** aes-gcm, sha2, ed25519-dalek, rand, hex, zeroize

**Feature flags:**
- `crypto` (default) -- enables aes-gcm, sha2, ed25519-dalek, zeroize for production cryptography

**Modules:** `access_control`, `audit`, `compliance`, `encryption`, `error`, `hardening`, `integrity`, `key_management`, `memory_safety`, `sandbox`, `types`, `zeroization`

**Test modules:** 11 (zeroization, key_management, access_control, sandbox, hardening, compliance, integrity, memory_safety, audit, types, encryption)
