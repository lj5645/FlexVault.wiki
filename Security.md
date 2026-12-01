[English](#english) | [中文](#中文)

## English

This page describes FlexVault's security model, the protections built into the server, and the steps required to run a deployment safely.

### Security model

- Vault data is encrypted and decrypted in the client. The server stores ciphertext, wrapped keys, and metadata needed for synchronization.
- The master password never leaves the client in plaintext. Authentication uses derived password verifiers.
- The server is still security-critical: it holds the database, signing keys, sessions, and administrative endpoints. A compromised server can serve malicious code or lose availability, even though it cannot read vault contents directly.

### Hardening checklist

1. **Use a unique `JWT_SECRET`.** Generate it with `openssl rand -hex 32`. The server rejects the documented placeholder values and secrets shorter than 32 characters.
2. **Serve HTTPS only.** Use native TLS (`TLS_CERT_PATH`/`TLS_KEY_PATH`) or a reverse proxy, and never expose the Node.js HTTP port directly to the internet.
3. **Configure `TRUST_PROXY` correctly.** Enable it only behind a proxy that overwrites `X-Forwarded-*` and `X-Real-IP`.
4. **Keep legacy WebSocket tokens disabled.** Leave `ALLOW_LEGACY_WS_QUERY_TOKEN=0`; tokens in URLs can end up in logs.
5. **Set a strong admin password and enable two-step login** with TOTP or a passkey.
6. **Keep the image updated.** Pull new releases and read [Update History](Update-History) for security fixes.
7. **Back up `data/` and `.env`** to a separate, access-controlled location, and test restores.
8. **Restrict network access.** The API only needs to be reachable through the reverse proxy; the SQLite file and attachments do not need to be exposed.
9. **Run the container with reduced privileges.** The bundled Compose file sets `no-new-privileges` and drops all capabilities; keep those flags if you write your own Compose file.
10. **Watch the logs after changes.** Startup warnings (for example, the `TRUST_PROXY` warning) indicate risky configuration.

### Built-in protections

| Area | Behavior |
|---|---|
| Authentication | JWT HS256; per-request `sstamp`/`dstamp` checks revoke sessions after sign-out or password change |
| Login rate limiting | Failed attempts are counted per account/IP; after 10 failures the account is locked for 2 minutes (`429`) |
| Registration | Write requests require a same-origin `Origin`/`Referer`; missing or cross-origin values return `403` |
| CORS | Only same-origin requests receive credentialed CORS headers |
| Transport | `Strict-Transport-Security` on HTTPS responses |
| Native TLS | TLS 1.2+ with a configured certificate/key; private key permissions are checked at startup |
| Response headers | CSP, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, and `X-Robots-Tag` on HTML |
| Static files | Path traversal and sibling-prefix escapes are rejected with `403` |
| Uploads | `MAX_UPLOAD_BYTES` cap applies to fixed-length and chunked bodies |
| Remote backups | Admin-only; loopback/private destinations are blocked by default. `BACKUP_ALLOW_PRIVATE_HOSTS=1` opts in for LAN targets; use `NODE_EXTRA_CA_CERTS` for self-signed TLS |
| WebSocket | One-time connection tickets; the hub accepts no messages before authentication; unauthenticated upgrades are closed |
| Proxy headers | Untrusted `X-Forwarded-*`, `X-Real-IP`, and `cf-connecting-ip` are stripped when `TRUST_PROXY=0` |
| Containers | Documented Compose file disables privilege escalation and drops capabilities |

### Operational caveats

- **Single replica only.** The notification hub stores WebSocket state in memory. Multiple replicas require sticky sessions and an external pub/sub adapter.
- **Reverse proxy trust.** Forwarding client-supplied forwarding headers defeats the rate-limit and origin checks. Configure the proxy to overwrite them.
- **Logs.** Reverse proxies and the server may log request URLs. Do not enable `ALLOW_LEGACY_WS_QUERY_TOKEN`, and avoid putting credentials in URLs.
- **Attachments and backups** contain encrypted data and metadata. Protect the storage directory like the database itself.
- **Browser secure context.** Without HTTPS, client-side cryptography is unavailable; the vault cannot work correctly.

### Reporting a vulnerability

Please report security issues privately through GitHub's security advisory feature on the repository rather than opening a public issue. Include reproduction steps and the affected version.

---

## 中文

本页说明 FlexVault 的安全模型、服务端内置防护，以及安全运行部署所需的步骤。

### 安全模型

- 密码库数据在客户端加密和解密，服务端只保存密文、包装后的密钥和同步所需的元数据。
- 主密码不会以明文离开客户端，认证使用派生出的密码校验数据。
- 服务端仍然是安全关键组件：它持有数据库、签名密钥、会话和管理端点。即使服务端无法直接读取密码库内容，被入侵后仍可能下发恶意代码或造成服务不可用。

### 加固清单

1. **使用唯一的 `JWT_SECRET`。** 用 `openssl rand -hex 32` 生成。服务端会拒绝文档中的占位值和短于 32 个字符的密钥。
2. **只提供 HTTPS。** 使用原生 TLS（`TLS_CERT_PATH`/`TLS_KEY_PATH`）或反向代理，不要把 Node.js 的 HTTP 端口直接暴露到公网。
3. **正确配置 `TRUST_PROXY`。** 仅在代理解覆盖 `X-Forwarded-*` 和 `X-Real-IP` 时才启用。
4. **保持旧版 WebSocket 令牌关闭。** 维持 `ALLOW_LEGACY_WS_QUERY_TOKEN=0`；URL 中的令牌可能进入日志。
5. **设置强管理员密码并启用两步登录**，使用 TOTP 或通行密钥。
6. **及时更新镜像。** 拉取新版本，并阅读[更新记录](Update-History)中的安全修复。
7. **备份 `data/` 和 `.env`** 到独立的受控位置，并验证恢复流程。
8. **限制网络访问。** API 只需通过反向代理可达；SQLite 文件和附件目录不需要对外暴露。
9. **以最小权限运行容器。** 仓库自带的 Compose 文件已设置 `no-new-privileges` 并丢弃全部 capabilities；自定义 Compose 时请保留这些选项。
10. **变更后检查日志。** 启动警告（例如 `TRUST_PROXY` 警告）通常意味着配置存在风险。

### 内置防护

| 方面 | 行为 |
|---|---|
| 认证 | JWT HS256；每个请求校验 `sstamp`/`dstamp`，登出或改密后立即吊销会话 |
| 登录限流 | 按账户/IP 统计失败次数；连续 10 次失败后锁定 2 分钟（`429`） |
| 注册 | 写请求要求同源 `Origin`/`Referer`；缺失或跨源返回 `403` |
| CORS | 只有同源请求会获得带凭证的 CORS 头 |
| 传输 | HTTPS 响应下发 `Strict-Transport-Security` |
| 原生 TLS | 配置证书/私钥后使用 TLS 1.2+；启动时检查私钥权限 |
| 响应头 | CSP、`X-Frame-Options: DENY`、`X-Content-Type-Options: nosniff`、`Referrer-Policy`，HTML 响应带 `X-Robots-Tag` |
| 静态文件 | 路径穿越和同前缀兄弟目录逃逸返回 `403` |
| 上传 | `MAX_UPLOAD_BYTES` 同时限制定长和分块请求体 |
| 远程备份 | 仅管理员可用；默认阻止回环/私有地址。`BACKUP_ALLOW_PRIVATE_HOSTS=1` 才允许局域网目标；自签证书请用 `NODE_EXTRA_CA_CERTS` |
| WebSocket | 一次性连接票据；认证前 hub 不接受任何消息；未认证升级会被关闭 |
| 代理头 | `TRUST_PROXY=0` 时剥离不可信的 `X-Forwarded-*`、`X-Real-IP` 和 `cf-connecting-ip` |
| 容器 | 文档中的 Compose 配置禁止提权并丢弃 capabilities |

### 运维注意事项

- **仅支持单副本。** 通知中心把 WebSocket 状态保存在内存中。多副本需要会话粘滞和外部 pub/sub 适配器。
- **反向代理信任。** 透传客户端提供的转发头会破坏限流和来源校验。请让代理覆盖这些头。
- **日志。** 反向代理和服务端可能记录请求 URL。不要启用 `ALLOW_LEGACY_WS_QUERY_TOKEN`，也不要将凭据放入 URL。
- **附件和备份**包含加密数据和元数据，请像保护数据库一样保护存储目录。
- **浏览器安全上下文。** 没有 HTTPS 时客户端加密不可用，密码库无法正常工作。

### 报告安全问题

请通过仓库的 GitHub Security Advisory 私下报告安全问题，不要创建公开 Issue。请附上复现步骤和受影响的版本。
