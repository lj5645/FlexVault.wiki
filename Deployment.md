[English](#english) | [中文](#中文)

## English

FlexVault runs on Node.js **22.19+ (22.x)** or **24.11+** with npm. Docker is optional: the container runs the same Node.js process as the local start scripts.

| Mode | Best for | Entry point |
|---|---|---|
| Node.js (no Docker) | Local machines, VMs, systemd/NSSM services | `start-selfhosted.sh` / `start-selfhosted.bat` |
| Docker | Reproducible deployments | `Dockerfile.selfhosted` |
| Cloudflare Workers | Serverless hosting | `wrangler.toml` |

### Node.js (no Docker)

```bash
git clone https://github.com/lj5645/FlexVault.git
cd FlexVault

npm install
npm run build                  # build the Web Vault into ./dist

cp .env.selfhosted.example .env
# Edit .env and set JWT_SECRET to a random string of at least 32 characters.
# Generate one with: openssl rand -hex 32

./start-selfhosted.sh          # Linux / macOS

start-selfhosted.bat           # Windows
```

Open `http://localhost:3000` and create the admin account.

The start scripts load `.env` automatically. On first run, if `.env` is missing, they copy `.env.selfhosted.example`, print a reminder, and exit; edit the file and run the script again.

Manual start:

```bash
npx tsx --loader ./src/selfhosted/cloudflare-workers-loader.mjs ./src/selfhosted/index.ts
```

For long-running deployments use systemd, pm2, or NSSM, and place HTTPS in front. See [Reverse Proxy and HTTPS](Reverse-Proxy-and-HTTPS).

### Docker

```bash
docker run -d \
  --name flexvault \
  -p 3000:3000 \
  -e JWT_SECRET=$(openssl rand -hex 32) \
  -v nodewarden-data:/app/data \
  --restart unless-stopped \
  registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest
```

The image bundles the Web Vault at `/app/dist`, so one container serves both the UI and the API.

> Accessing FlexVault from another machine requires HTTPS: browsers only expose `crypto.subtle` (used for client-side vault encryption) in a secure context.

### Docker Compose

```yaml
services:
  flexvault:
    image: registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest
    container_name: flexvault
    ports:
      - "3000:3000"
    environment:
      JWT_SECRET: "replace-with-openssl-rand-hex-32"
      # Set to 1 only when TLS is terminated by a reverse proxy you control.
      TRUST_PROXY: "1"
      WEBAUTHN_RP_ID: "vault.example.com"
      WEBAUTHN_ALLOWED_ORIGINS: "https://vault.example.com"
    volumes:
      - ./data:/app/data
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
```

The repository's `docker-compose.selfhosted.yml` already includes the same hardening flags.

> With a bind mount (`./data:/app/data`), make the host directory writable by UID/GID 1000 (`chown -R 1000:1000 ./data`). The container runs as the unprivileged `node` user. Named volumes inherit the correct ownership automatically.

### Data paths

| Data | Default path | Environment variable |
|---|---|---|
| SQLite database | `./data/nodewarden.db` | `DATABASE_PATH` |
| Attachments | `./data/attachments` | `STORAGE_PATH` |
| Web Vault assets | `./dist` locally, `/app/dist` in Docker | `FRONTEND_PATH` |

Back up the whole `data/` directory (or the mounted volume) together with your `.env` secret. The database uses WAL mode, so copy the file while the service is stopped or snapshot the volume.

### Upgrades

1. Back up `data/` and `.env`.
2. Pull the new image (or `git pull` and rebuild for a source deployment).
3. Restart the service.
4. Sign in and confirm that the vault and attachments are intact.

Database schema changes are applied automatically at startup; existing SQLite files upgrade in place.

### Image registries

- Aliyun ACR: `registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest`
- GitHub Container Registry: `ghcr.io/lj5645/flexvault:latest`

Images are multi-architecture (`linux/amd64`, `linux/arm64`), so Docker selects the matching platform automatically. See [Build and Release](Build-and-Release) for tags and digests.

### Cloudflare Workers

The original Workers mode is fully supported. Configure `wrangler.toml`, then:

```bash
npm install
npx wrangler login
npm run build
npm run deploy
```

### API-only mode

Set `HIDE_WEB_VAULT=1` to return 404 for server-hosted Web Vault pages while keeping the API available for official clients. Remove the variable to restore the Web Vault.

---

## 中文

FlexVault 运行在 Node.js **22.19+（22.x 系列）**或 **24.11+** 上，需要 npm。Docker 不是必需的：容器运行的也是与本地启动脚本相同的 Node.js 进程。

| 方式 | 适用场景 | 入口 |
|---|---|---|
| Node.js（无需 Docker） | 本地机器、虚拟机、systemd/NSSM 服务 | `start-selfhosted.sh` / `start-selfhosted.bat` |
| Docker | 需要可复现的部署 | `Dockerfile.selfhosted` |
| Cloudflare Workers | 无服务器托管 | `wrangler.toml` |

### 本地部署（Node.js）

```bash
git clone https://github.com/lj5645/FlexVault.git
cd FlexVault

npm install
npm run build                  # 构建 Web Vault 到 ./dist

cp .env.selfhosted.example .env
# 编辑 .env，把 JWT_SECRET 改成至少 32 个字符的随机字符串
# 可用 openssl rand -hex 32 生成

./start-selfhosted.sh          # Linux / macOS

start-selfhosted.bat           # Windows
```

打开 `http://localhost:3000` 创建管理员账号。

启动脚本会自动加载 `.env`。首次运行时如果 `.env` 不存在，脚本会复制 `.env.selfhosted.example`、给出提示后退出；编辑好文件再运行一次即可。

手动启动：

```bash
npx tsx --loader ./src/selfhosted/cloudflare-workers-loader.mjs ./src/selfhosted/index.ts
```

生产环境建议用 systemd、pm2 或 NSSM 托管进程，并在前面配置 HTTPS。参见[反向代理与 HTTPS](Reverse-Proxy-and-HTTPS)。

### Docker 部署

```bash
docker run -d \
  --name flexvault \
  -p 3000:3000 \
  -e JWT_SECRET=$(openssl rand -hex 32) \
  -v nodewarden-data:/app/data \
  --restart unless-stopped \
  registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest
```

镜像已内置 Web Vault（`/app/dist`），单容器即可同时提供界面和 API。

> 从其他机器访问时必须使用 HTTPS：浏览器只在安全上下文中提供 `crypto.subtle`（客户端加密依赖它）。

### Docker Compose

```yaml
services:
  flexvault:
    image: registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest
    container_name: flexvault
    ports:
      - "3000:3000"
    environment:
      JWT_SECRET: "replace-with-openssl-rand-hex-32"
      # 仅在受控反向代理终止 TLS 时设为 1
      TRUST_PROXY: "1"
      WEBAUTHN_RP_ID: "vault.example.com"
      WEBAUTHN_ALLOWED_ORIGINS: "https://vault.example.com"
    volumes:
      - ./data:/app/data
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
```

仓库自带的 `docker-compose.selfhosted.yml` 已包含相同的加固选项。

> 使用 bind mount（`./data:/app/data`）时，请确保宿主机目录对 UID/GID 1000 可写（`chown -R 1000:1000 ./data`）。容器以非特权 `node` 用户运行；命名卷会自动继承正确属主。

### 数据目录

| 数据 | 默认路径 | 环境变量 |
|---|---|---|
| SQLite 数据库 | `./data/nodewarden.db` | `DATABASE_PATH` |
| 附件 | `./data/attachments` | `STORAGE_PATH` |
| Web Vault 静态文件 | 本地 `./dist`，Docker 内 `/app/dist` | `FRONTEND_PATH` |

请把整个 `data/` 目录（或挂载卷）与 `.env` 中的密钥一起备份。数据库使用 WAL 模式，建议在服务停止时复制文件，或直接对卷做快照。

### 升级

1. 备份 `data/` 和 `.env`。
2. 拉取新镜像（源码部署则 `git pull` 后重新构建）。
3. 重启服务。
4. 登录确认密码库和附件完整。

数据库结构变更会在启动时自动执行，现有 SQLite 文件可原地升级。

### 镜像仓库

- 阿里云 ACR：`registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest`
- GitHub Container Registry：`ghcr.io/lj5645/flexvault:latest`

镜像为多架构（`linux/amd64`、`linux/arm64`），Docker 会自动选择匹配平台。标签与 digest 见[构建与发布](Build-and-Release)。

### Cloudflare Workers 部署

原始的 Workers 部署模式完全支持。配置 `wrangler.toml` 后执行：

```bash
npm install
npx wrangler login
npm run build
npm run deploy
```

### 仅 API 模式

设置 `HIDE_WEB_VAULT=1` 后，服务器托管的 Web Vault 页面返回 404，API 仍可供官方客户端使用。删除该变量即可恢复 Web Vault。
