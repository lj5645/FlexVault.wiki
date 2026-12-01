[English](#english) | [中文](#中文)

## English

FlexVault is a Bitwarden-compatible, self-hosted password manager. It is a fork of [NodeWarden](https://github.com/shuaiplus/nodewarden) that adds a standalone Node.js server and a Docker image while keeping the original Cloudflare Workers deployment fully supported. The same server code runs in all three modes.

> **Disclaimer.** This project is for learning and discussion purposes only. Back up your vault regularly. FlexVault is not affiliated with Bitwarden; do not report FlexVault issues to the Bitwarden team.

### Start here

| I want to... | Page |
|---|---|
| Deploy on my own machine or server | [Node.js deployment](Deploy-Nodejs) |
| Deploy with Docker or Docker Compose | [Docker deployment](Deploy-Docker) |
| Deploy with the original upstream serverless mode | [Cloudflare Workers deployment](Deploy-Cloudflare-Workers) |
| Compare the three deployment modes | [Deployment overview](Deployment) |
| Learn how to use the vault and official clients | [Usage](Usage) |
| Configure environment variables | [Configuration](Configuration) |
| Put HTTPS and a reverse proxy in front | [Reverse Proxy and HTTPS](Reverse-Proxy-and-HTTPS) |
| Serve HTTPS directly with a domain certificate | [Native HTTPS configuration](Configuration#native-https) |
| Harden a deployment | [Security](Security) |
| Understand the self-hosted runtime | [Architecture](Architecture) |
| Build images or cut a release | [Build and Release](Build-and-Release) |
| Fix a problem | [FAQ](FAQ) |
| See every release | [Update History](Update-History) |

### Project

- Repository: [lj5645/FlexVault](https://github.com/lj5645/FlexVault)
- Public release file: [RELEASE_NOTES.md](https://github.com/lj5645/FlexVault/blob/main/RELEASE_NOTES.md)
- License: LGPL-3.0

Built on [NodeWarden](https://github.com/shuaiplus/nodewarden), [Bitwarden](https://bitwarden.com/), and [Vaultwarden](https://github.com/dani-garcia/vaultwarden).

---

## 中文

FlexVault 是一个 Bitwarden 兼容的自托管密码管理器，基于 [NodeWarden](https://github.com/shuaiplus/nodewarden) 开发，新增了可独立运行的 Node.js 服务和 Docker 镜像，同时保持原始 Cloudflare Workers 部署模式完全兼容。三种模式运行的是同一套服务端代码。

> **免责声明**：本项目仅供学习与交流，请定期备份密码库。FlexVault 与 Bitwarden 官方无关，请不要向 Bitwarden 官方反馈 FlexVault 的问题。

### 从这里开始

| 我想要… | 页面 |
|---|---|
| 部署在自己的机器或服务器上 | [Node.js 部署](Deploy-Nodejs) |
| 使用 Docker 或 Docker Compose 部署 | [Docker 部署](Deploy-Docker) |
| 使用原始的上游无服务器部署方式 | [Cloudflare Workers 部署](Deploy-Cloudflare-Workers) |
| 对比三种部署方式 | [部署方式概览](Deployment) |
| 了解密码库和官方客户端怎么用 | [使用方法](Usage) |
| 配置环境变量 | [配置](Configuration) |
| 配置 HTTPS 和反向代理 | [反向代理与 HTTPS](Reverse-Proxy-and-HTTPS) |
| 用域名证书直接提供 HTTPS | [原生 HTTPS 配置](Configuration#native-https) |
| 加固部署 | [安全](Security) |
| 了解自托管运行时 | [架构](Architecture) |
| 构建镜像或发布版本 | [构建与发布](Build-and-Release) |
| 排查问题 | [常见问题](FAQ) |
| 查看全部版本更新 | [更新记录](Update-History) |

### 项目信息

- 仓库：[lj5645/FlexVault](https://github.com/lj5645/FlexVault)
- 公开发布记录：[RELEASE_NOTES.md](https://github.com/lj5645/FlexVault/blob/main/RELEASE_NOTES.md)
- 许可：LGPL-3.0

基于 [NodeWarden](https://github.com/shuaiplus/nodewarden)、[Bitwarden](https://bitwarden.com/) 和 [Vaultwarden](https://github.com/dani-garcia/vaultwarden)。
