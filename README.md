# `tigerblood`

> **Experimental / Pre-Alpha — Unaudited:** Built on pre-alpha `anomalyco/blood` (`v0.0.26`). Single-node, localhost-only, unauthenticated durable WAL server + VOPR deterministic fault simulator (`v0.1.0`; multi-node VSR/Raft consensus, authentication/TLS, and concurrent non-blocking connection multiplexing deferred to `v0.2+`). Unaffiliated with TigerBeetle. Because the `v0.1.0` accept loop is single-threaded without per-connection read deadlines, an idle local client can block subsequent connections until it disconnects, and repeated `OP_EXPIRE_PENDING` calls append WAL frames unconditionally. Not audited and not intended for production real-money workloads yet.

**`tigerblood`** is a standalone TigerBeetle-inspired financial accounting server & deterministic VOPR crash-fault simulator written in [Blood](https://github.com/anomalyco/blood) — powered directly by our pure `caps: []` double-entry accounting kernel [`blood-finance/blood-ledger`](https://github.com/blood-finance/blood-ledger).

## Verification & Performance Scorecard

| Axis | Verified Status (`Blood 0.0.26 #26b18274`, Apple M4 Max) |
| :--- | :--- |
| **Capability Isolation** | Server: `[.Fs, .Net, .Stdio, .Env]` · `blood_ledger` dep: **`caps: []`** · VOPR engine: `needs {}` |
| **Checks & Sanitizers** | `blood check --all-errors` · `0` lint · 8/8 VM & `-O3` · `--guard=underflow` · `--asan` *(note: `--ubsan` also passes, instruments C/ObjC only)* |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (31,843–39,038 wire cases / 88 edges observed across runs) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **91.15%** (175/192 killed, **0 unviable**, **100%** on `wire.blood`, **95.65%** on `storage.blood`) |
| **Deterministic VOPR** | **500/500** native `-O3` real-`WalStore` crash/torn-tail/bit-flip seeds + golden `seed=42` & `seed=2663` regressions + `FaultyWriteFs` poison tests |
| **Native `-O3` Speed** | `wire_frame_roundtrip_10`: **4.04 µs** (pure codec) · `vopr_500_ops`: **404.3 µs** (quiet M-series) |

## Architecture

Manifest capabilities: `caps: [.Fs, .Net, .Stdio, .Env]` (`blood_ledger` dep granted `caps: []`).

| Layer | Source | Capabilities / Needs |
| :--- | :--- | :--- |
| **Accounting Kernel & WAL v2 Codec** | [`blood-finance/blood-ledger`](https://github.com/blood-finance/blood-ledger) | **`caps: []`** (zero host services; 16-bit truncated IEEE CRC-32 header check + chained IEEE CRC-32 frame check) |
| **VOPR Deterministic Fault Simulator** | `vopr.blood` (drives the real `WalStore` + `handle_wire_request` over internal `MemFs` with SplitMix64 PRNG, simulated drop/duplicate steps, torn tails, in-memory bit-flip recovery probes, and full per-account snapshot diffs) | Pure deterministic simulation (`needs {}`) — identical `(seed, VoprConfig)` reproduces bit-for-bit identical `trace_hash` and report |
| **Durable Single-Node WAL Store** | `storage.blood` (`linear struct WalStore`, exclusive `FlockMode.ExclusiveNonBlocking` lock, post-lock sizing & recovery sync barrier, parent-dir fsync on creation, canonicalized atomic `BLWL` v2 batch frames, zero duplicate bloat on account/transfer retries, fail-closed `poisoned` latch on write/sync errors, `SyncMode.Stable` — `F_FULLFSYNC` on macOS) | `needs { std.sys.Fs }` |
| **Binary TCP Wire Server & Client** | `wire.blood` + `server.blood` (`TGBL` CRC-32 framed protocol, server-assigned monotonic logical timestamps, `OP_EXPIRE_PENDING` sweep op, full per-item `(index, error_code)` batch errors, per-connection fault isolation, opaque wire error codes) | `needs { std.sys.Net, std.sys.Fs }` (`run_tcp_server_with_banner` also `std.sys.Stdio`) |

## Quickstart

```sh
blood build --release -o tigerblood

# Run the deterministic VOPR crash/duplicate/torn-tail/bit-flip simulator
./tigerblood sim --seed 42 --ops 10000

# Start a durable single-node localhost TCP accounting server (exclusive WAL lock)
./tigerblood start --data ./ledger.wal --port 3000

# In another terminal: ping & run verified smoke batch (use a disposable WAL; smoke creates IDs 1, 2 & tx 10)
./tigerblood ping --port 3000
./tigerblood smoke --port 3000
```

## Verification & Benchmarks

Verified on Apple Silicon (`macos-arm64`, Blood `0.0.26` `#26b18274`; benchmark timings vary with CPU model and machine load):

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --seeds 2663:1 --release --engine native   # historical WAL length-corruption regression seed
blood test --seeds 0:500 --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

- **Sanitizers & Fuzzing:** Clean across 8 test blocks under `--guard=underflow`, `--asan`, 500/500 real-`WalStore` native `-O3` VOPR fault seeds, `FaultyWriteFs` fail-closed `StorePoisoned` latch tests, and timed VM `--fuzz 5s` (0 failures).
- **Mutation Testing:** Verified unfiltered with [`jackrdye/blood-mutants`](https://github.com/jackrdye/blood-mutants) (`blood-mutants --repo . --workers 8`) at **91.15% raw kill rate (175/192 viable mutants, 0 unviable, 2 timeouts)** — `wire.blood` **100%** (67/67), `storage.blood` **95.65%** (22/23), `server.blood` **91.89%** (34/37), `vopr.blood` **80.00%** (52/65).

| Benchmark | Sampled Median (`-O3`, quiet M-series) | Peak RSS | Notes |
| :--- | ---: | ---: | :--- |
| `tigerblood.bench_wire_frame_roundtrip_10` | **4,041 ns/iter** | 1.9 MiB | Pure in-memory wire codec: encode + CRC-32 + decode 10-transfer `TGBL` frame (~2.47M transfers/sec; excludes disk `fsync`) |
| `tigerblood.bench_vopr_500_ops` | **404.3 µs/iter** | 3.3 MiB | Full 500-op deterministic VOPR run driving real `WalStore` + `handle_wire_request` + crash/replay snapshot assertions |

## Contributing & Security

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
