[English](#english) | [中文](#中文)

## English

FlexVault is a Bitwarden-compatible, self-hosted password manager. It is a fork of [NodeWarden](https://github.com/shuaiplus/nodewarden) that adds a standalone Node.js server (also packaged as a Docker image) while keeping the original Cloudflare Workers deployment fully supported.

> **Disclaimer.** This project is for learning and discussion purposes only. Back up your vault regularly. FlexVault is not affiliated with Bitwarden; do not report FlexVault issues to the Bitwarden team.

### Highlights

- Bitwarden-compatible API for official desktop, mobile, browser-extension, and CLI clients
- Web Vault with TOTP, passkeys/WebAuthn, Send, password generator, security reports, and import/export
- Three deployment modes from the same codebase: Node.js, Docker, and Cloudflare Workers
- SQLite plus local filesystem storage; no external database or object storage required
- Real-time sync over WebSocket (SignalR JSON and MessagePack)
- Scheduled WebDAV / S3 backups

### Quick start

Docker:

```bash
docker run -d --name flexvault -p 3000:3000 \
  -e JWT_SECRET=$(openssl rand -hex 32) \
  -v nodewarden-data:/app/data \
  --restart unless-stopped \
  registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest
```

Node.js and Compose instructions are on [Deployment](Deployment).

Open the Web Vault over HTTPS (or `localhost`), because browsers only expose `crypto.subtle` in a secure context. See [Reverse Proxy and HTTPS](Reverse-Proxy-and-HTTPS).

### Documentation

| Page | Contents |
|---|---|
| [Features](Features) | Feature list, tested clients, limitations |
| [Deployment](Deployment) | Node.js, Docker, Compose, data paths, upgrades |
| [Configuration](Configuration) | Environment variables and defaults |
| [Reverse Proxy and HTTPS](Reverse-Proxy-and-HTTPS) | nginx/Caddy examples, WebSocket, TRUST_PROXY |
| [Security](Security) | Hardening checklist and built-in protections |
| [Architecture](Architecture) | How Cloudflare primitives are emulated on Node.js |
| [Build and Release](Build-and-Release) | Local builds, CI images, version numbering |
| [FAQ](FAQ) | Common errors and troubleshooting |
| [Release Notes](Release-Notes) | Release history and policy |

### Security first

This is a password vault, so treat every deployment as security-sensitive. Read [Security](Security) before exposing the service. At minimum:

1. Generate a unique `JWT_SECRET`; the server refuses documented placeholder values.
2. Serve the Web Vault over HTTPS.
3. Set `TRUST_PROXY=1` only behind a proxy that overwrites `X-Forwarded-*` and `X-Real-IP`.
4. Keep `ALLOW_LEGACY_WS_QUERY_TOKEN=0`.
5. Back up the `data/` directory regularly and test restores.

### License and credits

LGPL-3.0. Built on [NodeWarden](https://github.com/shuaiplus/nodewarden), [Bitwarden](https://bitwarden.com/), and [Vaultwarden](https://github.com/dani-garcia/vaultwarden).

---

## 中文

FlexVault 是一个 Bitwarden 兼容的自托管密码管理器，基于 [NodeWarden](https://github.com/shuaiplus/nodewarden) 开发，新增了可独立运行的 Node.js 服务（同时提供 Docker 镜像），并保持 Cloudflare Workers 部署模式完全兼容。

> **免责声明**：本项目仅供学习与交流，请定期备份密码库。FlexVault 与 Bitwarden 官方无关，请不要向 Bitwarden 官方反馈 FlexVault 的问题。

### 主要特性

- 兼容 Bitwarden API，支持官方桌面端、移动端、浏览器扩展和 CLI 客户端
- Web Vault 支持 TOTP、通行密钥/WebAuthn、Send、密码生成器、安全报告和导入导出
- 同一套代码支持三种部署方式：Node.js、Docker 和 Cloudflare Workers
- 使用 SQLite 和本地文件系统存储，无需外部数据库或对象存储
- 通过 WebSocket 实时同步（支持 SignalR JSON 和 MessagePack）
- 支持 WebDAV / S3 定时备份

### 快速开始

Docker：

```bash
docker run -d --name flexvault -p 3000:3000 \
  -e JWT_SECRET=$(openssl rand -hex 32) \
  -v nodewarden-data:/app/data \
  --restart unless-stopped \
  registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest
```

Node.js 和 Docker Compose 的用法见[部署](Deployment)。

请通过 HTTPS（或 `localhost`）访问 Web Vault，因为浏览器只在安全上下文中提供 `crypto.subtle`。参见[反向代理与 HTTPS](Reverse-Proxy-and-HTTPS)。

### 文档索引

| 页面 | 内容 |
|---|---|
| [功能特性](Features) | 功能列表、已测试客户端、已知限制 |
| [部署](Deployment) | Node.js、Docker、Compose、数据目录、升级 |
| [配置](Configuration) | 环境变量与默认值 |
| [反向代理与 HTTPS](Reverse-Proxy-and-HTTPS) | nginx/Caddy 示例、WebSocket、TRUST_PROXY |
| [安全](Security) | 加固清单与内置防护 |
| [架构](Architecture) | 如何在 Node.js 上模拟 Cloudflare 能力 |
| [构建与发布](Build-and-Release) | 本地构建、CI 镜像、版本号规则 |
| [常见问题](FAQ) | 常见错误与排查 |
| [更新记录](Release-Notes) | 发布历史与记录规则 |

### 安全优先

这是密码库服务，请把任何部署都当作安全敏感系统对待。对外暴露前请先阅读[安全](Security)。最低要求：

1. 生成唯一的 `JWT_SECRET`；服务会拒绝文档中的占位值。
2. 通过 HTTPS 提供 Web Vault。
3. 仅在反向代理会覆盖 `X-Forwarded-*` 和 `X-Real-IP` 时才设置 `TRUST_PROXY=1`。
4. 保持 `ALLOW_LEGACY_WS_QUERY_TOKEN=0`。
5. 定期备份 `data/` 目录，并验证恢复流程。

### 许可与致谢

LGPL-3.0。基于 [NodeWarden](https://github.com/shuaiplus/nodewarden)、[Bitwarden](https://bitwarden.com/) 和 [Vaultwarden](https://github.com/dani-garcia/vaultwarden)。
