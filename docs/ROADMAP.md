# Roadmap — `acme`

## Current State (`0.3.4`)

- Pure-Lin RFC 8555 ACME v2 client (`0 unsafe`, `0 FFI`, `Mutex[AcmeMutableState]`) verified on **Lin 0.22.0** against an ephemeral loopback mock ACME TLS 1.3 server (zero live Internet calls in CI).
- Real `Lin 0.22.0` baselines (`--opt speed`): `BenchComputeDns01Txt` `290.3 ns`, `BenchParseCertChain` `24.7 us`, `BenchBuildAcmeJws` `210.1 us` (`0 B/op`, `0 allocs/op`), `BenchBuildCsrDer` `212.3 us`.

## Staged Evolution

### Stage 1 — Challenge & Key Expansion (`0.3.x` -> `0.4.0`)
- Add `TLS-ALPN-01` (RFC 8737) `acme-tls/1` validation helper generating ephemeral self-signed validation certs via `asn1` + `tls`.
- Add native ECDSA P-256 (`ES256`) leaf CSR signing alongside Ed25519 for wider CA compatibility (Let's Encrypt / ZeroSSL / Pebble).
- Add RFC 8555 External Account Binding (`externalAccountBinding` JWS) for commercial ACME CAs.

### Stage 2 — Interop & Fault-Injection Stress (`0.4.x`)
- Add standalone `>= 60s` concurrent mock-ACME issuance/renewal + `badNonce` / `429 Retry-After` / timeout / corrupt-chain fault-injection stress harness.
- Add optional Pebble local Docker interop test profile (opt-in via env var, never blocking offline CI).

### Stage 3 — Pre-1.0 Stabilization (`1.0.0`)
- Freeze `AcmeClient`, `AcmeAccountKey`, `ChallengeHook`, `AcmeLimits`, and `AcmeErrorKind` APIs (`semver-check 0 breaking`).

## Upstream Prerequisites

- `lin-community/asn1` (`>=0.1.5`): CSR DER encoding & X.509 v3 certificate chain parsing.
- `lin-community/grove` (`>=0.7.0`, `features = ["http"]`): TLS 1.3 HTTP client transport.
- `lin-community/tls` (`>=0.5.0`): SAN DNS matching (`MatchDnsName`) & TLS 1.3 server/client primitives.
- `lin-community/jwt` (`>=0.4.0`): Base64URL & JWS primitives.

## Exit Criteria (S / A / B / C)

| Grade | Exit Criteria |
| --- | --- |
| **C** | Sans-IO directory/order/JWS codecs compile and pass basic unit tests. |
| **B** | Loopback TLS 1.3 mock ACME E2E issuance, `badNonce` retry, lock-free `ChallengeHook`, and SAN validation pass. |
| **A (Current)** | Zero warnings on Lin 0.22.0 (`fmt`/`check --include-tests`/`test` def + `--opt speed` + `--race`), `semver-check 0 breaking`, `0 unsafe`, `Mutex` state lock, real `0.22.0` benchmarks, bilingual README + Tier 2 docs. |
| **S** | `>= 60s` concurrent issuance/renewal + fault-injection (`badNonce`, rate-limit, invalid SAN/chain, oversize response) stress report with `0` unexpected errors and optional Pebble interop suite. |
