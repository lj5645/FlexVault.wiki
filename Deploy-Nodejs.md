[English](#english) | [中文](#中文)

## English

Run FlexVault directly on Node.js without Docker. The database and attachments stay in local files.

### Requirements

- Node.js `^22.23.4`, `^24.22.1`, or `^26.12.1` (see `engines` in `package.json`)
- npm 10.x (the project pins `npm@10.9.8`)
- A Linux/macOS host or Windows machine

### Install and start

```bash
git clone https://github.com/lj5645/FlexVault.git
cd FlexVault

npm ci
npm run build                  # builds the Web Vault into ./dist

cp .env.selfhosted.example .env
# Edit .env and set JWT_SECRET. Generate one with: openssl rand -hex 32

./start-selfhosted.sh          # Linux / macOS
start-selfhosted.bat           # Windows (or double-click the file)
```

Open `https://your-domain` (or `http://localhost:3000`) and create the first account.

The start scripts load `.env` themselves. On the first run, if `.env` does not exist, they copy `.env.selfhosted.example`, print a reminder, and exit; edit the file and run the script again. If `node_modules/.bin/tsx` is missing, run `npm ci` first.

### Manual start

```bash
npx tsx --loader ./src/selfhosted/cloudflare-workers-loader.mjs ./src/selfhosted/index.ts
```

The `--loader` argument is required: it provides the `cloudflare:workers` module that the upstream code imports.

### Default paths

| Data | Default | Variable |
|---|---|---|
| SQLite database | `./data/nodewarden.db` | `DATABASE_PATH` |
| Attachments | `./data/attachments` | `STORAGE_PATH` |
| Web Vault | `./dist` | `FRONTEND_PATH` |

Set the paths to absolute locations if the working directory may change (for example, under systemd).

### Run as a service

Example systemd unit:

```ini
[Unit]
Description=FlexVault
After=network.target

[Service]
Type=simple
User=flexvault
WorkingDirectory=/opt/flexvault
ExecStart=/opt/flexvault/start-selfhosted.sh
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

On Windows, use NSSM or Task Scheduler. `pm2` works on both platforms. Make sure the service user can read `.env` and write the `data/` directory.

### HTTPS

You can terminate TLS inside FlexVault or at a reverse proxy. Native TLS is **off by default**: the server stays on HTTP unless both `TLS_CERT_PATH` and `TLS_KEY_PATH` are set.

**Native TLS (no proxy):**

1. Place `fullchain.pem` and `privkey.pem` in a directory the service user can read, for example `/etc/flexvault/`.
2. Restrict the private key: `chmod 600 /etc/flexvault/privkey.pem` (or `640` with a dedicated group). Never use `777`.
3. Add both paths to `.env` (or the service environment):

```ini
TLS_CERT_PATH=/etc/flexvault/fullchain.pem
TLS_KEY_PATH=/etc/flexvault/privkey.pem
# TLS_KEY_PASSPHRASE=...   # only for an encrypted private key
```

4. Start the server. A successful start prints:

```text
[self-hosted] Native TLS enabled. Renew certificates and restart the process to apply them.
NodeWarden self-hosted server running at https://0.0.0.0:3000
```

5. Open `https://your-domain:3000`. For passkeys set `WEBAUTHN_RP_ID=your-domain` (no scheme or port) and `WEBAUTHN_ALLOWED_ORIGINS=https://your-domain:3000`.

Certificates are loaded at startup; renew and restart to apply them. If a file is missing, unreadable, not PEM, does not match the key, or the passphrase is wrong, the server prints a bilingual explanation and exits with code 1. It never falls back to HTTP. The full message reference is in [Configuration](Configuration#native-https-startup-errors).

**Where to read startup errors:**

- Foreground terminal: printed directly.
- systemd: `journalctl -u flexvault -e` (use your unit name).
- pm2: `pm2 logs flexvault`.
- Windows: run `start-selfhosted.bat` from cmd or PowerShell, or redirect output with `start-selfhosted.bat > startup.log 2>&1`. Double-clicking the file closes the window when the process exits, so the error may disappear.

**Reverse proxy:** put nginx, Caddy, or another TLS-terminating proxy in front and set `TRUST_PROXY=1` only when that proxy overwrites `X-Forwarded-*` and `X-Real-IP`. See [Reverse Proxy and HTTPS](Reverse-Proxy-and-HTTPS).

### Upgrade

1. Stop the service.
2. Back up `.env` and the `data/` directory.
3. `git pull`
4. `npm ci && npm run build`
5. Start the service and sign in to confirm the vault is intact.

Database schema changes run automatically at startup.

### Troubleshooting

- The server exits with a `JWT_SECRET` error: the secret is missing, shorter than 32 characters, or still the documented placeholder.
- The server exits with a TLS error: a TLS path is missing, unreadable, not PEM, does not match the other file, or the passphrase is wrong. See [Configuration](Configuration#native-https-startup-errors).
- The Web Vault is blank or registration fails: access it over HTTPS or `localhost`, not a LAN IP over plain HTTP.
- See [FAQ](FAQ) for more.

---

## 中文

不借助 Docker，直接在 Node.js 上运行 FlexVault。数据库和附件都保存在本地文件。

### 环境要求

- Node.js `^22.23.4`、`^24.22.1` 或 `^26.12.1`（见 `package.json` 的 `engines`）
- npm 10.x（项目固定 `npm@10.9.8`）
- Linux/macOS 主机或 Windows 机器

### 安装与启动

```bash
git clone https://github.com/lj5645/FlexVault.git
cd FlexVault

npm ci
npm run build                  # 构建 Web Vault 到 ./dist

cp .env.selfhosted.example .env
# 编辑 .env 设置 JWT_SECRET，可用 openssl rand -hex 32 生成

./start-selfhosted.sh          # Linux / macOS
start-selfhosted.bat           # Windows（或直接双击）
```

打开 `https://你的域名`（或 `http://localhost:3000`）创建第一个账号。

启动脚本会自动加载 `.env`。首次运行时如果 `.env` 不存在，脚本会复制 `.env.selfhosted.example`、给出提示后退出；编辑好文件再运行一次即可。如果缺少 `node_modules/.bin/tsx`，请先执行 `npm ci`。

### 手动启动

```bash
npx tsx --loader ./src/selfhosted/cloudflare-workers-loader.mjs ./src/selfhosted/index.ts
```

`--loader` 参数必需：它提供上游代码依赖的 `cloudflare:workers` 模块。

### 默认路径

| 数据 | 默认值 | 变量 |
|---|---|---|
| SQLite 数据库 | `./data/nodewarden.db` | `DATABASE_PATH` |
| 附件 | `./data/attachments` | `STORAGE_PATH` |
| Web Vault | `./dist` | `FRONTEND_PATH` |

如果工作目录可能变化（例如由 systemd 启动），建议改成绝对路径。

### 作为服务运行

systemd 示例：

```ini
[Unit]
Description=FlexVault
After=network.target

[Service]
Type=simple
User=flexvault
WorkingDirectory=/opt/flexvault
ExecStart=/opt/flexvault/start-selfhosted.sh
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Windows 可使用 NSSM 或任务计划程序；`pm2` 两个平台都适用。请确保服务用户能读取 `.env` 并写入 `data/` 目录。

### HTTPS

可以在 FlexVault 内部终止 TLS，也可以交给反向代理。原生 TLS **默认关闭**：只有同时设置 `TLS_CERT_PATH` 与 `TLS_KEY_PATH` 时，服务才使用 HTTPS。

**原生 TLS（无需代理）：**

1. 把 `fullchain.pem` 和 `privkey.pem` 放到服务用户可读的目录，例如 `/etc/flexvault/`。
2. 限制私钥权限：`chmod 600 /etc/flexvault/privkey.pem`（需要同组读取时用 `640`），不要使用 `777`。
3. 在 `.env`（或服务环境）中同时设置两个路径：

```ini
TLS_CERT_PATH=/etc/flexvault/fullchain.pem
TLS_KEY_PATH=/etc/flexvault/privkey.pem
# TLS_KEY_PASSPHRASE=...   # 仅加密私钥需要
```

4. 启动服务。成功启动会输出：

```text
[self-hosted] Native TLS enabled. Renew certificates and restart the process to apply them.
NodeWarden self-hosted server running at https://0.0.0.0:3000
```

5. 打开 `https://你的域名:3000`。使用通行密钥时设置 `WEBAUTHN_RP_ID=你的域名`（不含协议和端口）和 `WEBAUTHN_ALLOWED_ORIGINS=https://你的域名:3000`。

证书在启动时加载，续期后重启生效。如果文件不存在、无法读取、不是 PEM、与私钥不匹配，或口令错误，服务会打印中英双语说明并以退出码 1 结束，不会回退到 HTTP。完整错误对照表见[配置](Configuration#native-https-startup-errors)。

**启动错误查看位置：**

- 前台终端：直接输出。
- systemd：`journalctl -u flexvault -e`（替换为你的服务名）。
- pm2：`pm2 logs flexvault`。
- Windows：在 cmd 或 PowerShell 中运行 `start-selfhosted.bat`，或重定向输出：`start-selfhosted.bat > startup.log 2>&1`。直接双击时进程退出后窗口会关闭，报错可能来不及查看。

**反向代理：** 在服务前部署 nginx、Caddy 或其他终止 TLS 的代理，并仅在该代理会覆盖 `X-Forwarded-*` 和 `X-Real-IP` 时设置 `TRUST_PROXY=1`。参见[反向代理与 HTTPS](Reverse-Proxy-and-HTTPS)。

### 升级

1. 停止服务。
2. 备份 `.env` 和 `data/` 目录。
3. `git pull`
4. `npm ci && npm run build`
5. 启动服务并登录确认密码库完整。

数据库结构变更会在启动时自动执行。

### 排查

- 服务因 `JWT_SECRET` 报错退出：密钥缺失、短于 32 个字符，或仍是文档占位值。
- 服务因 TLS 报错退出：TLS 路径缺失、无法读取、不是 PEM、证书与私钥不匹配，或口令错误。参见[配置](Configuration#native-https-startup-errors)。
- Web Vault 空白或注册失败：请通过 HTTPS 或 `localhost` 访问，不要用局域网 IP 走普通 HTTP。
- 更多问题见[常见问题](FAQ)。
