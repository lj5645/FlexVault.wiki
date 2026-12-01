[English](#english) | [中文](#中文)

## English

This page covers day-to-day use: creating the first account, inviting users, connecting official Bitwarden clients, and using the main vault features.

### First sign-in

1. Open your deployment URL over HTTPS (or `http://localhost:3000`).
2. Create the first account. The first registered user becomes the administrator and does not need an invite code.
3. Add an invite code for each additional user in the admin section. Invite links look like `https://your-domain/?invite=<code>`.

Registration requires a same-origin request. If you get `403`, make sure the browser URL and the reverse proxy `Host` match; see [FAQ](FAQ).

### Connect official clients

Set the server URL to the base URL of your deployment (no `/api` suffix, no trailing slash):

- **Desktop:** Settings → About → Server URL, or choose self-hosted during sign-in.
- **Mobile:** region selector → Self-hosted → enter the server URL.
- **Browser extension:** Settings → Server → Self-hosted environment.
- **CLI:** `bw config server https://vault.example.com`, then `bw login`.

After changing the server URL, sign in again so the client syncs from your server.

### Web Vault basics

- **Items:** logins, cards, identities, secure notes, SSH keys, bank accounts, driver's licenses, and passports.
- **Folders:** create top-level folders and subfolders from the sidebar; nested names use Bitwarden's slash-separated format.
- **Views:** favorites, archive, trash, duplicates, and type filters.
- **TOTP:** add a TOTP secret or upload a QR code; codes refresh in the item list.
- **Attachments:** upload files to an item (subject to `MAX_UPLOAD_BYTES` and the proxy limit).
- **Send:** share text or files with an optional password, expiry time, and access limit.
- **Generator:** create passwords, passphrases, PINs, usernames, email aliases, and SSH keys.
- **Security report:** find weak, reused, exposed, and missing-2FA passwords.
- **Import/export:** Bitwarden JSON, encrypted JSON, CSV, and ZIP with attachments.

### Two-step login and passkeys

- Enable TOTP, email, YubiKey OTP, or passkey-based two-step login in account settings.
- Passkeys/WebAuthn can also unlock the Web Vault. Set `WEBAUTHN_RP_ID` and `WEBAUTHN_ALLOWED_ORIGINS` for your public hostname.
- Review and revoke devices under the device management section. Signing out or changing the password revokes existing sessions.

### Users and administration

- The first account is the administrator.
- Create, list, and delete invite codes in the admin area.
- Scheduled backups to WebDAV or S3-compatible storage are configured in the backup center.
- Audit and security settings are available to administrators.

### Backups

- **Self-hosted:** back up the `data/` directory (SQLite database and attachments) together with `.env`. The backup center can also upload full-instance backups to WebDAV or S3 on a schedule; set `BACKUP_ALLOW_PRIVATE_HOSTS=1` only when the destination is on your LAN.
- **Cloudflare Workers:** back up the D1 database and R2/KV data.
- **In-app:** configure a WebDAV or S3 destination and a schedule in the backup center, and test a restore.

### PWA and offline use

The Web Vault is installable as a PWA. After an upgrade, close all tabs or clear the site cache if the old interface persists; `index.html` and the service worker are served with `no-cache`.

### Security reminders

1. Use a strong master password and enable two-step login.
2. Always use HTTPS outside `localhost`.
3. Keep `JWT_SECRET` stable and private; changing it signs everyone out.
4. Do not enable `ALLOW_LEGACY_WS_QUERY_TOKEN` unless an old client forces you to.
5. Test your backups.

See [Security](Security) for the full hardening checklist.

---

## 中文

本页说明日常使用：创建第一个账号、邀请用户、连接官方 Bitwarden 客户端，以及主要密码库功能。

### 首次登录

1. 通过 HTTPS（或 `http://localhost:3000`）打开部署地址。
2. 创建第一个账号。首个注册用户成为管理员，不需要邀请码。
3. 在管理区域为其他用户创建邀请码。邀请链接形如 `https://你的域名/?invite=<code>`。

注册要求同源请求。如果返回 `403`，请确认浏览器地址与反向代理的 `Host` 一致；参见[常见问题](FAQ)。

### 连接官方客户端

把服务器地址设置为部署的基础 URL（不要带 `/api` 后缀，也不要带末尾斜杠）：

- **桌面端：** Settings → About → Server URL，或在登录时选择自托管。
- **移动端：** 区域选择 → Self-hosted → 填写服务器地址。
- **浏览器扩展：** Settings → Server → Self-hosted environment。
- **CLI：** `bw config server https://vault.example.com`，然后 `bw login`。

修改服务器地址后请重新登录，让客户端从你的服务器同步。

### Web Vault 基础操作

- **条目：** 登录、银行卡、身份、安全笔记、SSH 密钥、银行账户、驾驶证和护照。
- **文件夹：** 在侧栏创建顶层文件夹和子文件夹；嵌套名称使用 Bitwarden 的斜杠分隔格式。
- **视图：** 收藏、归档、回收站、重复项和类型筛选。
- **TOTP：** 添加 TOTP 密钥或上传二维码，验证码会在条目列表中刷新。
- **附件：** 给条目上传文件（受 `MAX_UPLOAD_BYTES` 和代理上限约束）。
- **Send：** 分享文本或文件，可设置密码、过期时间和访问次数。
- **生成器：** 创建密码、口令短语、PIN、用户名、邮箱别名和 SSH 密钥。
- **安全报告：** 查找弱密码、重复密码、已泄露密码和缺少 2FA 的密码。
- **导入导出：** Bitwarden JSON、加密 JSON、CSV，以及带附件的 ZIP。

### 两步登录与通行密钥

- 在账户设置中启用 TOTP、邮箱、YubiKey OTP 或通行密钥两步登录。
- 通行密钥/WebAuthn 也可以解锁 Web Vault。请为公网域名设置 `WEBAUTHN_RP_ID` 和 `WEBAUTHN_ALLOWED_ORIGINS`。
- 在设备管理中查看和吊销设备。登出或修改密码会立即吊销现有会话。

### 用户与管理

- 第一个账号是管理员。
- 在管理区域创建、查看和删除邀请码。
- 在备份中心配置 WebDAV 或 S3 兼容存储的定时备份。
- 管理员可以查看审计和安全设置。

### 备份

- **自托管：** 备份 `data/` 目录（SQLite 数据库和附件）以及 `.env`。备份中心也可以按计划把完整实例备份上传到 WebDAV 或 S3；仅在备份目标是局域网地址时才设置 `BACKUP_ALLOW_PRIVATE_HOSTS=1`。
- **Cloudflare Workers：** 备份 D1 数据库和 R2/KV 数据。
- **应用内：** 在备份中心配置 WebDAV 或 S3 目标和计划，并验证一次恢复。

### PWA 与离线使用

Web Vault 可作为 PWA 安装。升级后如果仍显示旧界面，请关闭所有标签页或清除站点缓存；`index.html` 和 Service Worker 使用 `no-cache`。

### 安全提醒

1. 使用强主密码并启用两步登录。
2. 除 `localhost` 外始终使用 HTTPS。
3. 保持 `JWT_SECRET` 稳定且保密；修改后所有人都会退出登录。
4. 除非旧客户端无法升级，不要启用 `ALLOW_LEGACY_WS_QUERY_TOKEN`。
5. 定期验证备份。

完整加固清单见[安全](Security)。
