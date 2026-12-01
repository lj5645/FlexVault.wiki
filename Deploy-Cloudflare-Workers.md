[English](#english) | [中文](#中文)

## English

This is the original upstream NodeWarden deployment mode: a Cloudflare Worker with D1 for the database and R2 (or KV) for attachments. FlexVault keeps it fully supported, and the same `src/index.ts` entrypoint runs here and on Node.js.

### Requirements

- A Cloudflare account
- A fork of this repository in your GitHub account
- Node.js and npm if you deploy from the CLI
- A custom domain is optional, but recommended because the default `*.workers.dev` hostname is unreachable on some networks

### Bindings

`wrangler.toml` declares these bindings; the Worker and Durable Object migrations are applied by `wrangler deploy`.

| Binding | Service | Purpose |
|---|---|---|
| `DB` | D1 database | All vault data |
| `ATTACHMENTS` | R2 bucket | Attachments and Send files |
| `ATTACHMENTS_KV` | KV namespace (optional) | Attachment storage without R2 |
| `NOTIFICATIONS_HUB` | Durable Object | WebSocket notifications |
| `BACKUP_TRANSFER_RUNNER` | Durable Object | Scheduled backup transfers |
| `ASSETS` | Static assets | Built Web Vault in `./dist` |

There is also a cron trigger (`*/5 * * * *`) for scheduled work. The Worker initializes the D1 schema on first request, so no manual SQL upload is required in the normal flow.

### Deploy from the Cloudflare dashboard

1. Fork the repository to your GitHub account. If Cloudflare cannot find the fork, rename it so it differs from the upstream project name and try again.
2. Open **Workers & Pages → Create → Continue with GitHub** and select your fork.
3. Set the build command to `npm run build` and the deploy command to `npm run deploy`.
   - For KV storage instead of R2, use `npm run deploy:kv`.
4. Deploy and open the generated Workers URL.
5. Add `JWT_SECRET` under **Workers → Settings → Variables and Secrets** as a **Secret** (runtime, not build-time). Use a random value of at least 32 characters.
6. Optionally add a custom domain under the Worker's settings.

If the deploy step reports a missing D1 database ID or R2 bucket, create them and update the binding:

```bash
npx wrangler d1 create nodewarden-db
npx wrangler r2 bucket create nodewarden-attachments
```

Add the returned `database_id` to the `[[d1_databases]]` block in `wrangler.toml`, then redeploy.

### Deploy from the CLI

```bash
git clone https://github.com/lj5645/FlexVault.git
cd FlexVault

npm install
npx wrangler login

# Default: R2 storage
npm run deploy

# Optional: KV storage
npm run deploy:kv
```

`npm run deploy:kv` uses `wrangler.kv.toml` and creates the KV namespace if needed.

### Secrets and variables

| Name | Where | Notes |
|---|---|---|
| `JWT_SECRET` | Worker secret | Required; 32+ random characters; never commit it |
| `HIDE_WEB_VAULT` | Worker variable | `1` serves the API only |
| `WEBAUTHN_RP_ID` | Worker variable | Public hostname for passkeys |
| `WEBAUTHN_ALLOWED_ORIGINS` | Worker variable | Comma-separated origins |
| `ADMIN_EMAILS` | Worker variable | Optional administrator allowlist, depending on upstream configuration |

Do not put `JWT_SECRET` in build variables: build variables are not available to the Worker at runtime.

### R2 vs KV

| Storage | Card required | Max single attachment / Send file | Free tier |
|---|---|---|---|
| R2 | Yes | 100 MB (soft limit, adjustable) | 10 GB |
| KV | No | 25 MiB (Cloudflare limit) | 1 GB |

### Update

- **Dashboard flow:** sync your fork on GitHub (**Sync fork → Update branch**) and redeploy from Cloudflare.
- **CLI flow:** `git pull`, then `npm run deploy` again.

D1 data, R2 objects, and secrets persist across deployments. Deleting the Worker does not delete them; to start from scratch, delete the D1 database and the R2/KV namespace as well.

### Local development

```bash
npm run dev        # R2 mode
npm run dev:kv     # KV mode
```

Wrangler runs the Worker locally with local bindings.

### Notes

- The Worker never reads local files; all state lives in Cloudflare services.
- Custom domains need the DNS record and certificate handled by Cloudflare.
- If the page reports a missing `JWT_SECRET`, confirm the secret is configured on the Worker itself, not only in the build environment.
- For the Node.js equivalent, see [Node.js deployment](Deploy-Nodejs); for containers, see [Docker deployment](Deploy-Docker).

---

## 中文

这是原始的上游 NodeWarden 部署方式：Cloudflare Worker 使用 D1 作为数据库、R2（或 KV）保存附件。FlexVault 完整保留该模式，`src/index.ts` 入口在 Workers 和 Node.js 上运行的是同一套代码。

### 环境要求

- Cloudflare 账号
- 自己 GitHub 账号下的本仓库 fork
- 使用 CLI 部署时需要 Node.js 和 npm
- 自定义域名可选，但建议配置：默认 `*.workers.dev` 域名在部分网络下无法访问

### 绑定

`wrangler.toml` 声明了以下绑定；Worker 与 Durable Object 迁移由 `wrangler deploy` 执行。

| 绑定 | 服务 | 用途 |
|---|---|---|
| `DB` | D1 数据库 | 全部密码库数据 |
| `ATTACHMENTS` | R2 存储桶 | 附件和 Send 文件 |
| `ATTACHMENTS_KV` | KV 命名空间（可选） | 不使用 R2 时的附件存储 |
| `NOTIFICATIONS_HUB` | Durable Object | WebSocket 通知 |
| `BACKUP_TRANSFER_RUNNER` | Durable Object | 定时备份传输 |
| `ASSETS` | 静态资源 | `./dist` 中构建好的 Web Vault |

此外还有一个 cron 触发器（`*/5 * * * *`）用于定时任务。Worker 会在首次请求时初始化 D1 表结构，正常流程不需要手动上传 SQL。

### 通过 Cloudflare 控制台部署

1. 把仓库 fork 到自己的 GitHub 账号。如果 Cloudflare 找不到该 fork，请修改仓库名使其与上游项目不同后重试。
2. 打开 **Workers & Pages → Create → Continue with GitHub**，选择你的 fork。
3. 构建命令填 `npm run build`，部署命令填 `npm run deploy`。
   - 如果使用 KV 而不是 R2，部署命令改为 `npm run deploy:kv`。
4. 部署完成后打开生成的 Workers 地址。
5. 在 **Workers → Settings → Variables and Secrets** 中添加 `JWT_SECRET`，类型选择 **Secret**（运行时，不是构建时）。使用至少 32 个字符的随机值。
6. 可选：在 Worker 设置中绑定自定义域名。

如果部署时提示缺少 D1 database ID 或 R2 存储桶，请先创建并更新绑定：

```bash
npx wrangler d1 create nodewarden-db
npx wrangler r2 bucket create nodewarden-attachments
```

把返回的 `database_id` 写入 `wrangler.toml` 的 `[[d1_databases]]` 块，然后重新部署。

### 通过 CLI 部署

```bash
git clone https://github.com/lj5645/FlexVault.git
cd FlexVault

npm install
npx wrangler login

# 默认：R2 存储
npm run deploy

# 可选：KV 存储
npm run deploy:kv
```

`npm run deploy:kv` 会使用 `wrangler.kv.toml`，并在需要时创建 KV 命名空间。

### 密钥与变量

| 名称 | 位置 | 说明 |
|---|---|---|
| `JWT_SECRET` | Worker secret | 必填；32 个以上随机字符；不要提交到仓库 |
| `HIDE_WEB_VAULT` | Worker 变量 | `1` 表示仅提供 API |
| `WEBAUTHN_RP_ID` | Worker 变量 | 通行密钥使用的公网域名 |
| `WEBAUTHN_ALLOWED_ORIGINS` | Worker 变量 | 逗号分隔的允许来源 |
| `ADMIN_EMAILS` | Worker 变量 | 可选的管理员邮箱白名单，具体以上游配置为准 |

不要把 `JWT_SECRET` 放在构建变量中：构建变量在 Worker 运行时不可用。

### R2 与 KV 对比

| 存储 | 是否需要绑卡 | 单个附件 / Send 文件上限 | 免费额度 |
|---|---|---|---|
| R2 | 是 | 100 MB（软限制，可调整） | 10 GB |
| KV | 否 | 25 MiB（Cloudflare 限制） | 1 GB |

### 更新

- **控制台流程：** 在 GitHub 上同步 fork（**Sync fork → Update branch**），然后在 Cloudflare 重新部署。
- **CLI 流程：** `git pull` 后再次执行 `npm run deploy`。

D1 数据、R2 对象和密钥会在多次部署之间保留。删除 Worker 不会删除这些数据；如需完全从头开始，还要删除对应的 D1 数据库和 R2/KV 命名空间。

### 本地开发

```bash
npm run dev        # R2 模式
npm run dev:kv     # KV 模式
```

Wrangler 会使用本地绑定在本地运行 Worker。

### 说明

- Worker 不读取本地文件，所有状态都存放在 Cloudflare 服务中。
- 自定义域名需要由 Cloudflare 管理 DNS 记录和证书。
- 如果页面提示缺少 `JWT_SECRET`，确认密钥配置在 Worker 本身，而不只是构建环境。
- Node.js 对应方式见[Node.js 部署](Deploy-Nodejs)，容器方式见[Docker 部署](Deploy-Docker)。
