[English](#english) | [中文](#中文)

## English

The Docker image runs the same Node.js server as the source deployment and bundles the Web Vault at `/app/dist`, so one container serves both the UI and the API. Images are multi-architecture (`linux/amd64`, `linux/arm64`).

### Images

| Registry | Pull |
|---|---|
| Aliyun ACR | `docker pull registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest` |
| Aliyun ACR (pinned) | `docker pull registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:1.8.2.8` |
| GHCR | `docker pull ghcr.io/lj5645/flexvault:latest` |
| GHCR (pinned) | `docker pull ghcr.io/lj5645/flexvault:1.8.2.8` |

Both registries are published by the same workflow (`.github/workflows/docker.yml`). Its `target` input accepts `both` (default), `aliyun`, or `ghcr`; the default publishes the same multi-arch image to both registries in one run. There is no separate GHCR workflow. Tags follow `X.Y.Z.N`; see [Build and Release](Build-and-Release). `latest` tracks the newest release.

### Run with `docker run`

```bash
docker run -d \
  --name flexvault \
  -p 3000:3000 \
  -e JWT_SECRET=$(openssl rand -hex 32) \
  -e TRUST_PROXY=1 \
  -e WEBAUTHN_RP_ID=vault.example.com \
  -e WEBAUTHN_ALLOWED_ORIGINS=https://vault.example.com \
  -v nodewarden-data:/app/data \
  --security-opt no-new-privileges:true \
  --cap-drop ALL \
  --restart unless-stopped \
  registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest
```

Open `https://vault.example.com` (or `http://localhost:3000`) and create the first account.

Only enable `TRUST_PROXY=1` when a proxy you control overwrites the forwarding headers. See [Reverse Proxy and HTTPS](Reverse-Proxy-and-HTTPS).

### Native HTTPS

Native TLS is off by default; the container serves HTTP unless both `TLS_CERT_PATH` and `TLS_KEY_PATH` are set.

Mount the certificate directory read-only and pass the paths **as they appear inside the container**:

```bash
docker run -d \
  --name flexvault \
  -p 3000:3000 \
  -e JWT_SECRET=$(openssl rand -hex 32) \
  -e TLS_CERT_PATH=/certs/fullchain.pem \
  -e TLS_KEY_PATH=/certs/privkey.pem \
  -v /etc/letsencrypt/live/abc.com:/certs:ro \
  -v nodewarden-data:/app/data \
  --restart unless-stopped \
  registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest
```

Open `https://abc.com:3000`.

- The container runs as UID/GID 1000, so the certificate and key must be readable by that user. Let's Encrypt's `privkey.pem` is usually root-only; copy it to a protected directory readable by 1000 or adjust ownership. `chmod 600` (or `640`) is enough; never use `777`.
- Add `TLS_KEY_PASSPHRASE` only when the private key is encrypted.
- If the host path does not exist, Docker creates an empty directory at `/certs`; the server then exits with `file not found`.
- Native TLS uses TLS 1.2+, adds HSTS to HTTPS responses, and switches WebSocket notifications to `wss`.
- Certificates are read at startup; restart the container after renewal.
- Any invalid, mismatched, unreadable, or missing file makes the container exit with code 1. It does not fall back to HTTP, and the health check stays unhealthy. Read the bilingual message with `docker logs flexvault`.

In Compose, add the two environment variables and the read-only volume to the service; the paths are container paths. The image health check probes HTTPS when both TLS paths are set and HTTP otherwise.

See [Configuration](Configuration#native-https-startup-errors) for the full startup error table.

### Docker Compose

The repository's `docker-compose.selfhosted.yml` builds the image locally. To use the published image instead, use:

```yaml
services:
  flexvault:
    image: registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest
    container_name: flexvault
    ports:
      - "3000:3000"
    environment:
      JWT_SECRET: "${JWT_SECRET}"
      TRUST_PROXY: "1"
      WEBAUTHN_RP_ID: "vault.example.com"
      WEBAUTHN_ALLOWED_ORIGINS: "https://vault.example.com"
      MAX_UPLOAD_BYTES: "104857600"
    volumes:
      - ./data:/app/data
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://localhost:3000/api/version"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s
```

Set `JWT_SECRET` in a `.env` file next to the Compose file, or use a secret manager. Do not commit it.

The container runs as the unprivileged `node` user (UID/GID 1000). With a bind mount, make the host directory writable:

```bash
mkdir -p ./data && chown -R 1000:1000 ./data
```

Named volumes are initialized with the correct ownership automatically.

If you enable native TLS in Compose, also switch the health check to HTTPS or copy the conditional used by the repository's `docker-compose.selfhosted.yml`; an HTTP probe against a TLS-only container always fails.

### Environment variables

Only `JWT_SECRET` is required. Common additions:

| Variable | Purpose |
|---|---|
| `PORT` | Listen port inside the container (default `3000`) |
| `TRUST_PROXY` | Trust proxy headers; only behind a controlled proxy |
| `MAX_UPLOAD_BYTES` | Upload cap (default 100 MB); align the proxy limit |
| `TLS_CERT_PATH` | PEM full-chain certificate for native HTTPS; requires `TLS_KEY_PATH` |
| `TLS_KEY_PATH` | PEM private key for native HTTPS |
| `TLS_KEY_PASSPHRASE` | Passphrase for an encrypted private key |
| `WEBAUTHN_RP_ID` | Public hostname for passkeys |
| `WEBAUTHN_ALLOWED_ORIGINS` | Allowed origins for official-client WebAuthn |
| `HIDE_WEB_VAULT` | `1` serves the API only |

The complete list is on [Configuration](Configuration).

### Logs and health

```bash
docker logs -f flexvault
docker inspect --format='{{.State.Health.Status}}' flexvault
```

The image health check requests `/api/version`. Compose deployments can use `docker compose ps`.

### Backup

Stop the container, then archive the volume:

```bash
docker run --rm \
  -v nodewarden-data:/data \
  -v "$PWD":/backup \
  alpine tar czf /backup/flexvault-data.tgz -C /data .
```

For a bind mount, archive `./data` directly. Restore by extracting into the volume or directory while the container is stopped. Keep `.env` with the backup so `JWT_SECRET` stays consistent.

### Upgrade

```bash
docker pull registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest
docker stop flexvault && docker rm flexvault
# run the container again with the same volume and environment
```

Or with Compose: `docker compose pull && docker compose up -d`. Schema migrations run at startup. To roll back, run a previous tag against the same volume.

### Build the image locally

```bash
docker build -f Dockerfile.selfhosted -t flexvault:local .
docker run --rm -p 3000:3000 -e JWT_SECRET=$(openssl rand -hex 32) flexvault:local
```

### API-only mode

Add `-e HIDE_WEB_VAULT=1` to return 404 for server-hosted Web Vault pages while keeping the API available for official clients.

---

## 中文

Docker 镜像运行的是与源码部署相同的 Node.js 服务，并在 `/app/dist` 内置 Web Vault，因此单个容器即可同时提供界面和 API。镜像为多架构（`linux/amd64`、`linux/arm64`）。

### 镜像

| 仓库 | 拉取 |
|---|---|
| 阿里云 ACR | `docker pull registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest` |
| 阿里云 ACR（固定版本） | `docker pull registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:1.8.2.8` |
| GHCR | `docker pull ghcr.io/lj5645/flexvault:latest` |
| GHCR（固定版本） | `docker pull ghcr.io/lj5645/flexvault:1.8.2.8` |

两个仓库由同一个工作流（`.github/workflows/docker.yml`）发布。`target` 可选 `both`（默认）、`aliyun` 或 `ghcr`；默认的 `both` 会在一次运行中把同一份多架构镜像推送到两个仓库，不存在单独的 GHCR 工作流。标签遵循 `X.Y.Z.N`，见[构建与发布](Build-and-Release)。`latest` 指向最新发布。

### 使用 `docker run`

```bash
docker run -d \
  --name flexvault \
  -p 3000:3000 \
  -e JWT_SECRET=$(openssl rand -hex 32) \
  -e TRUST_PROXY=1 \
  -e WEBAUTHN_RP_ID=vault.example.com \
  -e WEBAUTHN_ALLOWED_ORIGINS=https://vault.example.com \
  -v nodewarden-data:/app/data \
  --security-opt no-new-privileges:true \
  --cap-drop ALL \
  --restart unless-stopped \
  registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest
```

打开 `https://vault.example.com`（或 `http://localhost:3000`）创建第一个账号。

仅当受控反向代理会覆盖转发头时才启用 `TRUST_PROXY=1`。参见[反向代理与 HTTPS](Reverse-Proxy-and-HTTPS)。

### 原生 HTTPS

原生 TLS 默认关闭；只有同时设置 `TLS_CERT_PATH` 与 `TLS_KEY_PATH` 时，容器才使用 HTTPS。

把证书目录以只读方式挂载，并把路径写成**容器内路径**：

```bash
docker run -d \
  --name flexvault \
  -p 3000:3000 \
  -e JWT_SECRET=$(openssl rand -hex 32) \
  -e TLS_CERT_PATH=/certs/fullchain.pem \
  -e TLS_KEY_PATH=/certs/privkey.pem \
  -v /etc/letsencrypt/live/abc.com:/certs:ro \
  -v nodewarden-data:/app/data \
  --restart unless-stopped \
  registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest
```

访问 `https://abc.com:3000`。

- 容器以 UID/GID 1000 运行，证书和私钥必须对该用户可读。Let's Encrypt 的 `privkey.pem` 通常是 root 专属，需要复制到该用户可读的受保护目录或调整属主；权限用 `600` 或 `640` 即可，不要使用 `777`。
- 只有私钥已加密时才需要设置 `TLS_KEY_PASSPHRASE`。
- 如果宿主机路径不存在，Docker 会在 `/certs` 创建一个空目录，服务会以 `file not found` 退出。
- 原生 TLS 使用 TLS 1.2+，HTTPS 响应带 HSTS，WebSocket 通知自动切换为 `wss`。
- 证书在启动时读取；续期后需要重启容器。
- 文件非法、不匹配、无权限或缺失时，容器会以退出码 1 结束，不会回退到 HTTP，健康检查会保持不健康。使用 `docker logs flexvault` 查看中英双语提示。

Compose 部署时，在服务中加上这两个环境变量和只读挂载即可，路径仍然是容器内路径。镜像健康检查会在两个 TLS 路径都设置时探测 HTTPS，否则直接探测 HTTP。

完整启动错误对照表见[配置](Configuration#native-https-startup-errors)。

### Docker Compose

仓库自带的 `docker-compose.selfhosted.yml` 会本地构建镜像。如需使用已发布的镜像，可改为：

```yaml
services:
  flexvault:
    image: registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest
    container_name: flexvault
    ports:
      - "3000:3000"
    environment:
      JWT_SECRET: "${JWT_SECRET}"
      TRUST_PROXY: "1"
      WEBAUTHN_RP_ID: "vault.example.com"
      WEBAUTHN_ALLOWED_ORIGINS: "https://vault.example.com"
      MAX_UPLOAD_BYTES: "104857600"
    volumes:
      - ./data:/app/data
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://localhost:3000/api/version"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s
```

在 Compose 文件同目录的 `.env` 中设置 `JWT_SECRET`，或使用密钥管理工具。不要提交到仓库。

容器以非特权 `node` 用户（UID/GID 1000）运行。使用 bind mount 时需要让宿主机目录可写：

```bash
mkdir -p ./data && chown -R 1000:1000 ./data
```

命名卷会自动初始化正确属主。

如果在 Compose 中启用原生 TLS，请同时把健康检查改为 HTTPS，或直接复制仓库 `docker-compose.selfhosted.yml` 中的条件判断；对只提供 TLS 的容器发 HTTP 探测会一直失败。

### 环境变量

必填项只有 `JWT_SECRET`。常用项：

| 变量 | 用途 |
|---|---|
| `PORT` | 容器内监听端口（默认 `3000`） |
| `TRUST_PROXY` | 信任代理头，仅在受控代理后启用 |
| `MAX_UPLOAD_BYTES` | 上传上限（默认 100 MB），需与代理上限一致 |
| `TLS_CERT_PATH` | 原生 HTTPS 的 PEM 完整证书链；需与 `TLS_KEY_PATH` 同时设置 |
| `TLS_KEY_PATH` | 原生 HTTPS 的 PEM 私钥 |
| `TLS_KEY_PASSPHRASE` | 加密私钥的口令 |
| `WEBAUTHN_RP_ID` | 通行密钥使用的公网域名 |
| `WEBAUTHN_ALLOWED_ORIGINS` | 官方客户端 WebAuthn 允许的来源 |
| `HIDE_WEB_VAULT` | 设为 `1` 仅提供 API |

完整列表见[配置](Configuration)。

### 日志与健康检查

```bash
docker logs -f flexvault
docker inspect --format='{{.State.Health.Status}}' flexvault
```

镜像健康检查请求 `/api/version`。Compose 部署可使用 `docker compose ps`。

### 备份

停止容器后打包数据卷：

```bash
docker run --rm \
  -v nodewarden-data:/data \
  -v "$PWD":/backup \
  alpine tar czf /backup/flexvault-data.tgz -C /data .
```

使用 bind mount 时直接打包 `./data`。恢复时在容器停止状态下解压回卷或目录。请把 `.env` 一并备份，确保 `JWT_SECRET` 保持一致。

### 升级

```bash
docker pull registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest
docker stop flexvault && docker rm flexvault
# 使用相同的卷和环境变量重新运行容器
```

使用 Compose 时执行 `docker compose pull && docker compose up -d`。表结构迁移会在启动时自动执行。回滚时对同一个卷运行旧标签即可。

### 本地构建镜像

```bash
docker build -f Dockerfile.selfhosted -t flexvault:local .
docker run --rm -p 3000:3000 -e JWT_SECRET=$(openssl rand -hex 32) flexvault:local
```

### 仅 API 模式

添加 `-e HIDE_WEB_VAULT=1` 后，服务器托管的 Web Vault 页面返回 404，API 仍可供官方客户端使用。
