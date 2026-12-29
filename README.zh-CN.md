# acme

[English](README.md) | 简体中文

基于 Sans-IO 协议核心与 `grove.http` TLS 1.3 传输驱动的纯 Lin RFC 8555 ACME v2 客户端。

## 功能特性

- **Sans-IO RFC 8555 协议核心（`src/protocol.lin`、`src/jws.lin`、`src/cert.lin`）**：完整实现 Directory、Order、Authorization、Challenge 与 RFC 7807 Problem JSON 编解码，内置严格 URL 校验与分配前预算控制。
- **账户密钥（`EdDSA` / `ES256`）**：原生使用标准库 `std.crypto`（`Ed25519KeyPair`，已移除外部 `crypto` 包依赖），并支持外部回调式 P-256（`ES256`）签名与 RFC 7638 规范 JWK 指纹计算。
- **严格 `jwk` / `kid` JWS 切换**：`newAccount` 注册请求强制使用 `jwk`（禁带 `kid`），后续请求强制使用 `kid`（禁带 `jwk`），并支持 POST-as-GET 空载荷签名。
- **`Replay-Nonce` 管理与 `badNonce` 自动重试**：自动缓存响应头 `Replay-Nonce`，缺失时通过 `HEAD newNonce` 刷新，遇到 `urn:ietf:params:acme:error:badNonce` 最多重试 3 次。
- **可插拔 `HTTP-01` / `DNS-01` 钩子（P8 锁外回调）**：`ChallengeHook.present` 与 `ChallengeHook.cleanup` 严格在 `Channel[Bool]` 状态锁之外调用，且成功与失败路径均保证执行清理回调。
- **CSR 生成与证书链校验**：复用 `lin-community/asn1`（`BuildCsrDer`、`ParseCertificateChainPem`、`ParseX509Summary`）与 `lin-community/tls`（`MatchDnsName`），校验证书有效期与 SAN 域名/IP 匹配。
- **确定性续期判断**：提供纯函数 `NeedsRenewalAt(notAfterSec, notBeforeSec, nowSec, renewRatio)`，避免测试与调度依赖真实系统时间。

## 环境要求

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/acme" = "0.3.2"
```

## 快速开始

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
			// 在 http://<domain>/.well-known/acme-challenge/<token> 暴露 `value`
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

## 安全默认值与硬预算

- **默认强制 HTTPS**：非 `https://` 的 Directory 与端点 URL 默认返回 `.InvalidUrl`；仅在显式开启 `allowLoopbackHttp = true` 且目标为环回地址（`127.0.0.1`、`localhost`、`::1`）时允许测试用明文 `http://`。
- **响应体大小上限**：`AcmeLimits.maxResponseBytes` 默认 `1 MiB`（`1048576` 字节），超限返回 `.LimitExceeded`。
- **重试次数上限**：`AcmeLimits.maxNonceRetries` 默认 `3`，超出 `0..=3` 直接拒收。
- **测试零公网请求**：全部单测与端到端测试均仅连接 `127.0.0.1:0` 环回 mock ACME TLS 1.3 服务，绝不直连 Let's Encrypt 生产环境。

## 模块结构

| 文件 | 职责 |
| --- | --- |
| `src/errors.lin` | `AcmeErrorKind` 与 `AcmeError` 结构化错误类型 |
| `src/types.lin` | `AcmeLimits`、`AcmeDirectory`、`AcmeAccountKey`、`AcmeOrder`、`ChallengeHook` 与客户端配置 |
| `src/jws.lin` | RFC 7638 JWK 指纹、RFC 8555 JWS `jwk`/`kid` 严格切换、`ComputeKeyAuthorization`、`ComputeDns01Txt` |
| `src/protocol.lin` | URL/域名校验，Directory/Order/Authorization/Problem JSON 编解码 |
| `src/cert.lin` | 基于 `asn1` 的 Ed25519 CSR 构建、证书链/SAN 校验与 `NeedsRenewalAt` |
| `src/client.lin` | `HAS_NET` 传输层 `AcmeClient`（基于 `grove.http` `features = ["http"]` `>=0.7.0` 与 `tls >=0.5.0`） |

## 性能基准（Performance Baselines）

以下为 Apple Silicon（`aarch64-macos`、`Lin 0.22.0-rc.1`、`--opt speed`、零 `unsafe`）下执行 `lin bench . --samples 5 --time 200ms` 的前后对比：

| 基准用例 | v0.3.1 基线 | v0.3.2 优化后 | 加速比 | B/op | allocs/op | 说明 |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| `BenchParseCertChain` | 72.7 us | **25.0 us** | **2.91×** | 11.1 KB | 70 | 双证书 PEM 解码 + 严格 DER X.509 v3 与 SAN 校验（`asn1 0.1.5`，`212 -> 70a`） |
| `BenchBuildCsrDer` | 263.8 us | **198.6 us** | **1.33×** | 527 B | 5 | 栈上 44B SPKI + `asn1 0.1.5` CSR + Ed25519 签名（`89 -> 5a`） |
| `BenchBuildAcmeJws` | 233.9 us | **200.1 us** | **1.17×** | 840 B | 4 | 栈上 512B 签名缓冲 + 直接 JWS 组装 + Ed25519 签名（`8 -> 4a`） |
| `BenchComputeDns01Txt` | 326.6 ns | **281.9 ns** | **1.16×** | 48 B | 1 | `std.hash.Sha256` + 无填充 Base64URL |

## 已知限制（Known Limitations）

- `NeedsRenewalAt` 依赖调用方传入的时钟，建议预留本地时钟偏移安全余量（当 `notAfterSec <= notBeforeSec` 时直接返回 `true`）。
- 仅支持 `HTTP-01` 与 `DNS-01` 钩子，暂不包含 `TLS-ALPN-01`。
- 未内置云厂商私有 DNS SDK，需通过 `ChallengeHook` 自行注入。
- `src/client.lin` 使用 `import grove.http as gh` 别名避免与 `tls` 传递依赖 `std.http` 的模块名冲突。
- `0.3.0` 已将 `EdDSA` 签名从外部 `crypto` 包迁移至标准库 `std.crypto`（`Ed25519KeyPair`），完成 DNS-01/JWK/JWS 零拷贝组装、RFC 8410 Ed25519 SPKI 前缀与直接 JSON 载荷构建，并对齐 `tls >=0.5.0` 与 `grove >=0.7.0`（`features = ["http"]`）。

## 开源协议

Apache-2.0 — 详见 [LICENSE](LICENSE)。
