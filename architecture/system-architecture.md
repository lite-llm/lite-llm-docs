# System Architecture

## Overview
Lite LLM is implemented as independent Rust crates with a thin orchestration layer in `lite-llm`.

The architecture intentionally separates concerns by spec domain:

1. Runtime core (`lite-llm-runtime`) for lifecycle, deterministic routing, compute bounds, and async process management.
2. Distributed execution (`lite-llm-distributed`) for topology, consensus, collectives, gRPC transport, and fault tolerance.
3. Storage and checkpoints (`lite-llm-storage`) for tier placement, caching, manifests, snapshots, and cloud backends.
4. Training runtime (`lite-llm-training`) for curriculum, optimization, GPU training ops, checkpointing, replay.
5. Inference runtime (`lite-llm-inference`) for selection, routing pipeline, KV cache, streaming, GPU backend, modern layers.
6. Security controls (`lite-llm-security`) for integrity, authz, encryption (AES-256-GCM), audit, key/sandbox/compliance.

`lite-llm` integrates these crates and exposes mode-specific startup entrypoints:

- training
- inference
- replay
- recovery

## Integration Layer (`lite-llm`)
`lite-llm` provides:

- Shared compatibility types (`TierId`, `ExpertKey`) with cross-crate conversions.
- Shared-contract drift checks (TierId width, codec parity, hash parity).
- Bootstrap orchestration for runtime + distributed + storage + security stacks.
- Startup profiles to tune deterministic/throughput/recovery behavior.
- Mode APIs for training, inference, replay, and recovery.
- SPEC-001..060 release gate tests.
- **Async training/inference handles** (`AsyncTrainingHandle`, `AsyncInferenceHandle`) with checkpoint I/O.
- **Cluster orchestrator** (`ClusterOrchestrator`) for distributed training/inference across workers with barrier sync.

## Determinism Strategy
Determinism is preserved by design choices across crates:

- Stable ordering (`BTreeMap`, sorted vectors).
- Seeded tie-breaking for ambiguous ranking/selection.
- Canonical serialization for replay/manifests.
- Hash-based checks for route/manifest/audit reproducibility.

## Failure and Recovery Strategy
Failure handling spans runtime, distributed, and storage layers:

- Runtime lifecycle supports explicit recovery state and restore flow with async manifest persistence.
- Distributed coordinator maps failure classes to deterministic actions with gRPC barrier sync.
- Snapshot repository enforces atomic commit and checksum validation.
- Async storage backends (`FilesystemBackend`, `S3Backend`) provide durable checkpoint storage.
- Recovery gate tests ensure resumed state equality after restore.

## Security Boundaries
Security controls are modular and composable:

- Secure model loading validates SHA-256 digest + Ed25519 signature.
- AES-256-GCM authenticated encryption protects data at rest with per-tier key derivation.
- RBAC/tier authorization enforced independently of runtime mode.
- Audit logs form deterministic tamper-evident hash chains.
- Zeroization clears sensitive data from memory after use.
- Sandboxing and compliance/hardening provide deployment-level policy hooks.
