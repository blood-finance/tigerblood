# `tigerblood` — Agent & Contributor Guide

TigerBeetle-inspired double-entry accounting server, non-blocking `std.sys.Poll` TCP server, and live multi-node VSR replicated cluster (`v0.3.0`, verified on Blood `0.0.28`).

## 1. Fast Orientation
```sh
blood map .                       # Package symbols
blood show tigerblood.ClusterNode # VSR + Ledger state machine
```

## 2. File Map
- `wire.blood` — `TGBL` & `TGB2` HMAC-SHA256 authenticated client framing (`needs {}`).
- `peer_wire.blood` — `TBPR` authenticated replica-to-replica VSR wire codec (`needs {}`).
- `storage.blood` — Durable WAL store (`WalStore`), exclusive file lock, CRC-32 chained frames, atomic `.vsr` sidecar checkpoints.
- `cluster.blood` — Pure deterministic `blood_vsr` + `blood_ledger` replicated state machine (`needs {}`).
- `poll_server.blood` & `cluster_net.blood` — Non-blocking `std.sys.Poll` TCP servers with bounded slots and `idle_timeout_ms` / `frame_timeout_ms` slowloris eviction.
- `server.blood` — Wire request dispatch (`handle_wire_request`) and client roundtrip helpers.
- `vopr.blood`, `cluster_vopr.blood` — Deterministic fault-injection simulators (drops, partitions, crashes, recoveries).
- `main.blood` — CLI (`start`, `cluster-node`, `sim`, `cluster-vopr`, `ping`, `smoke`, `cluster-status`).
- `tigerblood_tests.blood`, `wire_tests.blood`, `hardening_tests.blood`, `bench_tests.blood` — Tests & benchmarks.

## 3. Hard Invariants
- **Capability boundary:** `blood_ledger` and `blood_vsr` deps remain `caps: []`; `wire.blood`, `peer_wire.blood`, `cluster.blood`, and VOPR cores declare `needs {}`.
- **Zero floats & exact conservation:** Every committed op preserves double-entry debit == credit conservation across WAL replay and view changes.
- **Fail closed:** Reject invalid HMAC tags, replayed sequence numbers, truncated frames, and poisoned stores.
- **Lint clean:** `blood lint` (`{"lexicon": true}`) must report `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 85
```
