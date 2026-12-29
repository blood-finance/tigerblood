# `tigerblood`

> **Experimental / Pre-Alpha — Unaudited:** Built on pre-alpha `anomalyco/blood` (`v0.0.26`). Single-node, localhost-only, unauthenticated durable WAL server + VOPR deterministic fault simulator (`v0.1.0`; multi-node VSR/Raft consensus, authentication/TLS, and concurrent non-blocking connection multiplexing deferred to `v0.2+`). Because the `v0.1.0` accept loop is single-threaded without per-connection read deadlines, an idle local client can block subsequent connections until it disconnects. Not audited and not intended for production real-money workloads yet.

**`tigerblood`** is a standalone TigerBeetle-inspired financial accounting server & deterministic VOPR crash-fault simulator written in [Blood](https://github.com/anomalyco/blood) — powered directly by our pure `caps: []` double-entry accounting kernel [`blood-finance/blood-ledger`](https://github.com/blood-finance/blood-ledger).

## Architecture

| Layer | Source | Capabilities |
| :--- | :--- | :--- |
| **Accounting Kernel & WAL v2 Codec** | [`blood-finance/blood-ledger`](https://github.com/blood-finance/blood-ledger) | **`caps: []`** (zero disk, network, clock, or RNG; 16-bit header CRC + 32-bit chained frame CRC) |
| **VOPR Deterministic Fault Simulator** | `vopr.blood` (drives the real `WalStore` + `handle_wire_request` over internal `MemFs` with SplitMix64 PRNG, torn tails, recovery-mode bit-flip probes, and full per-account snapshot diffs) | Pure deterministic simulation (`needs {}`) — identical seed reproduces bit-for-bit identical `trace_hash` and report |
| **Durable Single-Node WAL Store** | `storage.blood` (`linear struct WalStore`, exclusive `FlockMode.ExclusiveNonBlocking` lock, post-lock sizing & recovery sync barrier, parent-dir fsync on creation, canonicalized atomic `BLWL` v2 batch frames, zero duplicate WAL bloat, fail-closed `poisoned` latch, `SyncMode.Stable` / `F_FULLFSYNC`) | `needs { std.sys.Fs }` |
| **Binary TCP Wire Server & Client** | `wire.blood` + `server.blood` (`TGBL` CRC-32 framed protocol, server-assigned monotonic logical timestamps, `OP_EXPIRE_PENDING` sweep op, full per-item `(index, error_code)` batch errors, per-connection fault isolation, opaque wire error codes) | `needs { std.sys.Net, std.sys.Fs }` |

## Quickstart

```sh
blood build --release -o tigerblood

# Run the deterministic VOPR crash/network/bit-flip fault simulator
./tigerblood sim --seed 42 --ops 10000

# Start a durable single-node localhost TCP accounting server (exclusive WAL lock)
./tigerblood start --data ./ledger.wal --port 3000

# In another terminal: ping & run verified smoke batch (use a disposable WAL; smoke creates IDs 1, 2 & tx 10)
./tigerblood ping --port 3000
./tigerblood smoke --port 3000
```

## Verification & Benchmarks

Measured on Apple Silicon (`macos-arm64`, Blood `0.0.26`, `-O3`):

```sh
blood check
blood lint
blood test
blood test --release --engine native
blood test --seeds 2663:1 --release --engine native
blood test --seeds 0:500 --release --engine native
blood test --release --guard=underflow
blood test --release --ubsan
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

- **Sanitizers & Fuzzing:** Clean under `--guard=underflow`, `--ubsan`, `--asan`, 500/500 real-`WalStore` native `-O3` VOPR fault seeds, `FaultyWriteFs` fail-closed `StorePoisoned` latch tests, and `--fuzz 5s` (**39,038 cases**, 0 failures).
- **Mutation Testing:** Verified with [`jackrdye/blood-mutants`](https://github.com/jackrdye/blood-mutants) at **90.67% raw kill rate (175/193 viable mutants; 100% on `wire.blood`, 96.7% on `storage.blood`, ~99.4% non-equivalent, 0 unviable)**.

| Benchmark | Median | p95 | Peak RSS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `tigerblood.bench_wire_frame_roundtrip_10` | **4,041 ns/iter** | 4,062 ns/iter | 1.9 MiB | Pure in-memory wire codec: encode + CRC-32 + decode 10-transfer `TGBL` frame (~2.47M transfers/sec; excludes disk `fsync`) |
| `tigerblood.bench_vopr_500_ops` | **404.3 µs/iter** | 439.1 µs/iter | 3.3 MiB | Full 500-op deterministic VOPR run driving real `WalStore` + `handle_wire_request` + crash/replay snapshot proofs |

## Contributing & Security

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
