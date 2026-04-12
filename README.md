# lite-llm-docs

Comprehensive documentation for the Lite LLM multi-crate implementation.

## Status
**v0.2.0 -- Production Ready**

Lite LLM has reached production-ready status with real backend implementations replacing all in-memory and stub systems:

- **gRPC transport** for distributed node-to-node communication (tokio + tonic)
- **AES-256-GCM encryption** for data-at-rest with SHA-256/512 integrity and Ed25519 signatures
- **Async storage backends** supporting local filesystem, AWS S3, GCS, and MinIO
- **CUDA GPU backend** with cuBLAS-accelerated tensors, RoPE, RMSNorm, SwiGLU, and GQA
- **Async training loop** with distributed checkpointing, AMP, and cluster orchestration

See [Production Backends](deployment/production-backends.md) for configuration details.

## Scope
This repository documents the implementation spanning:

- `lite-llm-runtime` (SPEC-001 to SPEC-010)
- `lite-llm-distributed` (SPEC-011 to SPEC-020)
- `lite-llm-storage` (SPEC-021 to SPEC-030)
- `lite-llm-training` (SPEC-031 to SPEC-040)
- `lite-llm-inference` (SPEC-041 to SPEC-050)
- `lite-llm-security` (SPEC-051 to SPEC-060)
- `lite-llm` orchestrator integration crate and release compliance gate

Optional specs `SPEC-061` to `SPEC-075` are intentionally out of scope for this documentation set unless explicitly requested.

## Documentation Index

### Architecture
- [System Architecture](architecture/system-architecture.md)
- [Spec Coverage and Mapping](architecture/spec-coverage.md)

### API
- [Orchestrator API](api/orchestrator-api.md)
- [Mode Entrypoints](api/mode-entrypoints.md)

### Operations
- [Release Gate](operations/release-gate.md)
- [Testing and CI](operations/testing-and-ci.md)

### Security
- [Security Model](security/security-model.md)

### Recovery
- [Recovery Playbook](recovery/recovery-playbook.md)

### Deployment
- [Production Backends](deployment/production-backends.md)

### Reference
- [Crate Catalog](reference/crate-catalog.md)

## Canonical Compliance Source
The source of truth for release gating is the compliance matrix and gate tests in:

- `../lite-llm/src/spec_gate.rs`

## Versioning
This docs set tracks the codebase release cadence and is versioned through [CHANGELOG.md](CHANGELOG.md).
