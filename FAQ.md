[English](#english) | [中文](#中文)

## English

### The server exits immediately

**`JWT_SECRET environment variable must be at least 32 characters`**

Set a longer secret. Generate one with `openssl rand -hex 32`.

**`JWT_SECRET is still set to the documented placeholder`**

You copied `.env.selfhosted.example` without editing it. Replace the placeholder with a unique value and restart.

### Native HTTPS fails to start

Native TLS is opt-in: it starts only when both `TLS_CERT_PATH` and `TLS_KEY_PATH` are set. Any setup problem stops the process with exit code 1; there is no fallback to HTTP.

| Message contains | Meaning | Fix |
|---|---|---|
| `must be set together` | Only one of the two paths is set | Set both, or clear both to keep HTTP |
| `file not found` / `找不到` | The path is missing in the runtime environment | Fix the path; in Docker use the container path and mount the directory |
| `permission denied` / `没有权限` | The service user cannot read the file | `chmod 600` or `640`, correct owner; Docker runs as UID/GID 1000 |
| `invalid PEM` / `不是有效的 PEM` | Not PEM, truncated, or DER/PFX | Export a PEM full chain |
| `key values mismatch` / `证书与私钥不匹配` | The files come from different pairs | Use the matching `fullchain.pem` and `privkey.pem` |
| `bad decrypt` / `私钥口令` | Encrypted key with a missing or wrong `TLS_KEY_PASSPHRASE` | Set the correct passphrase, or remove it for an unencrypted key |

Where to read the message: the terminal, `journalctl -u <service> -e`, `pm2 logs`, or `docker logs flexvault`. The full reference with causes and fixes is in [Configuration](Configuration#native-https-startup-errors).

### The Web Vault is blank or registration fails with a cryptography error

Browsers only expose `crypto.subtle` in a secure context. Use `https://` or `http://localhost`. Accessing the server by LAN IP over plain HTTP will not work.

### Registration returns 403

Write requests require a same-origin `Origin` or `Referer` header. This usually means the public URL used by the browser differs from the URL the server sees. Check the reverse proxy's `Host` and `X-Forwarded-Host` settings, and make sure you are not mixing `http` and `https` origins.

### Login returns 429

After 10 failed attempts the account is locked for 2 minutes. Wait and retry, or restart the server to clear the in-memory counter. If clients share an IP through a proxy, verify that `TRUST_PROXY` is configured correctly; otherwise all users may share one rate-limit bucket.

### WebSocket notifications do not connect

- Confirm the proxy forwards `Upgrade` and `Connection: upgrade` and has a long read timeout.
- Keep `ALLOW_LEGACY_WS_QUERY_TOKEN=0` and use current clients.
- Run a single replica; the hub stores connections in process memory.
- A failed upgrade is closed after the handshake and does not expose vault data.

### Uploads fail with 413

`MAX_UPLOAD_BYTES` and the proxy body limit must both allow the file. Raise `MAX_UPLOAD_BYTES` and nginx `client_max_body_size` together.

### Attachments cannot be written in Docker

With a bind mount, the host directory must be writable by UID/GID 1000:

```bash
chown -R 1000:1000 ./data
```

Named volumes handle ownership automatically.

### `SQLITE_BUSY` errors

The SQLite adapter waits up to 5 seconds for locks, but only one FlexVault process should use a database file. Do not point multiple containers or a backup script at the same live database; copy or snapshot the volume instead.

### Everyone is logged out after a restart

`JWT_SECRET` changed. Keep `.env` stable across restarts. Rotating the secret intentionally invalidates all sessions.

### Client IPs are wrong or rate limits affect everyone

Set `TRUST_PROXY=1` only if a proxy is in front, and configure the proxy to overwrite `X-Forwarded-For`, `X-Real-IP`, `X-Forwarded-Proto`, and `X-Forwarded-Host`. See [Reverse Proxy and HTTPS](Reverse-Proxy-and-HTTPS).

### The PWA still shows an old version

The Web Vault registers a service worker. Close all tabs, clear the site's cache or use a hard reload, then reopen. `index.html`, `sw.js`, and the manifest are served with `no-cache`; hashed assets are immutable.

### `npm run test:folder-tree` fails

Upstream added the script without the test file. This is a known upstream issue and does not affect builds or CI.

### Where is my data?

- Database: `DATABASE_PATH` (default `./data/nodewarden.db`)
- Attachments: `STORAGE_PATH` (default `./data/attachments`)

Back up the entire `data` directory and your `.env`.

### Can I run multiple replicas?

Not out of the box. SQLite, local attachments, and in-memory WebSocket state assume one process. Sticky sessions can keep WebSocket clients together, but shared storage and pub/sub are not implemented.

### Upgrading

Stop the service, back up `data/`, pull the new image or rebuild, start it again. Schema migrations run automatically at startup.

---

## 中文

### 服务启动后立即退出

**`JWT_SECRET environment variable must be at least 32 characters`**

密钥长度不足。请用 `openssl rand -hex 32` 生成更长的值。

**`JWT_SECRET is still set to the documented placeholder`**

复制 `.env.selfhosted.example` 后没有修改占位值。请替换为唯一密钥并重启。

### 原生 HTTPS 无法启动

原生 TLS 是手动开启的功能：只有同时设置 `TLS_CERT_PATH` 与 `TLS_KEY_PATH` 才启用。任何配置问题都会让进程以退出码 1 结束，不会回退到 HTTP。

| 提示包含 | 含义 | 处理 |
|---|---|---|
| `must be set together` | 只设置了两个路径中的一个 | 同时设置两个变量，或都留空使用 HTTP |
| `file not found` / `找不到` | 运行环境中不存在该路径 | 修正路径；Docker 中使用容器内路径并挂载目录 |
| `permission denied` / `没有权限` | 运行服务的用户无法读取文件 | `chmod 600` 或 `640` 并修正属主；Docker 以 UID/GID 1000 运行 |
| `invalid PEM` / `不是有效的 PEM` | 不是 PEM、内容截断，或为 DER/PFX | 导出 PEM 完整证书链 |
| `key values mismatch` / `证书与私钥不匹配` | 两个文件来自不同密钥对 | 使用配套的 `fullchain.pem` 与 `privkey.pem` |
| `bad decrypt` / `私钥口令` | 私钥已加密，`TLS_KEY_PASSPHRASE` 缺失或错误 | 设置正确口令；未加密私钥请删除该变量 |

查看位置：前台终端、`journalctl -u <服务名> -e`、`pm2 logs`、`docker logs flexvault`。完整的原因与处理对照表见[配置](Configuration#native-https-startup-errors)。

### Web Vault 空白，或注册时报加密相关错误

浏览器只在安全上下文中提供 `crypto.subtle`。请使用 `https://` 或 `http://localhost`。通过局域网 IP 走普通 HTTP 访问不可行。

### 注册返回 403

写请求要求同源的 `Origin` 或 `Referer` 头。这通常意味着浏览器使用的公网 URL 与服务端看到的 URL 不一致。请检查反向代理的 `Host` 和 `X-Forwarded-Host`，并确认没有混用 `http` 与 `https` 来源。

### 登录返回 429

连续 10 次失败后账户会锁定 2 分钟。请等待后重试，或重启服务清空内存计数。如果客户端经代理共享同一 IP，请确认 `TRUST_PROXY` 配置正确，否则所有用户可能共用一个限流计数。

### WebSocket 通知无法连接

- 确认代理转发 `Upgrade` 和 `Connection: upgrade`，并设置较长的读取超时。
- 保持 `ALLOW_LEGACY_WS_QUERY_TOKEN=0`，使用较新的客户端。
- 保持单副本运行；通知中心把连接保存在进程内存中。
- 升级失败会在握手后关闭连接，不会泄露密码库数据。

### 上传返回 413

`MAX_UPLOAD_BYTES` 和代理请求体上限都必须允许该文件。请同时调高 `MAX_UPLOAD_BYTES` 与 nginx 的 `client_max_body_size`。

### Docker 中附件无法写入

使用 bind mount 时，宿主目录必须对 UID/GID 1000 可写：

```bash
chown -R 1000:1000 ./data
```

命名卷会自动处理属主。

### 出现 `SQLITE_BUSY` 错误

SQLite 适配器最多等待 5 秒锁，但同一个数据库文件只应被一个 FlexVault 进程使用。不要让多个容器或备份脚本同时访问运行中的数据库；请复制文件或对卷做快照。

### 重启后所有用户都退出登录

`JWT_SECRET` 发生了变化。请保持 `.env` 在多次重启间稳定。轮换密钥会有意使所有会话失效。

### 客户端 IP 不正确，或限流影响所有用户

仅在服务前有反向代理时才设置 `TRUST_PROXY=1`，并配置代理覆盖 `X-Forwarded-For`、`X-Real-IP`、`X-Forwarded-Proto` 和 `X-Forwarded-Host`。参见[反向代理与 HTTPS](Reverse-Proxy-and-HTTPS)。

### PWA 仍显示旧版本

Web Vault 注册了 Service Worker。请关闭所有标签页、清除站点缓存或强制刷新后重新打开。`index.html`、`sw.js` 和 manifest 使用 `no-cache`，带哈希的资源使用不可变缓存。

### `npm run test:folder-tree` 失败

上游添加了脚本但没有提交测试文件。这是已知上游问题，不影响构建与 CI。

### 数据在哪里？

- 数据库：`DATABASE_PATH`（默认 `./data/nodewarden.db`）
- 附件：`STORAGE_PATH`（默认 `./data/attachments`）

请备份整个 `data` 目录和 `.env`。

### 可以运行多个副本吗？

默认不支持。SQLite、本地附件和内存中的 WebSocket 状态都假设单进程运行。会话粘滞可以让 WebSocket 客户端落在同一副本，但共享存储和 pub/sub 尚未实现。

### 如何升级？

停止服务、备份 `data/`、拉取新镜像或重新构建、再次启动。表结构迁移会在启动时自动执行。
