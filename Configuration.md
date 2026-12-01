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

Native TLS is **disabled by default**. FlexVault serves HTTPS directly only when **both** `TLS_CERT_PATH` and `TLS_KEY_PATH` are set and non-empty. Leave both empty when you use plain HTTP (for example `localhost`) or terminate TLS at a reverse proxy.

**1. Prepare the files.** Use a PEM certificate that contains the full chain (server certificate first, then intermediate certificates) and the matching private key. With Let's Encrypt, `fullchain.pem` and `privkey.pem` are exactly what you need. DER, PFX/P12, and password-protected archives must be converted to PEM first.

**2. Set permissions.** Both files must be readable by the user that runs FlexVault. On Linux/macOS, restrict the private key with `chmod 600` (or `640` when a dedicated group needs access) and never use `777`. The Docker image runs as UID/GID 1000.

**3. Set both variables.** In `.env` or in the container environment:

```ini
TLS_CERT_PATH=/etc/flexvault/fullchain.pem
TLS_KEY_PATH=/etc/flexvault/privkey.pem
# Only for an encrypted private key:
# TLS_KEY_PASSPHRASE=your-passphrase
```

**4. Start and verify.** A successful start prints:

```text
[self-hosted] Native TLS enabled. Renew certificates and restart the process to apply them.
NodeWarden self-hosted server running at https://0.0.0.0:3000
```

Open `https://your-domain:3000`. The minimum protocol is TLS 1.2, HTTPS responses carry HSTS, and WebSocket notifications automatically use `wss`.

Keep `TRUST_PROXY=0` for direct connections. For passkeys, set `WEBAUTHN_RP_ID=abc.com` and `WEBAUTHN_ALLOWED_ORIGINS=https://abc.com:3000`; the relying party ID never includes a port.

Certificates are read once at startup. After renewing, restart the process or container; there is no hot reload. Native TLS never falls back to HTTP: any setup problem stops startup.

#### Native HTTPS startup errors

TLS problems are **fail closed**. The process prints a bilingual explanation and exits with code 1; it never continues as plaintext HTTP. The message names the variable, the path, the likely cause and the fix, and keeps the raw OpenSSL error at the end:

| Message | Cause | Fix |
|---|---|---|
| `TLS_CERT_PATH and TLS_KEY_PATH must be set together` | Only one of the two paths is set | Set both, or clear both to use HTTP |
| `找不到证书文件` / `找不到私钥文件` (`file not found`) | The path does not exist in the runtime environment | Correct the path; in Docker it must be the container path and the directory must be mounted |
| `没有权限读取` (`permission denied`) | The service user cannot read the file | Fix ownership and use `chmod 600` or `640`; Docker runs as UID/GID 1000 |
| `指向的是目录` (`path is a directory`) | The variable points at a folder | Point it at `fullchain.pem` or `privkey.pem` |
| `不是有效的 PEM 文件` (`invalid PEM data`) | The file is not PEM, is truncated, or is DER/PFX | Re-export as a PEM full chain |
| `证书与私钥不匹配` (`key values mismatch`) | Certificate and key come from different pairs, or the first certificate does not match the key | Use the `fullchain.pem` and `privkey.pem` created together |
| `私钥口令不正确或缺失` (`bad decrypt`) | The key is encrypted and `TLS_KEY_PASSPHRASE` is missing or wrong | Set the correct passphrase, or remove it for an unencrypted key |
| `无法加载证书或私钥` with another OpenSSL error | Unusual key algorithm or a corrupted file | Read the original error and re-export with a supported RSA/ECDSA PEM key |

For log locations (terminal, `journalctl`, `pm2 logs`, `docker logs`) see [FAQ](FAQ#native-https-fails-to-start).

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

原生 TLS **默认关闭**。只有 **同时** 设置且非空 `TLS_CERT_PATH` 与 `TLS_KEY_PATH` 时，FlexVault 才直接提供 HTTPS。使用普通 HTTP（例如 `localhost`）或由反向代理终止 TLS 时，请将两个变量都留空。

**1. 准备文件。** 使用包含完整证书链的 PEM 证书（第一张为服务器证书，其后为中间证书）和匹配的私钥。Let's Encrypt 的 `fullchain.pem` 和 `privkey.pem` 可直接使用；DER、PFX/P12 或带密码的压缩包需要先转换为 PEM。

**2. 设置权限。** 两个文件必须对运行 FlexVault 的用户可读。Linux/macOS 上私钥建议 `chmod 600`（需要同组读取时用 `640`），不要使用 `777`。Docker 镜像以 UID/GID 1000 运行。

**3. 同时设置两个变量。** 写入 `.env` 或容器环境：

```ini
TLS_CERT_PATH=/etc/flexvault/fullchain.pem
TLS_KEY_PATH=/etc/flexvault/privkey.pem
# 仅加密私钥需要：
# TLS_KEY_PASSPHRASE=你的口令
```

**4. 启动并确认。** 成功启动会输出：

```text
[self-hosted] Native TLS enabled. Renew certificates and restart the process to apply them.
NodeWarden self-hosted server running at https://0.0.0.0:3000
```

打开 `https://你的域名:3000`。最低协议为 TLS 1.2，HTTPS 响应带 HSTS，WebSocket 通知自动使用 `wss`。

直接连接时保持 `TRUST_PROXY=0`。使用通行密钥时设置 `WEBAUTHN_RP_ID=abc.com` 和 `WEBAUTHN_ALLOWED_ORIGINS=https://abc.com:3000`；RP ID 不包含端口。

证书只在启动时读取一次。续期后需要重启进程或容器，不支持热加载。原生 TLS 不会回退到 HTTP：任何配置问题都会阻止启动。

#### 原生 HTTPS 启动错误

TLS 配置错误采用**失败关闭**策略：进程打印中英双语说明并以退出码 1 结束，不会继续以明文 HTTP 运行。提示会包含变量名、文件路径、可能原因和处理方式，末尾保留 OpenSSL 原始错误：

| 提示 | 原因 | 处理 |
|---|---|---|
| `TLS_CERT_PATH and TLS_KEY_PATH must be set together` | 只设置了两个路径中的一个 | 同时设置两个变量，或都留空使用 HTTP |
| `找不到证书文件` / `找不到私钥文件`（`file not found`） | 路径在运行环境中不存在 | 修正路径；Docker 中必须是容器内路径且目录已挂载 |
| `没有权限读取`（`permission denied`） | 运行服务的用户无法读取文件 | 修正属主并使用 `chmod 600` 或 `640`；Docker 以 UID/GID 1000 运行 |
| `指向的是目录`（`path is a directory`） | 变量指向了文件夹 | 改为指向 `fullchain.pem` 或 `privkey.pem` |
| `不是有效的 PEM 文件`（`invalid PEM data`） | 文件不是 PEM、内容被截断，或为 DER/PFX | 重新导出 PEM 完整证书链 |
| `证书与私钥不匹配`（`key values mismatch`） | 证书与私钥来自不同密钥对，或第一张证书与私钥不对应 | 使用同一套生成的 `fullchain.pem` 与 `privkey.pem` |
| `私钥口令不正确或缺失`（`bad decrypt`） | 私钥已加密，`TLS_KEY_PASSPHRASE` 缺失或错误 | 设置正确口令；未加密私钥请删除该变量 |
| `无法加载证书或私钥` 并附带其他 OpenSSL 错误 | 密钥算法特殊或文件损坏 | 查看原始错误，改用受支持的 RSA/ECDSA PEM 密钥重新导出 |

日志位置（终端、`journalctl`、`pm2 logs`、`docker logs`）见[常见问题](FAQ#native-https-fails-to-start)。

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
