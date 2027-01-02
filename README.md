# acme

English | [简体中文](README.zh-CN.md)

Pure-Lin RFC 8555 ACME v2 client built on a Sans-IO protocol core and a `grove.http` TLS 1.3 transport driver.

## Features

- **Sans-IO RFC 8555 Core (`src/protocol.lin`, `src/jws.lin`, `src/cert.lin`)**: Directory, Order, Authorization, Challenge, and RFC 7807 Problem JSON codecs with strict URL checks and pre-allocation limits.
- **Account Keys (`EdDSA` / `ES256`)**: Native Ed25519 account key signing via `std.crypto` (`Ed25519KeyPair`, zero external `crypto` package dependency) and callback-backed P-256 (`ES256`) signing with RFC 7638 canonical JWK thumbprints.
- **Strict JWS Switching**: Automatically emits `jwk` (never `kid`) on registration (`newAccount`) and `kid` (never `jwk`) on subsequent requests, including POST-as-GET empty payloads.
- **Replay-Nonce & `badNonce` Recovery**: Caches `Replay-Nonce` headers, refreshes via `HEAD newNonce`, and retries `urn:ietf:params:acme:error:badNonce` up to `maxNonceRetries` (hard-capped at `3`).
- **Pluggable `HTTP-01` / `DNS-01` Hooks (P8 Lock-Free)**: `ChallengeHook.present` and `ChallengeHook.cleanup` are always invoked strictly outside the internal `Mutex[AcmeMutableState]` lock, and cleanup runs on both success and failure paths.
- **CSR & Certificate Chain Validation**: Reuses `lin-community/asn1` (`BuildCsrDer`, `ParseCertificateChainPem`, `ParseX509Summary`) and `lin-community/tls` (`MatchDnsName`) to verify leaf SANs and validity timestamps.
- **Deterministic Renewal Check**: `NeedsRenewalAt(notAfterSec, notBeforeSec, nowSec, renewRatio)` provides clock-injected renewal decisions.

## Requirements

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## Installation

Add `acme` to your `lin.toml`:

```toml
[dependencies]
"lin-community/acme" = ">=0.3.4"
```

## Quick Start

```lin
import acme

fun RequestTlsCert() -> acme.AcmeCertificate ! acme.AcmeError {
	let accountKey = try acme.AcmeAccountKey.GenerateEd25519()
	let opts = acme.AcmeClientOptions{
		contact: ["mailto:ops@example.com"]
		termsOfServiceAgreed: true
	}
	var client = try acme.AcmeClient.New("https://acme.example/directory", accountKey, opts)
	defer {
		client.Close()
	}

	let hook = acme.ChallengeHook{
		challengeType: .Http01
		present: (ct: acme.AcmeChallengeType, domain: String, token: String, value: String) => {
			// Serve `value` at http://<domain>/.well-known/acme-challenge/<token>
			_ = ct
			_ = domain
			_ = token
			_ = value
			.Ok(.())
		}
		cleanup: (ct: acme.AcmeChallengeType, domain: String, token: String) => {
			_ = ct
			_ = domain
			_ = token
		}
	}

	let cert = try client.RequestCertificate(["app.example.com"], hook)
	if acme.NeedsRenewalAt(cert.notAfterSec, cert.notBeforeSec, 1770000000, 0.6667) {
		return client.RequestCertificate(["app.example.com"], hook)
	}
	.Ok(cert)
}
```

## Security Defaults & Limits

- **HTTPS Enforced by Default**: Non-`https://` directory and endpoint URLs are rejected with `.InvalidUrl`. Plain `http://` is permitted only when `allowLoopbackHttp = true` AND the host is loopback (`127.0.0.1`, `localhost`, `::1`).
- **Response Size Budget**: `AcmeLimits.maxResponseBytes` defaults to `1 MiB` (`1048576` bytes); oversized responses return `.LimitExceeded`.
- **Retry Cap**: `AcmeLimits.maxNonceRetries` defaults to `3` and rejects values outside `0..=3`.
- **No Live Internet Calls in Tests**: Unit and E2E tests exclusively communicate with an ephemeral loopback mock ACME TLS 1.3 server bound to `127.0.0.1:0`.

## Module Layout

| File | Responsibility |
| --- | --- |
| `src/errors.lin` | `AcmeErrorKind` & `AcmeError` structured errors |
| `src/types.lin` | `AcmeLimits`, `AcmeDirectory`, `AcmeAccountKey`, `AcmeOrder`, `ChallengeHook`, options |
| `src/jws.lin` | RFC 7638 JWK thumbprint, RFC 8555 JWS `jwk`/`kid` switching, `ComputeKeyAuthorization`, `ComputeDns01Txt` |
| `src/protocol.lin` | URL/domain validation, Directory/Order/Authorization/Problem JSON codecs |
| `src/cert.lin` | `asn1`-backed Ed25519 CSR builder, chain/SAN validation, `NeedsRenewalAt` |
| `src/client.lin` | `HAS_NET` `AcmeClient` driver over `grove.http` (`features = ["http"]`, `>=0.7.0`) and `tls >=0.5.0` with lock-free hooks |

## Performance Baselines

Measured with `lin bench --opt speed --time 100ms --samples 3 .` on Apple Silicon (`aarch64-macos`, `Lin 0.22.0`, `0 unsafe`):

| Benchmark | v0.3.3 Pre-Opt | v0.3.4 Optimized | Delta | B/op | allocs/op | Notes |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| `BenchParseCertChain` | 25.6 us | **24.7 us** | **-3.7%** | 11.2 KB | 70 | 2-cert PEM decode + strict DER X.509 v3 & SAN check (`tls 0.5.4`) |
| `BenchBuildCsrDer` | 212.2 us | **212.3 us** | **0.0%** | 1.1 KB | 18 | stack 44B SPKI + `asn1` CSR + Ed25519 sign |
| `BenchBuildAcmeJws` | 210.9 us | **210.1 us** | **-0.4%** | 0 B | 0 | stack 512B signing input + direct JWS assembly + Ed25519 sign |
| `BenchComputeDns01Txt` | 295.3 ns | **290.3 ns** | **-1.7%** | 48 B | 1 | `std.hash.Sha256` + unpadded Base64URL |

## Known Limitations

- `NeedsRenewalAt` relies on the caller's clock; leave safety margin for local clock skew (`notAfterSec <= notBeforeSec` always returns `true`).
- Only `HTTP-01` and `DNS-01` challenge hooks are supported (`TLS-ALPN-01` is not yet implemented).
- Cloud provider DNS SDK integrations are intentionally out of scope; inject them through `ChallengeHook`.
- `0.3.4` replaces the internal `Channel[Bool]` state lock with `Mutex[AcmeMutableState]`, removes the legacy `#ISSUE-058` `grove.http` import alias workaround (verified fixed on Lin `0.22.0`), and updates lockfile dependencies (`grove 0.9.0`, `jwt 0.4.5`, `tls 0.5.4`, `pqc 0.2.6`).

## License

Apache-2.0 — see [LICENSE](LICENSE).
