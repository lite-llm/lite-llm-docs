# Testing and CI

## Local Test Strategy
Run per-crate tests for fast iteration, then run integration crate tests.

### Per-crate
```bash
cd ../lite-llm-runtime && cargo test
cd ../lite-llm-distributed && cargo test
cd ../lite-llm-storage && cargo test
cd ../lite-llm-training && cargo test
cd ../lite-llm-inference && cargo test
cd ../lite-llm-security && cargo test
```

### Integration
```bash
cd ../lite-llm && cargo test
```

## Formatting
Run formatter in each edited crate:

```bash
cargo fmt
```

## Recommended CI Stages
1. Lint/format check.
2. Unit tests per crate.
3. `lite-llm` integration tests including spec gate.
4. Package verification (`cargo package --allow-dirty`) per crate for publishability checks.

## Determinism Regression Guidance
For changes touching seeded logic or ordering:

- add/extend same-input-same-output tests
- ensure tie-break ordering remains explicit
- avoid introducing hash-map iteration in deterministic paths
