[English](#english) | [中文](#中文)

## English

### Where the release history lives

The complete, bilingual release history is maintained in [`RELEASE_NOTES.md`](https://github.com/lj5645/FlexVault/blob/main/RELEASE_NOTES.md) in the repository. It is the single public source of truth and includes every release: upstream NodeWarden features and the local fork releases (self-hosting, Docker images, security hardening).

`CHANGELOG.md` is different: it is the maintainer's detailed local log (commit-level changes, upstream merge notes, verification commands, known upstream issues). It is git-ignored and is not published to GitHub.

### Latest release

**1.8.2.2** — 2026-12-01

- Reject the documented placeholder `JWT_SECRET` at startup
- HSTS on HTTPS responses
- Startup warning when `TRUST_PROXY=1`
- Bounded self-hosted cache (fixes memory growth)
- Container hardening in the bundled Compose file

### Image tags

| Registry | Pull |
|---|---|
| Aliyun ACR | `docker pull registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:1.8.2.2` |
| Aliyun ACR | `docker pull registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest` |
| GHCR | `docker pull ghcr.io/lj5645/flexvault:latest` |

### Version overview

| Version | Date | Highlights |
|---|---|---|
| 1.8.2.2 | 2026-12-01 | Self-hosted security hardening |
| 1.8.2.1 | 2026-12-01 | Upstream-based `X.Y.Z.N` numbering; rebuilt images |
| 1.8.5 | 2026-12-01 | Transitional image; deprecated, kept for existing deployments |
| 1.8.4 | 2026-11-18 | GHCR target, native multi-architecture builds |
| 1.8.3 | 2026-11-01 | Self-hosted notification fixes, MessagePack, push-relay backoff |
| 1.8.2 | 2026-12-01 | Upstream: nested folders, Bitwarden 2026.11 compatibility |
| 1.8.0 | 2026-08-31 | Upstream features plus self-hosted parity |
| 1.7.4 | 2026-07-13 | Node.js runtime bring-up and Docker fixes |
| 1.7.1 | 2026-06-26 | Initial self-hosted adaptation |
| 1.4.x | 2026-04 | First Node.js self-hosting and image workflow |

For full details, commit links, and migration notes, open [`RELEASE_NOTES.md`](https://github.com/lj5645/FlexVault/blob/main/RELEASE_NOTES.md).

---

## 中文

### 发布历史在哪里

完整的中英双语发布历史维护在仓库的 [`RELEASE_NOTES.md`](https://github.com/lj5645/FlexVault/blob/main/RELEASE_NOTES.md)，它是唯一的公开信息来源，覆盖所有发布：上游 NodeWarden 功能以及本分支的本地发布（自托管、Docker 镜像、安全加固）。

`CHANGELOG.md` 不同：它是维护者本地的详细工作日志（提交级变更、上游合并记录、验证命令、上游已知问题），已被 git 忽略，不发布到 GitHub。

### 最新版本

**1.8.2.2** — 2026-12-01

- 启动时拒绝文档中的占位 `JWT_SECRET`
- HTTPS 响应下发 HSTS
- `TRUST_PROXY=1` 时输出启动警告
- 自托管缓存增加上限，修复内存增长
- 自带 Compose 文件增加容器加固选项

### 镜像标签

| 仓库 | 拉取命令 |
|---|---|
| 阿里云 ACR | `docker pull registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:1.8.2.2` |
| 阿里云 ACR | `docker pull registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:latest` |
| GHCR | `docker pull ghcr.io/lj5645/flexvault:latest` |

### 版本概览

| 版本 | 日期 | 要点 |
|---|---|---|
| 1.8.2.2 | 2026-12-01 | 自托管安全加固 |
| 1.8.2.1 | 2026-12-01 | 改用 `X.Y.Z.N` 编号并重建镜像 |
| 1.8.5 | 2026-12-01 | 过渡镜像，已废弃，仅为兼容旧部署保留 |
| 1.8.4 | 2026-11-18 | 支持 GHCR，原生多架构构建 |
| 1.8.3 | 2026-11-01 | 自托管通知修复、MessagePack、推送中继退避 |
| 1.8.2 | 2026-12-01 | 上游：嵌套文件夹、兼容 Bitwarden 2026.11 |
| 1.8.0 | 2026-08-31 | 上游功能与自托管对齐 |
| 1.7.4 | 2026-07-13 | Node.js 运行时接入与 Docker 修复 |
| 1.7.1 | 2026-06-26 | 初始自托管适配 |
| 1.4.x | 2026-04 | 首次实现 Node.js 自托管与镜像工作流 |

完整的变更条目、提交链接和迁移说明请查看 [`RELEASE_NOTES.md`](https://github.com/lj5645/FlexVault/blob/main/RELEASE_NOTES.md)。
