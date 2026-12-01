[English](#english) | [中文](#中文)

## English

### Client compatibility

FlexVault implements the Bitwarden server API, so official clients can sign in, sync, and edit the vault:

- Windows, Linux, and macOS desktop apps
- iOS and Android apps
- Chrome, Firefox, and Edge browser extensions
- Bitwarden CLI
- The bundled Web Vault (PWA, installable and usable offline)

### Vault features

- Logins, cards, identities, secure notes, SSH keys, bank accounts, driver's licenses, and passports
- Nested folders using Bitwarden's slash-separated naming
- Favorites, archive, trash, bulk actions, and duplicate detection with multiple comparison modes
- TOTP codes with QR upload and camera scanning; Steam-style codes are recognized
- Password generator: passwords, passphrases, PINs, usernames, email aliases, and Ed25519/RSA SSH keys
- Password security report: weak, reused, exposed, and missing-2FA passwords
- Import and export: Bitwarden JSON, encrypted JSON, CSV, and ZIP with attachments
- Send: text and file sharing with optional password, expiry, and access limits
- Attachment upload/download with per-request size limits
- Device management, login notifications, and session revocation

### Authentication and security features

- Master password with client-side encryption; the server stores ciphertext only
- PBKDF2 and Argon2 KDF settings; server-side password verifiers with random salts
- TOTP, email, YubiKey OTP, and passkey-based two-step login
- Passkeys/WebAuthn for login, unlock, and two-step verification
- Personal API keys that can be viewed and rotated after master-password verification
- Per-request security stamps so sign-out and password changes revoke sessions immediately
- Rate limiting on login attempts with temporary lockout

### Operations

- Real-time sync over WebSocket using SignalR JSON or MessagePack
- Scheduled WebDAV / S3 backups (including Backblaze B2, Cloudflare R2, and Tigris presets)
- Full-instance backup and restore, including trusted 2FA device tokens
- Invite-code registration and multi-user support
- Equivalent-domain rules and global domain exclusions
- Optional `HIDE_WEB_VAULT=1` to expose the API only

### Tested clients

Windows desktop, Linux desktop, iOS, Android, Chrome, Firefox, Edge, and the Web Vault.

### Known limitations

- The self-hosted notification hub keeps WebSocket connections in process memory; run a single replica or enable sticky sessions.
- Horizontal scaling requires an external pub/sub adapter and is not supported out of the box.
- The Bitwarden mobile push relay is optional; in offline networks the server backs off for five minutes after relay failures.
- `npm run test:folder-tree` points at a test file that upstream has not published; it is not part of CI.

---

## 中文

### 客户端兼容性

FlexVault 实现了 Bitwarden 服务端 API，官方客户端可以登录、同步和编辑密码库：

- Windows、Linux、macOS 桌面端
- iOS、Android 移动端
- Chrome、Firefox、Edge 浏览器扩展
- Bitwarden CLI
- 内置 Web Vault（PWA，可安装并支持离线使用）

### 密码库功能

- 登录、银行卡、身份、安全笔记、SSH 密钥、银行账户、驾驶证和护照
- 使用 Bitwarden 斜杠命名规则的嵌套文件夹
- 收藏、归档、回收站、批量操作，以及多种比对模式的重复项检测
- TOTP 验证码，支持二维码上传和摄像头扫描，可识别 Steam 风格验证码
- 密码生成器：密码、口令短语、PIN、用户名、邮箱别名，以及 Ed25519/RSA SSH 密钥
- 密码安全报告：弱密码、重复密码、已泄露密码和缺少 2FA 的密码
- 导入导出：Bitwarden JSON、加密 JSON、CSV，以及带附件的 ZIP
- Send：文本和文件分享，可设置密码、过期时间和访问次数
- 附件上传下载，并带单请求大小限制
- 设备管理、登录通知和会话吊销

### 认证与安全功能

- 主密码配合客户端加密，服务端只保存密文
- 支持 PBKDF2 和 Argon2 KDF；服务端密码校验数据使用随机盐
- TOTP、邮箱、YubiKey OTP 和通行密钥两步登录
- 通行密钥/WebAuthn 用于登录、解锁和两步验证
- 个人 API Key，可在验证主密码后查看和轮换
- 每个请求校验 security stamp，登出和改密会立即吊销会话
- 登录失败限流，超限后临时锁定

### 运维能力

- 通过 WebSocket 实时同步，支持 SignalR JSON 和 MessagePack
- WebDAV / S3 定时备份（内置 Backblaze B2、Cloudflare R2 和 Tigris 预设）
- 完整实例备份与恢复，包含可信二步验证设备令牌
- 邀请码注册与多用户支持
- 等效域名规则与全局域名排除
- 可选 `HIDE_WEB_VAULT=1`，仅提供 API

### 已测试客户端

Windows 桌面端、Linux 桌面端、iOS、Android、Chrome、Firefox、Edge 和 Web Vault。

### 已知限制

- 自托管通知中心把 WebSocket 连接保存在进程内存中，请保持单副本运行或启用会话粘滞。
- 水平扩展需要外部 pub/sub 适配器，当前版本不内置。
- Bitwarden 移动端推送中继是可选项；离线网络中中继失败后服务端会退避五分钟。
- `npm run test:folder-tree` 指向上游尚未提交的测试文件，不属于 CI 流程。
