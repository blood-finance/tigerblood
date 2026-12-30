<div align="center">
  <img src="assets/hero-banner.png" alt="tigerblood — Replicated Double-Entry Accounting Engine & VSR Cluster in Blood" width="100%" />
</div>

<p align="center">
  <strong>TigerBeetle-inspired accounting server, 3/5-node VSR cluster &amp; VOPR simulator.</strong>
</p>

<p align="center">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.26-dc2626?style=flat-square" alt="Blood 0.0.26" /></a>
  <img src="https://img.shields.io/badge/caps-%5B.Fs%2C%20.Net%2C%20.Stdio%2C%20.Env%5D-30363d?style=flat-square" alt="caps: [.Fs, .Net, .Stdio, .Env]" />
  <a href="https://github.com/jackrdye/blood-mutants"><img src="https://img.shields.io/badge/mutants-87.60%25-238636?style=flat-square" alt="Mutation kill rate 87.60%" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-1f6feb?style=flat-square" alt="MIT OR Apache-2.0" /></a>
</p>

<p align="center">
  <a href="#quickstart">Quickstart</a> ·
  <a href="#verification--performance-scorecard">Scorecard</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="https://github.com/blood-finance">Blood Finance Org</a>
</p>

<p align="center">
  <img src="assets/demo.gif" alt="tigerblood live demo: 3-node VSR cluster VOPR fault simulation" width="100%" />
</p>

> [!WARNING]
> **Pre-alpha / unaudited.** Built on pre-alpha `anomalyco/blood` (`v0.0.26`). Not audited and not intended for production real-money funds — use synthetic data only.

## Watch a 3-Node Primary Crash & Recovery Replay

Replay a deterministic 3-node primary crash, view change, new-primary commit, and old-primary recovery with zero lost transfers straight from the test suite:

```sh
blood test -k 'Primary crash'
```

Or build once and unleash the multi-node VSR + Ledger VOPR fault simulator (message drops, duplicates, reorderings, asymmetric partitions, primary & backup crashes, view changes, and post-heal liveness probes):

```sh
blood build tigerblood.main --release -o tigerblood
./tigerblood cluster-vopr --seeds 10 --ticks 120 --nodes 3
```

```text
  seed=1 [PASS] nodes=3 views=5 ops=39 txs=18/19 msgs=464/159 crashes=0p/3b rec=3 vol=WideSum { hi2: 0, hi: 0, lo: 22458 }
  ...
tigerblood cluster-vopr [PASS] seeds=10 nodes=3 ticks=120 elapsed=22ms
  committed ops : 361 (transfers applied: 140, rejected: 159)
  faults healed : 54 views, 26 partitions, 20 crashes, 20 recoveries (0 safety/ledger divergences)
```

## Quickstart

```sh
blood build tigerblood.main --release -o tigerblood

# Print version
./tigerblood version

# Run the multi-node VSR + Ledger VOPR fault simulator (3-node or 5-node)
./tigerblood cluster-vopr --seeds 10 --ticks 120 --nodes 3
./tigerblood cluster-vopr --seeds 5 --ticks 140 --nodes 5

# Run the single-node durable WAL VOPR crash/duplicate/torn-tail/bit-flip simulator
./tigerblood sim --seed 42 --ops 10000

# Start a durable single-node localhost TCP accounting server (exclusive WAL lock)
./tigerblood start --data ./ledger.wal --port 3000

# In another terminal: ping & run verified smoke batch (use a disposable WAL; smoke creates IDs 1, 2 & tx 10)
./tigerblood ping --port 3000
./tigerblood smoke --port 3000
```

> Star `tigerblood` to follow VSR replication, WAL recovery, and `v0.3+` live multi-node TCP transport milestones.

## Verification & Performance Scorecard

| Axis | Verified Status (`Blood 0.0.28 #43475fb3` check/lint/test; fuzz/mutants/benches `0.0.26`, Apple Silicon) |
| :--- | :--- |
| **Capability Isolation** | Server: `[.Fs, .Net, .Stdio, .Env]` · `blood_ledger@v0.1.0`: **`caps: []`** · `blood_vsr@v0.1.0`: **`caps: []`** · Cluster + VOPR engines: `needs {}` |
| **Checks & Sanitizers** | `blood check --all-errors` · **`0`** lint (`lexicon: true`) · **20/20** VM & `-O3` · `--guard=underflow` · `--asan` |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (50,822 wire + `ClusterOp` codec cases / 111 edges) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **87.60%** (339/387 killed, **0 unviable**, 2 timeouts across all 6 source files) |
| **Multi-Node & WAL VOPR** | **100/100** native `-O3` 3-node & 5-node VSR+Ledger fault seeds (drops, dups, reorders, asymmetric partitions, primary & backup crashes + recoveries, conflicting duplicate submits, post-heal probe liveness) + **100/100** single-node real-`WalStore` crash/torn-tail/bit-flip seeds + golden `seed=1` / `seed=2` / `seed=42` pins |
| **Native `-O3` Speed** | `wire_frame_roundtrip_10`: **4.62 µs** · `vopr_500_ops`: **467.0 µs** · `cluster_commit_50_transfers` (3-node VSR+Ledger+full WAL/transfer verification): **3.70 ms** |

## Architecture

Manifest capabilities: `caps: [.Fs, .Net, .Stdio, .Env]` (`blood_ledger@v0.1.0` and `blood_vsr@v0.1.0` both granted `caps: []`).

| Layer | Source | Capabilities / Needs |
| :--- | :--- | :--- |
| **Accounting Kernel & WAL v2 Codec** | [`blood-finance/blood-ledger`](https://github.com/blood-finance/blood-ledger) (`v0.1.0`) | **`caps: []`** (zero host services; 192-bit `WideSum` conservation + chained IEEE CRC-32 `BLWL` v2 WAL frames) |
| **Viewstamped Replication Consensus** | [`blood-finance/blood-vsr`](https://github.com/blood-finance/blood-vsr) (`v0.1.0`) | **`caps: []`** (pure deterministic VRR 2012 state machine: `Prepare` / `PrepareOk` / `Commit` / `StartViewChange` / `DoViewChange` / `StartView` / `RequestPrepare`) |
| **Replicated Accounting Cluster** | `cluster.blood` (`ClusterOp` canonical binary codec + 64-bit FNV-1a payload-hash verification before execution, `ClusterNode`, `ClusterBatch`, `ReplicatedCluster`, crash + full committed-log ledger/WAL replay via `crash_node`/`recover_node`, 3-axis `verify_cluster_ledger_invariants`) | Pure deterministic state machine (`needs {}`) |
| **Multi-Node Cluster VOPR Simulator** | `cluster_vopr.blood` (`ClusterVoprConfig`, `ClusterVoprReport`, `run_cluster_vopr`: Phase 1 chaos with drops, dups, wave reordering, asymmetric partitions, primary & backup crashes/recoveries, view changes, overdrafts, linked chains, holds & expirations; Phase 2 heal + post-heal probe transfer liveness proof) | Pure deterministic simulation (`needs {}`) — identical `(seed, ClusterVoprConfig)` reproduces bit-for-bit identical reports |
| **Single-Node WAL VOPR Simulator** | `vopr.blood` (drives real `WalStore` + `handle_wire_request` over internal `MemFs` with SplitMix64 PRNG, torn tails, recovery-mode bit-flip probes, and full per-account snapshot diffs) | Pure deterministic simulation (`needs {}`) |
| **Durable Single-Node WAL Store** | `storage.blood` (`linear struct WalStore`, exclusive `FlockMode.ExclusiveNonBlocking` lock, post-lock sizing & recovery sync barrier, parent-dir fsync on creation, canonicalized atomic `BLWL` v2 batch frames, fail-closed `poisoned` latch, `SyncMode.Stable`) | `needs { std.sys.Fs }` |
| **Binary TCP Wire Server & Client** | `wire.blood` + `server.blood` (`TGBL` CRC-32 framed protocol, server-assigned monotonic timestamps, `MAX_REQUESTS_PER_CONNECTION = 1024` per-connection request cap, `OP_EXPIRE_PENDING`, per-item `(index, error_code)` batch errors, opaque wire error codes) | `needs { std.sys.Net, std.sys.Fs }` (`run_tcp_server_with_banner` also `std.sys.Stdio`) |

## Scope & Single-Node TCP Caveats (`v0.2.0`)

- **Simulation vs. live TCP:** Multi-node VSR consensus (`blood_vsr`) and fault injection run purely in-memory with zero network I/O (`cluster-vopr`); live network serving (`./tigerblood start`) is a localhost-only, unauthenticated single-node durable WAL TCP server (`v0.3+` scope: multi-node TCP transport, auth/TLS, concurrent `.Poll` multiplexing).
- **Socket & WAL caveats:** Sequential requests per connection are bounded at `MAX_REQUESTS_PER_CONNECTION` (`1,024`). `std.sys.Net` in Blood `0.0.26` does not yet expose socket `SO_RCVTIMEO` read deadlines (so an idle local client can hold the accept loop open until it disconnects), and repeated `OP_EXPIRE_PENDING` calls append WAL frames unconditionally.

## Verification & Benchmarks

Verified on Apple Silicon (`macos-arm64`, Blood `0.0.26` `#26b18274`; benchmark timings vary with CPU model and machine load):

```sh
blood pkg lock
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --seeds 0:100 --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

| Benchmark | Sampled Median (`-O3`) | p95 | Peak RSS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `tigerblood.bench_wire_frame_roundtrip_10` | **4,621 ns/iter** | 4,661 ns | 2.0 MiB | Pure in-memory wire codec: encode + CRC-32 + decode 10-transfer `TGBL` frame (excludes disk `fsync`) |
| `tigerblood.bench_vopr_500_ops` | **467.0 µs/iter** | 487.2 µs | 3.3 MiB | Full 500-op deterministic single-node VOPR run driving real `WalStore` + `handle_wire_request` + crash/replay snapshot assertions |
| `tigerblood.bench_cluster_commit_50_transfers` | **3.70 ms/iter** | 3.72 ms | 2.6 MiB | Full 3-node VSR consensus (`Prepare` -> `PrepareOk` -> `Commit`) + FNV-1a payload verification + `blood_ledger` apply + chained WAL frames + continuous per-wave WAL chain CRC-32 & transfer-record equivalence checks |

## Contributing & Security

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
