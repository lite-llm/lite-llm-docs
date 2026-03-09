# System Architecture

## Overview
Lite LLM is implemented as independent Rust crates with a thin orchestration layer in `lite-llm`.

The architecture intentionally separates concerns by spec domain:

1. Runtime core (`lite-llm-runtime`) for lifecycle, deterministic routing, and compute bounds.
2. Distributed execution (`lite-llm-distributed`) for topology, consensus, collectives, and transport.
3. Storage and checkpoints (`lite-llm-storage`) for tier placement, caching, manifests, snapshots.
4. Training runtime (`lite-llm-training`) for curriculum, optimization, checkpointing, replay.
5. Inference runtime (`lite-llm-inference`) for selection, routing pipeline, KV cache, streaming.
6. Security controls (`lite-llm-security`) for integrity, authz, encryption, audit, key/sandbox/compliance.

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

## Determinism Strategy
Determinism is preserved by design choices across crates:

- Stable ordering (`BTreeMap`, sorted vectors).
- Seeded tie-breaking for ambiguous ranking/selection.
- Canonical serialization for replay/manifests.
- Hash-based checks for route/manifest/audit reproducibility.

## Failure and Recovery Strategy
Failure handling spans runtime, distributed, and storage layers:

- Runtime lifecycle supports explicit recovery state and restore flow.
- Distributed coordinator maps failure classes to deterministic actions.
- Snapshot repository enforces atomic commit and checksum validation.
- Recovery gate tests ensure resumed state equality after restore.

## Security Boundaries
Security controls are modular and composable:

- Secure model loading validates digest + signature.
- RBAC/tier authorization enforced independently of runtime mode.
- Audit logs form deterministic tamper-evident hash chains.
- Encryption-at-rest and key management cover persistent artifacts.
- Sandboxing and compliance/hardening provide deployment-level policy hooks.
