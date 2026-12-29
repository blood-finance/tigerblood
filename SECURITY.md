# Security Policy (`tigerblood`)

> **Pre-Alpha / Unaudited:** `tigerblood` `v0.1.0` is an experimental, single-node, localhost-only, unauthenticated WAL server and simulator. Do not expose it to untrusted networks or use it for production real-money workloads.

## Security Scope

High-priority issues for `tigerblood` include:
- Silent WAL data loss, torn-tail recovery corruption, exclusive-lock bypass, or `StorePoisoned` latch bypass
- Wire frame parser traps, payload-length DoS, CRC bypass, or client-forged timestamp acceptance
- VOPR conservation divergence between live state and crash-recovered WAL state

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Security Advisories** ("Security" → "Report a vulnerability") with a minimal reproducer or failing VOPR seed.
