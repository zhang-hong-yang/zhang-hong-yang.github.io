---
title: 一台 VPS 如何让多个服务共用 443 端口：TLS SNI 与四层分流
description: 用泛域名解决应用子路径下的资源加载问题，再用 Nginx stream 按 SNI 分流，让 HTTPS 网站和 3x-ui 管理的 Xray VLESS 入站共用公网 TCP 443。
date: 2026-12-13 00:00:00 +0800
categories: [教程, Linux]
tags: [Nginx, TLS, SNI, VPS, 反向代理, Xray, 3x-ui, VLESS]
---

把第一个应用挂在 `example.com/app/notes/` 下时，首页正常。再接一个相册，首页也能打开，页面却是空白的。打开浏览器开发者工具，在 Network 里看到一个关键请求：

```text
GET /app/photos/       200
GET /assets/main.js    404
```

相册返回的 HTML 里写着 `<script src="/assets/main.js"></script>`。开头的斜杠让浏览器从站点根目录请求脚本。这个请求根本没进 `location /app/photos/`，调整里面的 `proxy_pass` 也就无济于事。

可以给相册单独配一个域名。等到第二个应用也要独占 `/assets/`、`/api/` 或 `/login` 时，更省事的做法是提前留出一组子域名。

## 一、用泛域名保留每个应用的根路径

假设 VPS 的公网 IP 是 `192.0.2.10`。在 `example.com` 的 DNS 控制台添加一条 A 记录，主机名填 `*.apps`，记录值填 VPS 的公网 IP。先用纯 DNS 解析验证直连。

| 应用 | 旧入口 | 新入口 | 脚本请求落点 |
| --- | --- | --- | --- |
| 笔记 | `/app/notes/` | `https://notes.apps.example.com/` | `notes.apps.example.com/assets/main.js` |
| 相册 | `/app/photos/` | `https://photos.apps.example.com/` | `photos.apps.example.com/assets/main.js` |

两边都能用 `/assets/`，浏览器会带上各自的主机名。以后增加应用，通常只需要加站点配置，无须逐个添加 DNS 记录或注册新域名。

这里需要分别处理三件事：

- **DNS** 把子域名解析到 VPS。已有同名记录时先检查实际解析结果。
- **证书** 用 DNS-01 验证申请 `*.apps.example.com`。这张证书覆盖上表两个名字，不覆盖 `apps.example.com` 或 `a.b.apps.example.com`。签发过程见 [内网泛域名证书的申请与续期]({% post_url 2026-12-12-homelab-03-wildcard-tls %})。
- **路由** 显式列出允许访问的服务。即使任意子域名都能解析，也只把配置过的名字交给后端。

迁移时还要把应用的公开 URL 改到新域名，移除原来的路径前缀，更新 OAuth 回调地址。先验证登录、刷新子页面和上传，再切换旧入口。旧域名下的登录 Cookie 通常不会随迁移带过去。

## 二、什么时候需要四层分流

如果两个应用都提供普通 HTTP 服务，让 Nginx 在公网 443 统一处理 HTTPS，写两个不同 `server_name` 的站点就够了。可以直接参考 [一台 Nginx 反代十个家庭服务]({% post_url 2026-12-12-homelab-04-nginx-services %})。

再加一个条件：相册已经有自己的 HTTPS 网关，由它管理证书和 TLS 握手。笔记仍然由本机 Nginx 提供 HTTPS。两个入口都想用公网 443，又都要自己处理 TLS，这时可以在前面加一层 `stream`。

```text
浏览器 ── TCP 443 ── Nginx stream
                       ├─ notes.apps.example.com  → 127.0.0.1:8443 → HTTP 127.0.0.1:3000
                       ├─ photos.apps.example.com → 127.0.0.1:9443 → 相册 HTTPS 网关
                       └─ 其他或无 SNI             → 127.0.0.1:8444 → 拒绝握手
```

客户端发起 TLS 握手时，通常会在 ClientHello 中带上目标主机名，这个扩展叫 SNI。Nginx 的 [ssl_preread 模块](https://nginx.org/en/docs/stream/ngx_stream_ssl_preread_module.html) 可以预读这个名字，再转发原始字节流。客户端最终看到的是后端出示的证书。

这一步还看不到 HTTP 的 `Host`、路径或 Cookie，所以无法按 `/app/notes/` 分流。路由决定对整条 TCP 连接生效。客户端没有发送可读的目标 SNI 时，也不能依赖这张表识别真实站点。

## 三、先准备两个 HTTPS 后端

以下以 Debian 系的 Nginx 为例。先检查模块和端口占用：

```bash
sudo apt install nginx libnginx-mod-stream
nginx -V 2>&1 | tr ' ' '\n' | grep stream
sudo ss -lntp | grep -E ':(443|8443|8444|9443|3000)\b'
```

编译参数中应包含 `--with-stream_ssl_preread_module`。动态模块还需要实际加载，Debian 软件包通常会在 `/etc/nginx/modules-enabled/` 下启用它。后面的 `nginx -t` 可以检查指令是否可用。

假设笔记服务已监听 `127.0.0.1:3000`。在 `http {}` 包含的 `/etc/nginx/conf.d/notes.conf` 中配置：

```nginx
server {
    listen 127.0.0.1:8443 ssl default_server;
    listen 127.0.0.1:8444 ssl default_server;
    ssl_reject_handshake on;
}

server {
    listen 127.0.0.1:8443 ssl;
    server_name notes.apps.example.com;

    ssl_certificate     /etc/nginx/tls/apps/fullchain.pem;
    ssl_certificate_key /etc/nginx/tls/apps/privkey.pem;

    if ($host != notes.apps.example.com) { return 421; }

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

把证书路径换成实际文件。默认站点用 [ssl_reject_handshake](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_reject_handshake) 拒绝未知名字，需要 Nginx 1.19.4 或更高版本。笔记站点额外检查 HTTP 主机名，避免把发往其他域名的请求交给笔记应用。

相册网关应监听 `127.0.0.1:9443`，并出示覆盖 `photos.apps.example.com` 的证书。它可以独立申请单域名证书，避免多个服务共享泛域名私钥。两个后端都要能直接完成 TLS 握手。把加密流量转到纯 HTTP 的 3000 端口会导致握手失败。

## 四、把公网 TCP 443 交给 stream

在 `/etc/nginx/nginx.conf` 顶层添加以下配置。`stream {}` 与 `http {}` 同级。已经有 `stream {}` 时，把里面的指令合并进去。

```nginx
stream {
    map $ssl_preread_server_name $tls_backend {
        notes.apps.example.com   127.0.0.1:8443;
        photos.apps.example.com  127.0.0.1:9443;
        default                  127.0.0.1:8444;
    }

    log_format tls_route '$remote_addr sni=$ssl_preread_server_name '
                         'upstream=$upstream_addr status=$status';
    access_log /var/log/nginx/tls-route.log tls_route;

    server {
        listen 443;
        ssl_preread on;
        proxy_connect_timeout 5s;
        proxy_timeout 1h;
        proxy_pass $tls_backend;
    }
}
```

公网入口写 `listen 443`，这里不加 `ssl`。原有 `http` 站点中的公网 `listen 443 ssl` 要迁到内部端口，逐一补齐映射后再切换。若发布了 AAAA 记录，还要配置 IPv6 监听 `listen [::]:443` 并验证 IPv6 路径。这套配置只处理 TCP，HTTP/3 使用的 UDP 443 需要单独规划。

```bash
sudo nginx -t && sudo systemctl reload nginx
sudo ss -lntp | grep -E ':(443|8443|8444|9443)\b'
```

注意日志中的客户端地址。`stream` 重新建立了到后端的连接，上面的笔记站点看到的 `$remote_addr` 是回环地址。需要按访客 IP 限流或审计时，可以先查看入口日志。若要向后端传递真实地址，需要发送端和接收端配套启用 [PROXY protocol](https://nginx.org/en/docs/stream/ngx_stream_proxy_module.html#proxy_protocol)，并限制可信来源。只在入口开启会让不支持该协议的后端握手失败。

## 五、绕过 DNS 逐个验证

将示例 IP 和域名替换为自己的值。`--resolve` 只改变连接地址，URL 里的域名仍用于 SNI、证书校验和 HTTP 请求。

```bash
curl -v --resolve notes.apps.example.com:443:192.0.2.10 https://notes.apps.example.com/
curl -v --resolve photos.apps.example.com:443:192.0.2.10 https://photos.apps.example.com/
openssl s_client -connect 192.0.2.10:443 -servername unknown.apps.example.com </dev/null
sudo tail -n 20 /var/log/nginx/tls-route.log
```

前两次请求应分别进入 8443 和 9443，第三次应在握手阶段被拒绝。两个站点如果用了同一张泛域名证书，只看证书无法确定流量走对了。还要核对入口日志里的 `upstream`、响应内容和浏览器中的资源请求。

| 现象 | 优先检查 |
| --- | --- |
| `stream` 指令位置错误 | 配置是否被包含进了 `http {}` |
| 两个域名都进了默认后端 | 入口日志中的 SNI 与映射表是否一致，CDN 是否改写了回源名 |
| 已选对后端，TLS 握手仍失败 | 直接在 VPS 上用 `openssl s_client -connect 127.0.0.1:9443 -servername photos.apps.example.com` 检查网关 |
| 首页正常，脚本仍然 404 | 查看 HTML 中是否还保留旧的 `/app/photos/` 构建前缀 |

## 六、让 Xray 的 VLESS 入站和网站共用 443

在 [3x-ui](https://github.com/MHSanaei/3x-ui) 里新增入站时，最容易混淆的是两个端口。客户端连接 VPS 的 **公网 443**，Xray 只监听 **本机内部端口**。公网 443 始终由 Nginx stream 监听。3x-ui 负责管理入站，客户端的 VLESS 流量由 Xray 处理，无须经过面板登录页。

下面给同一台 VPS 增加两种接入方式，按需选一种即可。假设 Nginx 和 Xray 都运行在宿主机网络中。

```text
公网 TCP 443 → Nginx stream 预读 SNI
  ├─ notes.apps.example.com  → 8443  Nginx HTTPS → 笔记服务
  ├─ photos.apps.example.com → 9443  相册 HTTPS 网关
  ├─ node.apps.example.com   → 10443 Xray 处理 TLS → VLESS
  └─ ws.apps.example.com     → 8443  Nginx 处理 TLS → /vless-ws → 10080 Xray

管理电脑 → SSH 本地端口转发 → 3x-ui 管理面板
```

先把下面两行按需加到第四节已有的 `map` 中，保留原来的站点和 `default` 规则。整个 `stream` 仍然只有一个公网监听。

```nginx
node.apps.example.com  127.0.0.1:10443;
ws.apps.example.com    127.0.0.1:8443;
```

### 方案 A：VLESS + TCP + TLS，由 Xray 完成握手

在 3x-ui 的「入站列表」中添加入站，按下表配置。不同版本的界面可能把 TCP 显示为 RAW。

| 配置项 | 3x-ui 服务端 | 客户端 |
| --- | --- | --- |
| 协议 | VLESS | VLESS |
| 地址与端口 | `127.0.0.1:10443` | `node.apps.example.com:443` |
| 用户 ID | 生成独立 UUID | 填同一个 UUID |
| 传输与流控 | TCP（RAW），Flow 留空 | 与服务端一致 |
| 安全设置 | TLS，配置证书链和私钥 | TLS，SNI 填 `node.apps.example.com`，开启证书校验 |

这里用纯 DNS 解析，让客户端直接连到 VPS。普通 HTTP CDN 无法直接代理这条原始 TCP 连接。Xray 需要能读取覆盖 `node.apps.example.com` 的证书链和私钥，证书续期后也要确认 Xray 已加载新证书。

保存后检查面板导出的连接信息。若导出的是内部端口 `10443`，在客户端改为 `443`。这条链路没有 HTTP 请求，Nginx 不需要为它写 `location` 或 `proxy_pass http://...`。

### 方案 B：VLESS + WebSocket + TLS，由 Nginx 完成握手

在 3x-ui 新增 VLESS 入站，监听 `127.0.0.1:10080`，生成用户 UUID，传输选 WebSocket，路径填 `/vless-ws`，Flow 留空。这个入站的安全选项设为 `none`，因为本机 Nginx 已经处理了外层 TLS。**客户端仍要开启 TLS**。

在第三节的 `notes.conf` 末尾追加一个与笔记站点平级的 `server`。两个站点共用本机 8443，沿用已有的默认拒绝站点。

```nginx
server {
    listen 127.0.0.1:8443 ssl;
    server_name ws.apps.example.com;

    ssl_certificate     /etc/nginx/tls/apps/fullchain.pem;
    ssl_certificate_key /etc/nginx/tls/apps/privkey.pem;

    if ($host != ws.apps.example.com) { return 421; }

    location = /vless-ws {
        proxy_pass http://127.0.0.1:10080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 1h;
    }

    location / { return 404; }
}
```

客户端地址填 `ws.apps.example.com`，端口 `443`，传输选 WebSocket，路径填 `/vless-ws`，TLS SNI 和 WebSocket Host 都填 `ws.apps.example.com`。UUID 与这个入站一致。路径末尾多一个斜杠就会错过精确匹配。

这里有两次路由。`stream` 先按 SNI 把连接送到 8443，Nginx 解密后才能看到 `/vless-ws`，随后通过 [HTTP Upgrade](https://nginx.org/en/docs/http/websocket.html) 把连接交给 [Xray WebSocket 入站](https://xtls.github.io/config/transports/websocket.html)。如果想和笔记网站连子域名也共用，可以把这个精确匹配的 `location` 放进笔记站点，客户端的地址、SNI 和 Host 都改成笔记域名，这样连新增的 `ws` 映射也可以省掉。

## 七、检查分流结果

```bash
sudo nginx -t && sudo systemctl reload nginx
sudo ss -lntp | grep -E ':(443|8443|10443|10080)\b'
sudo tail -f /var/log/nginx/tls-route.log
```

用客户端分别发起连接，访问测试页面后断开。`stream` 通常在连接结束后才写访问日志，长连接仍在使用时可能暂时看不到记录。

| 现象 | 检查位置 |
| --- | --- |
| 访问笔记正常，VLESS 却连不上 | 检查客户端是否连接公网 443，入口日志中的 SNI 是否命中对应后端 |
| TCP 方案到达 10443，证书校验失败 | 核对 Xray 实际加载的证书链和客户端 SNI |
| WebSocket 方案到达 8443，返回 404 | 核对 Host、路径和末尾斜杠。直接浏览器访问根路径返回 404 是预期行为 |
| WebSocket 返回 502 | 检查 10080 是否在监听，Xray 本机入站是否误开了 TLS |
| TLS 握手成功或 WebSocket 返回 101，仍无法使用 | 检查对应入站的 UUID、传输和 Flow，并查看 Xray 日志 |

如果 3x-ui 使用 Docker 默认桥接网络，容器里的 `127.0.0.1` 只属于容器。宿主机 Nginx 访问容器时，应让 Xray 监听容器内可达的地址，再把需要的端口发布到宿主机回环地址，例如 `127.0.0.1:10080:10080`。面板管理端口也应单独限制访问，避免把管理页面当作 VLESS 上游。
