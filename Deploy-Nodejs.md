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

You can terminate TLS inside FlexVault or at a reverse proxy.

**Native TLS (no proxy):**

```ini
TLS_CERT_PATH=/etc/flexvault/fullchain.pem
TLS_KEY_PATH=/etc/flexvault/privkey.pem
```

Start the server and open `https://your-domain:3000`. The certificate file must contain the full chain, and the private key must be readable by the service user. Certificates are loaded at startup; renew and restart to apply them. See [Configuration](Configuration).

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

可以在 FlexVault 内部终止 TLS，也可以交给反向代理。

**原生 TLS（无需代理）：**

```ini
TLS_CERT_PATH=/etc/flexvault/fullchain.pem
TLS_KEY_PATH=/etc/flexvault/privkey.pem
```

启动后访问 `https://你的域名:3000`。证书文件必须包含完整证书链，私钥需对服务用户可读。证书在启动时加载，续期后重启生效。参见[配置](Configuration)。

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
- Web Vault 空白或注册失败：请通过 HTTPS 或 `localhost` 访问，不要用局域网 IP 走普通 HTTP。
- 更多问题见[常见问题](FAQ)。
