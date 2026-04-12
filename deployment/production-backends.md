# Production Backends

This document describes the production-grade backend implementations added in v0.2.0 that replace in-memory and stub implementations with real, scalable infrastructure.

## Overview

Lite LLM v0.2.0 introduces production-ready backends across five major subsystems:

| Subsystem | Previous | Production Backend |
|-----------|----------|-------------------|
| Transport | In-memory tagged queue | gRPC over tokio + tonic |
| Crypto | XOR-stream cipher, FNV hash | AES-256-GCM, SHA-256/512, Ed25519 |
| Storage | In-memory artifact store | Async filesystem, S3/GCS/MinIO |
| GPU | CPU-only tensor ops | CUDA via cudarc + cuBLAS |
| Training | Sync single-node | Async distributed with checkpointing |

## gRPC Transport Backend

### Module: `lite_llm_distributed::grpc_transport`

The gRPC transport replaces the in-memory message queue with real network communication between cluster nodes. It is built on **tokio** for async I/O and **tonic** for gRPC service definitions.

#### Key Types

- **`GrpcTransport`** -- implements both `AsyncTransport` and the sync `Transport` trait for backward compatibility
- **`GrpcTransportConfig`** -- endpoint configuration with listen address, peer map, world size, and rank
- **`AsyncTransport`** trait -- async interface for `send_async`, `recv_async`, and `barrier_async`

#### Features

- Tagged message passing with monotonic tag ordering
- Barrier synchronization across all ranks
- Rank validation and out-of-range error handling
- Local message queue for same-node buffering
- Backward-compatible sync `Transport` implementation

#### Feature Flag

```toml
lite-llm-distributed = { version = "0.2", features = ["grpc-transport"] }
```

The `grpc-transport` feature enables tonic/prost dependencies and the full async transport stack.

## Cryptography Stack

### Modules: `lite_llm_security::encryption`, `lite_llm_security::integrity`

The crypto stack was upgraded from deterministic hash functions to industry-standard cryptographic primitives.

#### AES-256-GCM Encryption

- **Algorithm**: AES-256-GCM authenticated encryption (AEAD)
- **Key derivation**: SHA-256-based HKDF-like derivation from master key + tier + seed
- **Nonce**: 96-bit nonce with encoded context prefix ("LLMK") and seed
- **Auth tag**: 16-byte GCM authentication tag appended to ciphertext

Key functions:
- `encrypt_shard_at_rest()` -- encrypts model shards with per-tier key derivation
- `decrypt_shard_at_rest()` -- verifies auth tag before returning plaintext
- `compute_shard_digest()` -- SHA-256 integrity digest

#### SHA-256 / SHA-512 Integrity

- **`ArtifactDigest`** -- supports both SHA-256 and SHA-512 algorithms
- **`CryptographicDigestVerifier`** -- constant-time comparison to prevent timing side-channels
- Deterministic digest computation for artifact verification

#### Ed25519 Digital Signatures

- **`Ed25519KeyPair`** -- keypair generation using OS RNG (`OsRng`)
- **`SecureModelManifest`** -- cryptographically signed model manifest with canonical serialization
- **`SignatureVerifier`** -- registers public keys and verifies Ed25519 signatures on manifest hashes
- **`SecureModelLoader`** -- end-to-end model loading with integrity + signature + shard digest verification

#### Feature Flag

```toml
lite-llm-security = { version = "0.2", features = ["crypto"] }
```

The `crypto` feature is enabled by default and pulls in `aes-gcm`, `sha2`, `ed25519-dalek`, and `zeroize`.

## Storage Backends

### Module: `lite_llm_storage::cloud_backend`

The storage layer provides an `AsyncBackend` trait with implementations for local filesystem and cloud object storage.

#### FilesystemBackend

- Async I/O via `tokio::fs`
- Atomic writes (write to temp file, then rename) to prevent partial reads
- Path traversal prevention
- Directory auto-creation
- Supports local disks, NFS, and network mounts

#### S3Backend (cloud-backends feature)

- AWS S3, Google Cloud Storage, and MinIO support
- Uses AWS SDK for Rust with automatic credential resolution
- Paginator-based listing for large buckets
- Configurable bucket, prefix, and endpoint URL

#### StorageBackendConfig

```rust
// Local filesystem
StorageBackendConfig::filesystem("/data/lite-llm/checkpoints")

// AWS S3
StorageBackendConfig::s3("my-bucket", "checkpoints/")

// MinIO (self-hosted S3-compatible)
StorageBackendConfig::minio("http://minio:9000", "my-bucket", "prefix/")
```

#### Feature Flag

```toml
lite-llm-storage = { version = "0.2", features = ["cloud-backends"] }
```

The `cloud-backends` feature enables `aws-sdk-s3` and `aws-config` dependencies.

## GPU Backend

### Modules: `lite_llm_inference::gpu_backend`, `lite_llm_inference::modern_layers`, `lite_llm_training::gpu_training`

The GPU backend provides CUDA-accelerated tensor operations and modern transformer architecture components.

#### CUDA Tensor Operations

- **`Tensor`** -- unified CPU/GPU tensor type with automatic device placement
- **`GpuDeviceManager`** -- singleton managing CUDA devices, cuBLAS handles, and memory tracking
- **`CublasHandle`** -- safe wrapper around cuBLAS for f32 GEMM operations
- **`cuda_info()`** -- reports available GPU devices and properties

#### Modern Transformer Layers (2024-2026 Architecture)

- **RoPE (Rotary Position Embedding)** -- pre-computed cos/sin cache for efficient rotary embedding application
- **RMSNorm** -- root mean square normalization (cheaper alternative to LayerNorm)
- **SwiGLU** -- Swish-gated feed-forward network replacing GELU
- **Grouped-Query Attention (GQA)** -- KV head sharing to reduce cache memory footprint
- **ModernFeedForward** -- complete FFN block combining RMSNorm + SwiGLU

#### GPU Training Operations

- **`GpuTrainingStep`** -- wraps optimizer with automatic mixed precision (AMP) and gradient scaling
- **`TrainingMetrics`** -- tracks loss, throughput, GPU utilization per step
- **Async checkpointing** -- `save_checkpoint_async` / `load_checkpoint_async` with deterministic fingerprints

#### Feature Flag

```toml
lite-llm-inference = { version = "0.2", features = ["cuda"] }
```

The `cuda` feature enables `cudarc` with cublas support. You should also specify a CUDA version feature:

```toml
lite-llm-inference = { version = "0.2", features = ["cuda", "cudarc/cuda-12060"] }
```

Available CUDA version features: `cuda-12060`, `cuda-12050`, `cuda-12040`, `cuda-12030`, `cuda-12020`, `cuda-12010`, `cuda-12000`, `cuda-11080`, `cuda-11070`, `cuda-11060`, `cuda-11050`, `cuda-11040`.

## Async Training Loop

### Module: `lite_llm::async_training`

The async training layer provides distributed training orchestration with checkpointing and telemetry.

#### Key Types

- **`AsyncTrainingHandle`** -- async wrapper around sync training with checkpoint I/O and metrics
- **`AsyncInferenceHandle`** -- async wrapper with streaming generation and telemetry
- **`ClusterOrchestrator`** -- coordinates distributed training/inference across workers
- **`DistributedTrainingConfig`** -- world size, steps, learning rate, checkpoint interval, worker configs

#### Training Loop Features

- Async step execution with per-step loss tracking
- Periodic checkpoint saving every N steps
- Automatic mixed precision (AMP) with gradient scaling
- Training metrics: loss, learning rate, tokens/sec, GPU utilization
- Checkpoint persistence through async storage backend

#### Distributed Training Features

- Worker spawning with gRPC transport per worker
- Barrier synchronization at checkpoint intervals
- Per-worker metric collection
- Graceful shutdown with runtime lifecycle management
- Distributed inference with prompt broadcasting

## Enabling Production Mode

### Minimal Production Configuration

```toml
[dependencies]
lite-llm = "0.2"
lite-llm-runtime = "0.2"
lite-llm-distributed = { version = "0.2", features = ["grpc-transport"] }
lite-llm-storage = { version = "0.2", features = ["cloud-backends"] }
lite-llm-training = "0.2"
lite-llm-inference = { version = "0.2", features = ["cuda"] }
lite-llm-security = "0.2"
```

### Feature Flag Summary

| Feature | Crate | Enables |
|---------|-------|---------|
| `grpc-transport` | lite-llm-distributed | tonic, prost, async gRPC transport |
| `cloud-backends` | lite-llm-storage | aws-sdk-s3, aws-config |
| `cuda` | lite-llm-inference | cudarc, cublas, GPU tensors |
| `crypto` | lite-llm-security | aes-gcm, sha2, ed25519-dalek, zeroize (default) |

### Runtime Configuration

Production deployments should configure:

1. **gRPC endpoints** -- `GrpcTransportConfig::for_localhost_cluster()` for single-node, or custom peer addresses for multi-node
2. **Storage backend** -- `StorageBackendConfig::filesystem()` for local, `s3()` for cloud
3. **AMP toggle** -- `use_amp: true` in `WorkerConfig` for mixed-precision training
4. **Checkpoint directory** -- persistent path for training checkpoint storage

### Verification

Run the full test suite to verify all backends are correctly configured:

```bash
cargo test --all-features
```

The release gate tests in `lite-llm/src/spec_gate.rs` validate determinism, security, and recovery guarantees.
