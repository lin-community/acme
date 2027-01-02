# Architecture — `acme` (`0.3.4`)

## 1. Role & DAG Layering

`acme` is a **Tier 2** pure-Lin RFC 8555 ACME v2 automated certificate management client for the Lin programming language (`>=0.22.0`).

- **Purity**: 100% `[pure]` Lin — zero `unsafe`, zero FFI. Core Sans-IO protocol, JWS, and CSR/X.509 validation modules are transport-agnostic; the live HTTP/TLS driver (`src/client.lin`) runs on `HAS_NET` targets.
- **Direct Dependencies**:
  - `lin-community/asn1` (`>=0.1.5`): DER CSR construction (`BuildCsrDer`), PEM chain decoding (`ParseCertificateChainPem`), and X.509 v3 summary parsing (`ParseX509Summary`).
  - `lin-community/grove` (`>=0.7.0`, `features = ["http"]`): `grove.http` TLS 1.3 HTTP client transport.
  - `lin-community/jwt` (`>=0.4.0`): Base64URL and JWS utilities.
  - `lin-community/tls` (`>=0.5.0`): `MatchDnsName` SAN hostname verification.
  - Lin `std.crypto`: native Ed25519 account key signing (`Ed25519KeyPair`) and SHA-256.
- **Downstream Consumers**: `edge`, `bastion`, `arbor`, and automated TLS certificate rotation daemons.

## 2. Module Map & Protocol Flow

| Module | Responsibility |
| --- | --- |
| `src/errors.lin` | `AcmeErrorKind` & `AcmeError` structured errors |
| `src/types.lin` | `AcmeLimits`, `AcmeDirectory`, `AcmeAccountKey`, `AcmeOrder`, `AcmeChallengeType`, `ChallengeHook`, `AcmeClientOptions`, `AcmeCertificate` |
| `src/jws.lin` | RFC 7638 canonical JWK thumbprint, RFC 8555 JWS strict `jwk` vs `kid` header switching, `ComputeKeyAuthorization`, `ComputeDns01Txt` |
| `src/protocol.lin` | HTTPS/loopback URL & domain validation, Directory / Order / Authorization / RFC 7807 Problem JSON codecs |
| `src/cert.lin` | `asn1`-backed Ed25519 CSR builder, certificate chain & SAN validation, deterministic `NeedsRenewalAt` |
| `src/client.lin` | `HAS_NET` `AcmeClient` state machine over `grove.http` with `Mutex[AcmeMutableState]`, nonce caching, `badNonce` retry, and lock-free `ChallengeHook` execution |

```text
GET directory ─▶ HEAD newNonce ─▶ POST newAccount (JWS jwk) ─▶ POST newOrder (JWS kid)
                                                                       │
ChallengeHook.present (lock-free) ─▶ POST challenge ─▶ poll authz ─▶ ChallengeHook.cleanup (always)
                                                                       │
                                      BuildCsrDer ─▶ POST finalize ─▶ GET certificate ─▶ ParseX509 + MatchDnsName
```

## 3. Security Contracts & Failure Degradation

- **Strict JWS Switching**: Registration (`newAccount`) emits `jwk` and forbids `kid`; all post-registration requests (including POST-as-GET empty payloads) emit `kid` and forbid `jwk`.
- **HTTPS-by-Default**: Non-`https://` directory and endpoint URLs are rejected with `.InvalidUrl`; plain `http://` is permitted only when `allowLoopbackHttp = true` AND the host is loopback (`127.0.0.1`, `localhost`, `::1`).
- **Pre-Allocation Budgets & Retry Caps**: `AcmeLimits.maxResponseBytes` defaults to `1 MiB` (`1048576` bytes, returning `.LimitExceeded` if exceeded); `maxNonceRetries` is hard-capped at `0..=3` for `urn:ietf:params:acme:error:badNonce` recovery.
- **Lock-Free Hooks (P8)**: `ChallengeHook.present` and `ChallengeHook.cleanup` always execute strictly outside `Mutex[AcmeMutableState]`, and `cleanup` runs on both success and failure paths to avoid leaking dangling TXT records or challenge tokens.

## 4. Explicit Non-Goals

- No bundled cloud DNS provider SDKs (Route53, Cloudflare, Aliyun DNS, etc.) — inject DNS automation via `ChallengeHook`.
- No `TLS-ALPN-01` challenge responder in `0.3.4` (`HTTP-01` and `DNS-01` only).
- No built-in background cron scheduler or on-disk key storage; callers drive renewal via `NeedsRenewalAt` + `supervisor`/`kv`/`hsm`.
