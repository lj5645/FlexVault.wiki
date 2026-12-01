[English](#english) | [中文](#中文)

## English

### Requirements

- Node.js `^22.23.4`, `^24.22.1`, or `^26.12.1` (see `engines` in `package.json`)
- npm 10.x (the project pins `npm@10.9.8`)
- Docker only if you build or run container images

### Local build

```bash
npm ci
npm run build                                  # Web Vault -> ./dist
npx tsc -p tsconfig.selfhosted.json --noEmit   # type-check the self-hosted code
```

Run the server from source:

```bash
npx tsx --loader ./src/selfhosted/cloudflare-workers-loader.mjs ./src/selfhosted/index.ts
```

### Tests

```bash
npm run test:selfhosted
npm run test:config-compatibility
npm run test:vault-compatibility
npm run test:web-crypto
npm run test:notifications-security
npm run test:webauthn-connectors
```

Run the self-hosted suite serially if your machine has port conflicts:

```bash
npx tsx --test --test-concurrency=1 scripts/selfhosted-http.test.ts scripts/selfhosted-assets.test.ts scripts/selfhosted-storage.test.ts scripts/selfhosted-websocket.test.ts
```

`npm run test:folder-tree` refers to `scripts/folder-tree.test.ts`, which upstream has not published. It is not part of CI.

### Docker image

```bash
docker build -f Dockerfile.selfhosted -t flexvault:local .
docker run --rm -p 3000:3000 -e JWT_SECRET=$(openssl rand -hex 32) flexvault:local
```

The image runs the same Node.js server as the source deployment and bundles the Web Vault at `/app/dist`.

### GitHub Actions

`.github/workflows/docker.yml` is a manual workflow:

| Input | Default | Values |
|---|---|---|
| `tag` | `latest`-style version chosen at dispatch | Image tag, for example `1.8.2.2` |
| `target` | `both` | `both`, `aliyun`, or `ghcr` |

The workflow builds `linux/amd64` and `linux/arm64` on native runners, merges them into one multi-architecture manifest, and runs a container smoke test (`verify-image`).

- Aliyun ACR requires the `ALIYUN_REGISTRY`, `ALIYUN_NAMESPACE`, `ALIYUN_USERNAME`, and `ALIYUN_PASSWORD` secrets.
- GHCR uses the built-in `GITHUB_TOKEN` with `packages: write`.

Published images:

- `registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:<tag>`
- `ghcr.io/lj5645/flexvault:<tag>`

A workflow run publishes to one or both registries, depending on `target`. The default `both` publishes the same multi-arch image to Aliyun ACR and GHCR in one run; the image contents are identical.

### Version numbering

Local releases follow upstream's version plus a revision counter: **`X.Y.Z.N`**.

- `X.Y.Z` is the upstream NodeWarden version, for example `1.8.2`.
- `N` increments for every local change that produces a new image: `1.8.2.1`, `1.8.2.2`, and so on.
- When upstream moves to a new version, the counter resets: upstream `1.8.3` becomes `1.8.3.1`.
- Keep `package.json`, `package-lock.json`, `shared/app-version.ts`, and the Docker image tag identical.
- Document-only changes do not need a version bump.

Tags published before this scheme (`1.8.3`, `1.8.4`, `1.8.5`) remain available but are deprecated.

### Changelog and release notes

- `RELEASE_NOTES.md` is the public, bilingual history of every release. It is tracked in git and published on GitHub. The wiki [Update History](Update-History) page mirrors it.
- `CHANGELOG.md` is the maintainer's detailed local log. It is git-ignored and intentionally not published; it records sync merges, commit-level details, verification commands, and known upstream issues.
- Every user-visible change gets an entry in `RELEASE_NOTES.md`; every repository change also gets a dated entry in the local `CHANGELOG.md`.

### Upstream sync

1. `git fetch upstream && git merge upstream/main`
2. Resolve conflicts, keeping the self-hosted dependencies and overrides (`@libsql/client`, `dotenv`, `node-cron`, `ws`, `undici`, `uuid`).
3. Run `npm ci`, type-check, build, and the test suites above.
4. Start the self-hosted server and smoke-test registration, login, `/api/sync`, folder creation, and attachments.
5. Update `CHANGELOG.md` and `RELEASE_NOTES.md`, bump `N`, and dispatch the Docker workflow.

---

## 中文

### 环境要求

- Node.js `^22.23.4`、`^24.22.1` 或 `^26.12.1`（见 `package.json` 的 `engines`）
- npm 10.x（项目固定 `npm@10.9.8`）
- 仅在构建或运行容器镜像时需要 Docker

### 本地构建

```bash
npm ci
npm run build                                  # 构建 Web Vault 到 ./dist
npx tsc -p tsconfig.selfhosted.json --noEmit   # 自托管代码类型检查
```

从源码启动：

```bash
npx tsx --loader ./src/selfhosted/cloudflare-workers-loader.mjs ./src/selfhosted/index.ts
```

### 测试

```bash
npm run test:selfhosted
npm run test:config-compatibility
npm run test:vault-compatibility
npm run test:web-crypto
npm run test:notifications-security
npm run test:webauthn-connectors
```

如果机器存在端口冲突，可串行运行自托管测试：

```bash
npx tsx --test --test-concurrency=1 scripts/selfhosted-http.test.ts scripts/selfhosted-assets.test.ts scripts/selfhosted-storage.test.ts scripts/selfhosted-websocket.test.ts
```

`npm run test:folder-tree` 指向的 `scripts/folder-tree.test.ts` 上游尚未提交，不属于 CI 流程。

### Docker 镜像

```bash
docker build -f Dockerfile.selfhosted -t flexvault:local .
docker run --rm -p 3000:3000 -e JWT_SECRET=$(openssl rand -hex 32) flexvault:local
```

镜像运行的是与源码部署相同的 Node.js 服务，并在 `/app/dist` 内置 Web Vault。

### GitHub Actions

`.github/workflows/docker.yml` 是手动触发的工作流：

| 输入 | 默认值 | 可选值 |
|---|---|---|
| `tag` | 触发时指定 | 镜像标签，例如 `1.8.2.2` |
| `target` | `both` | `both`、`aliyun` 或 `ghcr` |

工作流在原生 runner 上分别构建 `linux/amd64` 和 `linux/arm64`，合并为多架构 manifest，并运行容器冒烟测试（`verify-image`）。

- 阿里云 ACR 需要 `ALIYUN_REGISTRY`、`ALIYUN_NAMESPACE`、`ALIYUN_USERNAME` 和 `ALIYUN_PASSWORD` secrets。
- GHCR 使用内置 `GITHUB_TOKEN`（`packages: write`）。

发布地址：

- `registry.cn-guangzhou.aliyuncs.com/myskyts/flexvault:<tag>`
- `ghcr.io/lj5645/flexvault:<tag>`

一次工作流运行可按 `target` 推送到一个或两个仓库。默认的 `both` 会在一次运行中把同一份多架构镜像同时发布到阿里云 ACR 和 GHCR，镜像内容完全一致。

### 版本号规则

本地发布使用上游版本加修订序号：**`X.Y.Z.N`**。

- `X.Y.Z` 是上游 NodeWarden 版本，例如 `1.8.2`。
- `N` 为每次产生新镜像的本地修改递增：`1.8.2.1`、`1.8.2.2`……
- 上游升级到新版本时序号重置：上游 `1.8.3` 对应 `1.8.3.1`。
- `package.json`、`package-lock.json`、`shared/app-version.ts` 与 Docker 镜像标签保持一致。
- 仅文档修改不需要递增版本号。

该规则之前发布的 `1.8.3`、`1.8.4`、`1.8.5` 仍可拉取，但已废弃。

### 变更日志与发布说明

- `RELEASE_NOTES.md` 是公开的中英双语发布历史，纳入 git 并发布到 GitHub；Wiki 的[更新记录](Update-History)页面为其镜像。
- `CHANGELOG.md` 是维护者本地的详细工作日志，已被 git 忽略、不对外发布，用于记录上游合并、提交级细节、验证命令和上游已知问题。
- 每个用户可见变更都要写入 `RELEASE_NOTES.md`；每次仓库修改也要在本地 `CHANGELOG.md` 中记录日期与内容。

### 同步上游

1. `git fetch upstream && git merge upstream/main`
2. 解决冲突，保留自托管依赖和 overrides（`@libsql/client`、`dotenv`、`node-cron`、`ws`、`undici`、`uuid`）。
3. 执行 `npm ci`、类型检查、构建和上述测试组。
4. 启动自托管服务，冒烟测试注册、登录、`/api/sync`、新建文件夹和附件。
5. 更新 `CHANGELOG.md` 与 `RELEASE_NOTES.md`，递增 `N`，再触发 Docker 工作流。
