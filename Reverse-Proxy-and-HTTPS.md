[English](#english) | [中文](#中文)

## English

### Why HTTPS is required

The Web Vault performs all vault encryption in the browser with `crypto.subtle`. Browsers expose that API only in a secure context, which means HTTPS or `localhost`. Serving the vault over plain HTTP to another machine produces a broken UI or registration errors.

Terminate TLS at a reverse proxy and forward to the FlexVault container or Node.js process. FlexVault can also terminate TLS itself with `TLS_CERT_PATH` and `TLS_KEY_PATH`: this is disabled by default, starts only when both variables are set, and refuses to start with a readable error when the files are missing, invalid, mismatched, or protected by the wrong passphrase. See [Configuration](Configuration#native-https) for setup and the startup error table. The rest of this page covers proxy termination.

### nginx

```nginx
server {
  listen 443 ssl;
  server_name vault.example.com;

  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;

    # Required for Bitwarden SignalR notifications.
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 3600s;

    # Keep this in sync with MAX_UPLOAD_BYTES.
    client_max_body_size 100m;
  }
}
```

### Caddy

```caddyfile
vault.example.com {
  reverse_proxy 127.0.0.1:3000 {
    header_up X-Real-IP {remote_host}
    transport http {
      read_timeout 1h
    }
  }
}
```

Caddy handles certificates and WebSocket upgrades automatically, and sets `X-Forwarded-*` itself.

### `TRUST_PROXY`

Set `TRUST_PROXY=1` only when a proxy you control is in front of FlexVault. The proxy must **overwrite** `X-Forwarded-Proto`, `X-Forwarded-Host`, `X-Real-IP`, and `X-Forwarded-For` on every request.

- With `TRUST_PROXY=0`, FlexVault ignores those headers and uses the socket address, preventing clients from spoofing their IP to bypass rate limits.
- With `TRUST_PROXY=1` and a proxy that forwards client-supplied values, a client can claim any IP and origin. The server prints a startup warning as a reminder.

FlexVault also uses the forwarded protocol for HSTS: `Strict-Transport-Security: max-age=31536000` is emitted only when the request is HTTPS.

### WebSocket notifications

The Bitwarden clients open a WebSocket to `/notifications/hub`. The proxy must forward the `Upgrade` and `Connection` headers and allow long-lived connections. Without this, the Web Vault still loads but cross-device sync falls back to periodic refresh.

The self-hosted hub keeps connections in process memory:

- Run one replica.
- If multiple replicas are unavoidable, enable sticky sessions at the load balancer.
- Horizontal scaling requires an external pub/sub adapter and is not supported out of the box.

### Upload size

Two limits must match:

1. `MAX_UPLOAD_BYTES` (server side, default 100 MB).
2. The proxy body limit, for example nginx `client_max_body_size 100m`.

If the proxy limit is lower, uploads fail at the proxy before FlexVault sees them. If it is higher, FlexVault still rejects oversized bodies with `413`.

### Reverse proxy checklist

1. TLS certificate valid for the public hostname.
2. `Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host` set by the proxy, not passed through from the client.
3. WebSocket upgrade headers enabled, with a long read timeout.
4. Request body limit aligned with `MAX_UPLOAD_BYTES`.
5. `TRUST_PROXY=1` only for this proxy topology.
6. `WEBAUTHN_RP_ID` and `WEBAUTHN_ALLOWED_ORIGINS` set to the public hostname and origin.

---

## 中文

### 为什么必须使用 HTTPS

Web Vault 的所有密码库加密都在浏览器中通过 `crypto.subtle` 完成。浏览器只在安全上下文中提供该 API，即 HTTPS 或 `localhost`。通过普通 HTTP 从其他机器访问会导致界面异常或注册报错。

请由反向代理终止 TLS，再转发到 FlexVault 容器或 Node.js 进程。FlexVault 也可以使用 `TLS_CERT_PATH` 和 `TLS_KEY_PATH` 自行终止 TLS：该功能默认关闭，必须同时设置两个变量才会启用；文件缺失、非法、不匹配或口令错误时会拒绝启动并给出可读提示。配置方法与启动错误对照表见[配置](Configuration#native-https)。本页其余部分介绍反向代理方式。

### nginx

```nginx
server {
  listen 443 ssl;
  server_name vault.example.com;

  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;

    # Bitwarden SignalR 通知需要 WebSocket 升级
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 3600s;

    # 与 MAX_UPLOAD_BYTES 保持一致
    client_max_body_size 100m;
  }
}
```

### Caddy

```caddyfile
vault.example.com {
  reverse_proxy 127.0.0.1:3000 {
    header_up X-Real-IP {remote_host}
    transport http {
      read_timeout 1h
    }
  }
}
```

Caddy 会自动处理证书和 WebSocket 升级，并自行设置 `X-Forwarded-*`。

### `TRUST_PROXY`

仅当 FlexVault 前方是你控制的反向代理时才设置 `TRUST_PROXY=1`。代理必须在每个请求上**覆盖** `X-Forwarded-Proto`、`X-Forwarded-Host`、`X-Real-IP` 和 `X-Forwarded-For`。

- `TRUST_PROXY=0` 时，FlexVault 忽略这些头并使用 socket 地址，防止客户端伪造 IP 绕过限流。
- `TRUST_PROXY=1` 且代理透传客户端提供的值时，客户端可以声称任意 IP 和来源。服务启动时会打印警告提醒。

FlexVault 还用转发协议判断是否下发 HSTS：只有请求为 HTTPS 时才返回 `Strict-Transport-Security: max-age=31536000`。

### WebSocket 通知

Bitwarden 客户端会连接 `/notifications/hub`。代理必须转发 `Upgrade` 和 `Connection` 头，并允许长连接。否则 Web Vault 仍能打开，但跨设备同步会退化为定时刷新。

自托管通知中心把连接保存在进程内存中：

- 保持单副本运行。
- 如果必须多副本，请在负载均衡器上启用会话粘滞。
- 水平扩展需要外部 pub/sub 适配器，当前版本不内置。

### 上传大小

两处限制必须匹配：

1. `MAX_UPLOAD_BYTES`（服务端，默认 100 MB）。
2. 代理的请求体上限，例如 nginx 的 `client_max_body_size 100m`。

代理上限偏低时，上传在代理层就失败，FlexVault 收不到请求；上限偏高时，FlexVault 仍会以 `413` 拒绝超大请求体。

### 反向代理检查清单

1. 公网域名对应的有效 TLS 证书。
2. `Host`、`X-Real-IP`、`X-Forwarded-For`、`X-Forwarded-Proto`、`X-Forwarded-Host` 由代理设置，而不是透传客户端值。
3. 启用 WebSocket 升级头，并设置较长的读取超时。
4. 请求体上限与 `MAX_UPLOAD_BYTES` 对齐。
5. 仅在上述代理拓扑下设置 `TRUST_PROXY=1`。
6. `WEBAUTHN_RP_ID` 和 `WEBAUTHN_ALLOWED_ORIGINS` 设置为公网域名和来源。
