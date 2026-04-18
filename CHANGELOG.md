# Changelog

All notable documentation changes for `lite-llm-docs` are recorded in this file.

## [0.2.0] - 2026-04-12
### Added
- **Production deployment documentation** (`deployment/production-backends.md`) covering all new backend implementations.
- gRPC transport backend documentation: tokio + tonic based node-to-node communication.
- Cryptography stack documentation: AES-256-GCM, SHA-256/512, Ed25519.
- Storage backend documentation: async filesystem, S3/GCS/MinIO.
- GPU backend documentation: cudarc, cuBLAS, RoPE, RMSNorm, SwiGLU, GQA.
- Async training loop documentation: distributed checkpointing, AMP, metrics tracking.
- Feature flag documentation for all crates.

### Changed
- **lite-llm-runtime**: Added async process lifecycle (`AsyncRuntimeLifecycle`) and async routing with serde-serializable representations. New modules: `async_process`, `async_routing`.
- **lite-llm-distributed**: Added `grpc_transport` module with `AsyncTransport` trait, `GrpcTransport`, and `GrpcTransportConfig`. Added `grpc_client` module with `GrpcTransportClient` for connection pooling and retry logic. Added `grpc_service` module with `GrpcServiceImpl` and `TransportState` for gRPC server handling. Feature flag `grpc-transport` enables tonic/prost.
- **lite-llm-storage**: Added `cloud_backend` module with `AsyncBackend` trait, `FilesystemBackend`, and `S3Backend`. Feature flag `cloud-backends` enables AWS SDK.
- **lite-llm-training**: Added `gpu_training` module with `GpuTrainingStep` (AMP), async checkpoint I/O, and `TrainingMetrics`. Added `trainer` module with core training primitives.
- **lite-llm-inference**: Added `gpu_backend` module with CUDA `Tensor`, `GpuDeviceManager`, `CublasHandle`. Added `modern_layers` module with RoPE, RMSNorm, SwiGLU, GQA, and `ModernFeedForward`. Added `prometheus_exporter` module with `Counter`, `Gauge`, `Histogram`, and `render_metrics()`. Feature flag `cuda` enables cudarc.
- **lite-llm-security**: Replaced XOR-stream cipher with AES-256-GCM authenticated encryption. Replaced FNV hash with SHA-256/SHA-512. Added Ed25519 manifest signing. New types: `SecureModelManifest`, `SecureModelLoader`, `SignatureVerifier`, `Ed25519KeyPair`.
- **lite-llm**: Added `async_training` module with `AsyncTrainingHandle`, `AsyncInferenceHandle`, and `ClusterOrchestrator`.
- Crate catalog updated with dependencies, feature flags, module listings, and test counts for all crates.

### Aligned With
- v0.2.0 codebase with production-ready gRPC, crypto, storage, GPU, and async training backends.
- All SPEC-001..SPEC-060 compliance gates still enforced.
- New deployment and configuration documentation.

## [0.1.0] - 2026-03-01
### Added
- Initial comprehensive documentation structure.
- Architecture documentation for crate boundaries and spec partitioning.
- API documentation for `lite-llm` orchestrator bootstrap and mode entrypoints.
- Operations documentation for release gate and CI testing strategy.
- Security model documentation covering SPEC-051 to SPEC-060 control planes.
- Recovery playbook documenting deterministic restore behavior.
- Crate catalog reference summarizing responsibilities and key modules.

### Aligned With
- `lite-llm` integration API and SPEC-001..060 compliance gate implementation.
- Determinism/security/recovery release checks.
