[English](#english) | [中文](#中文)

## English

FlexVault keeps the upstream Cloudflare Workers application unchanged and emulates the Workers runtime on Node.js. The same request handlers, routes, and database logic run in both environments.

### Request flow

1. `src/selfhosted/index.ts` creates a Node.js HTTP server.
2. Incoming requests are converted from `http.IncomingMessage` to a WHATWG `Request` (`src/selfhosted/http.ts`).
3. The upstream Worker entrypoint handles the request with a `SelfHostedEnv`.
4. The resulting `Response` is streamed back to the Node.js socket.

The conversion enforces upload limits and applies proxy-header policy, so the upstream code never sees untrusted forwarding headers when `TRUST_PROXY=0`.

### Cloudflare primitives and their Node.js replacements

| Cloudflare binding | Self-hosted implementation | Notes |
|---|---|---|
| D1 (`env.DB`) | `SQLiteD1Adapter` using `@libsql/client` | WAL mode, 5-second `busy_timeout`, D1-compatible `prepare`/`batch`/`dump`/`exec` |
| R2 (`env.ATTACHMENTS`) | `FileSystemR2Adapter` | Files under `STORAGE_PATH`; `put`/`get`/`delete`/`list`/`head`; path containment checks |
| Durable Object (`NOTIFICATIONS_HUB`) | `NotificationsHubServer` over `ws` | SignalR-compatible handshake, JSON and MessagePack frames, one-time connection tickets |
| Cache API (`caches.default`) | In-memory polyfill (`cache-polyfill.ts`) | Bounded to 256 entries with expiry pruning |
| `BACKUP_TRANSFER_RUNNER` | `BackupTransferRunnerStub` | Returns 409 for scheduled backup calls so callers skip silently |
| `cloudflare:workers` module | ESM loader (`cloudflare-workers-loader.mjs`) | Provides `DurableObject` and `waitUntil` shims |

### Entry points

- `src/selfhosted/index.ts` — HTTP server, routing, static assets, graceful shutdown.
- `src/selfhosted/env.ts` — configuration loading, `SelfHostedEnv` factory, asset handler, security headers.
- `src/selfhosted/database.ts` — SQLite/D1 adapter and schema bootstrap.
- `src/selfhosted/storage.ts` — filesystem/R2 adapter.
- `src/selfhosted/websocket.ts` — notification hub.
- `src/selfhosted/http.ts` — Node.js to Web Request/Response conversion.
- `src/selfhosted/cache-polyfill.ts` — Cache API shim.

### Startup sequence

1. Load configuration from the environment (`loadConfigFromEnv`), validating `JWT_SECRET`.
2. Ensure the database and attachment directories exist.
3. Open SQLite and apply schema migrations.
4. Create the notifications hub and attach it to the HTTP server.
5. Serve API routes, WebSocket upgrades, and, unless hidden, the built Web Vault.

### Shutdown

SIGINT/SIGTERM stop accepting new connections, close the WebSocket hub and database, and exit. A 10-second timeout prevents a hung shutdown from blocking a restart.

### Static assets

`FRONTEND_PATH` points at the built Web Vault. The asset handler resolves paths inside that directory, rejects traversal attempts, serves hashed assets with immutable caching, falls back to `index.html` for navigation routes, and returns 404 for missing assets.

### Scaling

The Node.js adapters are designed for a single process:

- SQLite is a local file; there is no shared database server.
- Attachments are local files.
- WebSocket connections live in process memory.

For high availability you would need to replace these adapters with network-backed services and add a pub/sub layer. That is out of scope for this fork.

---

## 中文

FlexVault 保持上游 Cloudflare Workers 应用不变，在 Node.js 上模拟 Workers 运行时。两种环境运行的是同一套请求处理器、路由和数据库逻辑。

### 请求流程

1. `src/selfhosted/index.ts` 创建 Node.js HTTP 服务器。
2. 入站请求从 `http.IncomingMessage` 转换为 WHATWG `Request`（`src/selfhosted/http.ts`）。
3. 上游 Worker 入口使用 `SelfHostedEnv` 处理请求。
4. 返回的 `Response` 以流式写回 Node.js socket。

转换层负责上传上限和代理头策略，因此 `TRUST_PROXY=0` 时上游代码不会看到不可信的转发头。

### Cloudflare 能力与 Node.js 替代实现

| Cloudflare 绑定 | 自托管实现 | 说明 |
|---|---|---|
| D1（`env.DB`） | 基于 `@libsql/client` 的 `SQLiteD1Adapter` | WAL 模式、5 秒 `busy_timeout`，兼容 D1 的 `prepare`/`batch`/`dump`/`exec` |
| R2（`env.ATTACHMENTS`） | `FileSystemR2Adapter` | 文件保存在 `STORAGE_PATH` 下，支持 `put`/`get`/`delete`/`list`/`head`，并做路径包含校验 |
| Durable Object（`NOTIFICATIONS_HUB`） | 基于 `ws` 的 `NotificationsHubServer` | 兼容 SignalR 握手，支持 JSON 和 MessagePack 帧，使用一次性连接票据 |
| Cache API（`caches.default`） | 内存 polyfill（`cache-polyfill.ts`） | 上限 256 条，并清理过期项 |
| `BACKUP_TRANSFER_RUNNER` | `BackupTransferRunnerStub` | 定时备份调用返回 409，让调用方静默跳过 |
| `cloudflare:workers` 模块 | ESM loader（`cloudflare-workers-loader.mjs`） | 提供 `DurableObject` 和 `waitUntil` shim |

### 入口文件

- `src/selfhosted/index.ts` — HTTP 服务器、路由、静态资源、优雅关闭。
- `src/selfhosted/env.ts` — 配置加载、`SelfHostedEnv` 工厂、静态资源处理、安全响应头。
- `src/selfhosted/database.ts` — SQLite/D1 适配器与表结构初始化。
- `src/selfhosted/storage.ts` — 文件系统/R2 适配器。
- `src/selfhosted/websocket.ts` — 通知中心。
- `src/selfhosted/http.ts` — Node.js 与 Web Request/Response 转换。
- `src/selfhosted/cache-polyfill.ts` — Cache API shim。

### 启动顺序

1. 从环境变量加载配置（`loadConfigFromEnv`），校验 `JWT_SECRET`。
2. 确保数据库和附件目录存在。
3. 打开 SQLite 并执行表结构迁移。
4. 创建通知中心并挂载到 HTTP 服务器。
5. 提供 API 路由、WebSocket 升级，以及（未隐藏时）构建好的 Web Vault。

### 关闭流程

收到 SIGINT/SIGTERM 后停止接受新连接，关闭 WebSocket 中心和数据库后退出。10 秒超时可避免关闭流程卡住导致无法重启。

### 静态资源

`FRONTEND_PATH` 指向构建好的 Web Vault。静态资源处理器会限制在该目录内解析路径、拒绝路径穿越、为带哈希的资源设置不可变缓存、为导航路由回退到 `index.html`，并对缺失的资源返回 404。

### 扩展性

Node.js 适配器面向单进程设计：

- SQLite 是本地文件，没有共享数据库服务。
- 附件是本地文件。
- WebSocket 连接保存在进程内存中。

如果需要高可用，需要把这些适配器替换为网络服务并增加 pub/sub 层，这不在本分支的支持范围内。
