[English](#english) | [中文](#中文)

## English

The variables below apply to the Node.js and Docker self-hosted modes. Cloudflare Workers uses bindings and `wrangler.toml` instead.

| Variable | Required | Default | Description |
|---|---|---|---|
| `JWT_SECRET` | Yes | — | JWT signing secret, at least 32 characters. Must not be a documented placeholder; the server refuses to start otherwise. |
| `DATABASE_PATH` | No | `./data/nodewarden.db` | SQLite database file path |
| `STORAGE_PATH` | No | `./data/attachments` | Attachment storage directory |
| `PORT` | No | `3000` | HTTP listen port |
| `HOST` | No | `0.0.0.0` | HTTP listen host |
| `FRONTEND_PATH` | No | `./dist` locally, `/app/dist` in Docker | Web Vault static files |
| `TLS_CERT_PATH` | No | — | PEM certificate (full chain) for native HTTPS; set together with `TLS_KEY_PATH` |
| `TLS_KEY_PATH` | No | — | PEM private key for native HTTPS |
| `TLS_KEY_PASSPHRASE` | No | — | Passphrase for an encrypted TLS private key |
| `HIDE_WEB_VAULT` | No | — | `1` hides the Web Vault and returns 404 for its pages; the API keeps working |
| `TRUST_PROXY` | No | `0` | `1` trusts `X-Forwarded-Proto`, `X-Forwarded-Host`, and `X-Real-IP`. Only enable behind a proxy you control |
| `ALLOW_LEGACY_WS_QUERY_TOKEN` | No | `0` | Deprecated: accept access JWTs in the WebSocket query string |
| `MAX_UPLOAD_BYTES` | No | `104857600` (100 MB) | Hard cap for one request body or attachment upload |
| `BACKUP_ALLOW_PRIVATE_HOSTS` | No | `0` | `1` allows WebDAV/S3 backup destinations on private/LAN hosts; backup routes are admin-only |
| `WEBAUTHN_RP_ID` | No | — | WebAuthn relying party ID (public hostname) |
| `WEBAUTHN_RP_NAME` | No | `NodeWarden` | WebAuthn relying party display name |
| `WEBAUTHN_ALLOWED_ORIGINS` | No | — | Comma-separated origins allowed for official-client WebAuthn |
| `YUBICO_VALIDATION_URLS` | No | — | Override Yubico OTP validation endpoints (comma-separated) |

### `JWT_SECRET`

Signs access tokens and WebSocket connection tickets. Requirements:

- At least 32 characters.
- Unique per deployment; never reuse the value from `.env.selfhosted.example` or this wiki.
- Generate with `openssl rand -hex 32` (or another cryptographically secure source).
- Changing it invalidates all existing sessions.

### `TRUST_PROXY`

When `TRUST_PROXY=0` (default), FlexVault discards client-supplied `X-Forwarded-*`, `X-Real-IP`, and `cf-connecting-ip` headers and uses the socket address. This prevents clients from spoofing their IP to bypass per-IP rate limits.

When `TRUST_PROXY=1`, those headers are trusted. Your reverse proxy **must overwrite** them on every request; forwarding client-supplied values reintroduces the spoofing risk. The server prints a startup warning when this mode is enabled.

### `ALLOW_LEGACY_WS_QUERY_TOKEN`

Older clients passed the access JWT as `?access_token=` on the notifications WebSocket. With the default `0`, only the one-time `?id=` ticket or an `Authorization: Bearer` header is accepted. Enable it only if an old client cannot be upgraded, and remember that URLs may be written to proxy and server logs.

### `MAX_UPLOAD_BYTES`

Applies to request bodies and attachment uploads, including chunked uploads. Reverse proxies need a matching limit (for example nginx `client_max_body_size`). Raising it increases memory and disk pressure per request.

### Remote backups

The backup center uploads full-instance backups to WebDAV or S3-compatible storage, manually or on a schedule. By default, destinations cannot point at loopback or private addresses (SSRF protection). Set `BACKUP_ALLOW_PRIVATE_HOSTS=1` to back up to a LAN NAS; backup routes are administrator-only. For self-signed TLS on the backup server, use `NODE_EXTRA_CA_CERTS` instead of disabling certificate verification.

### Native HTTPS

Set both `TLS_CERT_PATH` and `TLS_KEY_PATH` to run FlexVault itself over HTTPS, without a reverse proxy:

```ini
TLS_CERT_PATH=/etc/flexvault/fullchain.pem
TLS_KEY_PATH=/etc/flexvault/privkey.pem
```

The server then listens with TLS 1.2 or newer on `PORT`; for example, `https://abc.com:3000`. The certificate file must contain the full chain. Certificates are loaded at startup, so renew and restart the process to apply a new certificate.

Keep `TRUST_PROXY=0` for direct connections. For passkeys, set `WEBAUTHN_RP_ID=abc.com` and `WEBAUTHN_ALLOWED_ORIGINS=https://abc.com:3000`; the relying party ID never includes a port.

### WebAuthn

Set these when the vault is published under a domain name:

```ini
WEBAUTHN_RP_ID=vault.example.com
WEBAUTHN_RP_NAME=FlexVault
WEBAUTHN_ALLOWED_ORIGINS=https://vault.example.com
```

`WEBAUTHN_RP_ID` must be the effective domain (no scheme or port). `WEBAUTHN_ALLOWED_ORIGINS` lists full origins separated by commas; it is used for official clients that complete WebAuthn through a connector page.

### Example `.env`

```ini
JWT_SECRET=<output of openssl rand -hex 32>
DATABASE_PATH=./data/nodewarden.db
STORAGE_PATH=./data/attachments
PORT=3000
HOST=0.0.0.0
TRUST_PROXY=1
ALLOW_LEGACY_WS_QUERY_TOKEN=0
MAX_UPLOAD_BYTES=104857600
# BACKUP_ALLOW_PRIVATE_HOSTS=0
WEBAUTHN_RP_ID=vault.example.com
WEBAUTHN_RP_NAME=FlexVault
WEBAUTHN_ALLOWED_ORIGINS=https://vault.example.com
```

---

## 中文

以下变量适用于 Node.js 和 Docker 自托管模式。Cloudflare Workers 使用绑定和 `wrangler.toml`，不读取这些变量。

| 变量 | 必填 | 默认值 | 说明 |
|---|---|---|---|
| `JWT_SECRET` | 是 | — | JWT 签名密钥，至少 32 个字符；不能使用文档占位值，否则服务拒绝启动 |
| `DATABASE_PATH` | 否 | `./data/nodewarden.db` | SQLite 数据库文件路径 |
| `STORAGE_PATH` | 否 | `./data/attachments` | 附件存储目录 |
| `PORT` | 否 | `3000` | HTTP 监听端口 |
| `HOST` | 否 | `0.0.0.0` | HTTP 监听地址 |
| `FRONTEND_PATH` | 否 | 本地 `./dist`，Docker 内 `/app/dist` | Web Vault 静态文件目录 |
| `TLS_CERT_PATH` | 否 | — | 原生 HTTPS 的 PEM 证书（完整链）；需与 `TLS_KEY_PATH` 同时设置 |
| `TLS_KEY_PATH` | 否 | — | 原生 HTTPS 的 PEM 私钥 |
| `TLS_KEY_PASSPHRASE` | 否 | — | 加密私钥的口令 |
| `HIDE_WEB_VAULT` | 否 | — | 设为 `1` 隐藏 Web Vault，页面返回 404，API 仍可用 |
| `TRUST_PROXY` | 否 | `0` | 设为 `1` 时信任 `X-Forwarded-Proto`、`X-Forwarded-Host` 和 `X-Real-IP`，仅限受控反向代理之后 |
| `ALLOW_LEGACY_WS_QUERY_TOKEN` | 否 | `0` | 已弃用：允许 WebSocket 查询串携带 access JWT |
| `MAX_UPLOAD_BYTES` | 否 | `104857600`（100 MB） | 单次请求体或附件上传硬上限 |
| `BACKUP_ALLOW_PRIVATE_HOSTS` | 否 | `0` | 设为 `1` 允许备份到私有/局域网 WebDAV/S3 地址；备份接口仅管理员可用 |
| `WEBAUTHN_RP_ID` | 否 | — | WebAuthn 依赖方 ID（公网域名） |
| `WEBAUTHN_RP_NAME` | 否 | `NodeWarden` | WebAuthn 依赖方显示名称 |
| `WEBAUTHN_ALLOWED_ORIGINS` | 否 | — | 允许官方客户端使用 WebAuthn 的来源，逗号分隔 |
| `YUBICO_VALIDATION_URLS` | 否 | — | 覆盖 Yubico OTP 校验端点（逗号分隔） |

### `JWT_SECRET`

用于签名访问令牌和 WebSocket 连接票据。要求：

- 至少 32 个字符。
- 每个部署唯一；不要复用 `.env.selfhosted.example` 或本 Wiki 中的值。
- 使用 `openssl rand -hex 32`（或其他安全随机源）生成。
- 修改后所有现有会话都会失效。

### `TRUST_PROXY`

`TRUST_PROXY=0`（默认）时，FlexVault 会丢弃客户端提供的 `X-Forwarded-*`、`X-Real-IP` 和 `cf-connecting-ip` 头，改用 socket 地址。这样可以防止客户端伪造 IP 绕过按 IP 的限流。

`TRUST_PROXY=1` 时会信任这些头。反向代理**必须在每个请求上覆盖**它们；如果透传客户端提供的值，就会重新引入伪造风险。启用该模式时服务会打印启动警告。

### `ALLOW_LEGACY_WS_QUERY_TOKEN`

旧客户端会把 access JWT 放在通知 WebSocket 的 `?access_token=` 中。默认值 `0` 只接受一次性 `?id=` 票据或 `Authorization: Bearer` 头。只有在旧客户端无法升级时才启用；同时要意识到 URL 可能被写入反向代理和服务端日志。

### `MAX_UPLOAD_BYTES`

作用于请求体和附件上传，包括分块上传。反向代理需要配置匹配的上限（例如 nginx 的 `client_max_body_size`）。调高上限会增加单次请求的内存和磁盘压力。

### 远程备份

备份中心会把完整实例备份上传到 WebDAV 或 S3 兼容存储，支持手动和定时执行。默认情况下，备份目标不能指向回环或私有地址（SSRF 防护）。需要备份到局域网 NAS 时设置 `BACKUP_ALLOW_PRIVATE_HOSTS=1`；备份接口仅管理员可用。备份服务器使用自签证书时，请通过 `NODE_EXTRA_CA_CERTS` 信任证书，不要关闭校验。

### 原生 HTTPS

同时设置 `TLS_CERT_PATH` 和 `TLS_KEY_PATH`，即可让 FlexVault 自己提供 HTTPS，无需反向代理：

```ini
TLS_CERT_PATH=/etc/flexvault/fullchain.pem
TLS_KEY_PATH=/etc/flexvault/privkey.pem
```

服务端会在 `PORT` 上以 TLS 1.2 或更高版本监听，例如 `https://abc.com:3000`。证书文件必须包含完整证书链。证书在启动时加载，续期后需要重启进程生效。

直接连接时保持 `TRUST_PROXY=0`。使用通行密钥时设置 `WEBAUTHN_RP_ID=abc.com` 和 `WEBAUTHN_ALLOWED_ORIGINS=https://abc.com:3000`；RP ID 不包含端口。

### WebAuthn

通过域名访问密码库时设置：

```ini
WEBAUTHN_RP_ID=vault.example.com
WEBAUTHN_RP_NAME=FlexVault
WEBAUTHN_ALLOWED_ORIGINS=https://vault.example.com
```

`WEBAUTHN_RP_ID` 必须是有效域名（不含协议和端口）。`WEBAUTHN_ALLOWED_ORIGINS` 用逗号分隔完整来源，供通过连接页完成 WebAuthn 的官方客户端使用。

### `.env` 示例

```ini
JWT_SECRET=<openssl rand -hex 32 的输出>
DATABASE_PATH=./data/nodewarden.db
STORAGE_PATH=./data/attachments
PORT=3000
HOST=0.0.0.0
TRUST_PROXY=1
ALLOW_LEGACY_WS_QUERY_TOKEN=0
MAX_UPLOAD_BYTES=104857600
# BACKUP_ALLOW_PRIVATE_HOSTS=0
WEBAUTHN_RP_ID=vault.example.com
WEBAUTHN_RP_NAME=FlexVault
WEBAUTHN_ALLOWED_ORIGINS=https://vault.example.com
```
