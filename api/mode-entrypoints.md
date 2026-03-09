# Mode Entrypoints

## Training Mode
`start_training(config)` initializes training control-plane handles:

- curriculum scheduler
- accumulation state
- distributed checkpoint repository
- replay context

Use this mode for SPEC-031..040 workflows.

## Inference Mode
`start_inference(config)` initializes inference control-plane handles:

- TierSet selector and selection result
- deterministic inference pipeline
- streaming runtime with KV cache config

Use this mode for SPEC-041..050 workflows.

## Replay Mode
`start_replay(config)` validates expected vs observed replay streams and returns replay metadata:

- replay hash
- event count

Use this mode for deterministic replay verification gates.

## Recovery Mode
`start_recovery(config)` executes recovery flow:

- runtime transition to recovery and restore
- distributed recovery action derivation
- optional snapshot restore
- resumed runtime status

Use this mode for restart and fault-recovery operations.

## Active Mode Tracking
The orchestrator tracks current active mode:

- `Training`
- `Inference`
- `Replay`
- `Recovery`

This mode state is useful for diagnostics and control-plane assertions.

## Related Files
- `../lite-llm/src/mode.rs`
- `../lite-llm/src/orchestrator.rs`
