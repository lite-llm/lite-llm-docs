# Security Model

## Scope
Covers `SPEC-051` through `SPEC-060` as implemented by `lite-llm-security` and integrated by `lite-llm`.

## Control Planes

### Integrity and Secure Loading
- Manifest shape validation.
- Manifest hash recomputation and comparison.
- Signature verification against registered keys.
- Per-shard digest verification before load.

### Authorization
- Action-level role checks.
- Tier-level tenant and role policy checks.
- Optional downgrade behavior for constrained access.

### Data Protection
- Encryption at rest with deterministic metadata and auth-tag checks.
- In-memory zeroization helpers and zeroization event tracking.

### Auditability
- Deterministic audit hash chain.
- Signature material over chain hash.
- Chain verification and tamper detection.

### Key and Runtime Isolation
- Key rotation/revocation/access policies.
- Capability tokens with expiration and scope checks.
- Syscall and resource-bound sandbox enforcement.

### Compliance and Hardening
- Regulation readiness reports and artifacts.
- Threat checklist coverage and incident response plan templates.

## Release-Critical Security Tests
Validated by `lite-llm` spec gate:

- manifest hash/signature verification checks
- authz allow/deny behavior
- audit chain verification and sequence enforcement

## Implementation References
- `../lite-llm-security/src/integrity.rs`
- `../lite-llm-security/src/access_control.rs`
- `../lite-llm-security/src/audit.rs`
- `../lite-llm-security/src/encryption.rs`
- `../lite-llm-security/src/key_management.rs`
- `../lite-llm-security/src/sandbox.rs`
