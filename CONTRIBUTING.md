# Contributing to `tigerblood`

`tigerblood` is a TigerBeetle-inspired (unaffiliated) durable accounting server & deterministic VOPR fault simulator powered by [`blood-finance/blood-ledger`](https://github.com/blood-finance/blood-ledger) (`caps: []`).

## Non-Negotiable Invariants

- **Kernel capability isolation:** `blood_ledger` must remain granted `caps: []` in `package.blood`.
- **Fail-closed WAL durability:** Any write or `fsync` error on `WalStore` must latch `poisoned = true` and reject all subsequent financial reads, mutations, wire requests, and connections (`Error.StorePoisoned`; diagnostic metadata such as `is_poisoned()`, `path()`, `wal_bytes()`, and `recovery()` remains readable).
- **Deterministic VOPR:** Identical `(seed, config)` must reproduce bit-for-bit identical `trace_hash` and report counters with zero double-entry conservation violations across simulated drops, duplicate replays, crash/torn-tail recoveries, and in-memory bit-flip probes.

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --seeds 2663:1 --release --engine native
blood test --seeds 0:500 --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 85
```

*(Pass `--include-main` to `blood-mutants` when modifying `main.blood`, or `--allow-empty` on docs-only PRs.)* Contributions are dual-licensed under **`MIT OR Apache-2.0`**.
