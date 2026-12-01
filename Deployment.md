[English](#english) | [中文](#中文)

## English

FlexVault supports three deployment modes. They run the same server code but store data in different places and have different operational requirements.

| Mode | Data storage | Best for | Guide |
|---|---|---|---|
| Node.js (no Docker) | SQLite file + local attachment directory | A machine or VM you manage, systemd/pm2/NSSM services | [Node.js deployment](Deploy-Nodejs) |
| Docker / Compose | Named volume or bind mount | Reproducible deployments, NAS, small servers | [Docker deployment](Deploy-Docker) |
| Cloudflare Workers | D1 database + R2 bucket (or KV) | No server to maintain, global edge hosting | [Cloudflare Workers deployment](Deploy-Cloudflare-Workers) |

### Shared requirements

- A unique `JWT_SECRET` of at least 32 characters. The server rejects documented placeholder values and secrets shorter than 32 characters on startup.
- HTTPS for the Web Vault. Browsers only expose `crypto.subtle`, which the vault needs for client-side encryption, in a secure context (`https://` or `localhost`). FlexVault can terminate TLS itself with `TLS_CERT_PATH` / `TLS_KEY_PATH` (disabled by default), or you can use a reverse proxy. See [Configuration](Configuration#native-https) and [Reverse Proxy and HTTPS](Reverse-Proxy-and-HTTPS).
- A reverse proxy if you expose the Node.js/Docker HTTP port to other machines and do not enable native TLS. See [Reverse Proxy and HTTPS](Reverse-Proxy-and-HTTPS).
- Regular backups. For self-hosted modes, back up the `data/` directory; on Workers, back up the D1 database and R2/KV data.

### Choosing a mode

- **Node.js** gives you direct control, the simplest debugging story, and no container runtime. Use a process manager to keep it running.
- **Docker** packages the same Node.js process with the Web Vault and a pinned runtime. Use it when you want reproducible upgrades and easy volume management.
- **Cloudflare Workers** is the original upstream mode. It requires no server, but your data lives in Cloudflare D1/R2 and you manage secrets and bindings in the Cloudflare dashboard.

### After deployment

1. Open the site over HTTPS and create the first account; it becomes the administrator.
2. Create invite codes for additional users.
3. Configure official clients with your server URL. See [Usage](Usage).
4. Read [Security](Security) before exposing the service to the internet.

### Related pages

- [Configuration](Configuration) — environment variables
- [Usage](Usage) — accounts, clients, vault features
- [FAQ](FAQ) — common deployment errors
- [Update History](Update-History) — every release

---

## 中文

FlexVault 支持三种部署方式。它们运行同一套服务端代码，但数据存放位置和运维要求不同。

| 方式 | 数据存储 | 适用场景 | 指南 |
|---|---|---|---|
| Node.js（无需 Docker） | SQLite 文件 + 本地附件目录 | 自己管理的机器或虚拟机、systemd/pm2/NSSM 服务 | [Node.js 部署](Deploy-Nodejs) |
| Docker / Compose | 命名卷或 bind mount | 需要可复现部署、NAS、小型服务器 | [Docker 部署](Deploy-Docker) |
| Cloudflare Workers | D1 数据库 + R2 存储桶（或 KV） | 不想维护服务器、全球边缘托管 | [Cloudflare Workers 部署](Deploy-Cloudflare-Workers) |

### 共同要求

- 唯一的 `JWT_SECRET`，至少 32 个字符。服务启动时会拒绝文档占位值和短于 32 个字符的密钥。
- Web Vault 必须通过 HTTPS 访问。浏览器只在安全上下文（`https://` 或 `localhost`）中提供密码库客户端加密所需的 `crypto.subtle`。FlexVault 可以用 `TLS_CERT_PATH` / `TLS_KEY_PATH` 自行终止 TLS（默认关闭），也可以使用反向代理。参见[配置](Configuration#native-https)和[反向代理与 HTTPS](Reverse-Proxy-and-HTTPS)。
- 如果未启用原生 TLS，又把 Node.js/Docker 的 HTTP 端口暴露给其他机器，需要反向代理。参见[反向代理与 HTTPS](Reverse-Proxy-and-HTTPS)。
- 定期备份。自托管模式备份 `data/` 目录；Workers 模式备份 D1 数据库和 R2/KV 数据。

### 如何选择

- **Node.js**：控制最直接、排查最简单，不需要容器运行时。建议配合进程管理器保持运行。
- **Docker**：把同一个 Node.js 进程、Web Vault 和固定运行时打包在一起，适合需要可复现升级和方便管理卷的场景。
- **Cloudflare Workers**：原始上游模式，无需服务器，但数据存放在 Cloudflare D1/R2，密钥和绑定需要在 Cloudflare 控制台管理。

### 部署完成后

1. 通过 HTTPS 打开站点并创建第一个账号，该账号成为管理员。
2. 为其他用户创建邀请码。
3. 在官方客户端中填写服务器地址。参见[使用方法](Usage)。
4. 对外网开放前先阅读[安全](Security)。

### 相关页面

- [配置](Configuration) — 环境变量
- [使用方法](Usage) — 账号、客户端、密码库功能
- [常见问题](FAQ) — 常见部署错误
- [更新记录](Update-History) — 全部版本
