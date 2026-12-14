---
title: HomeLab 实践（四）一台 Nginx 反代十个家庭服务
description: 从 PVE、OpenWrt 到 Emby 和 CloudDrive2，用独立子域名保留应用根路径，处理回源校验、长连接、大文件上传和登录页状态码。
date: 2026-12-12 12:00:00 +0800
categories: [教程, HomeLab]
tags: [Nginx, 反向代理, PVE, OpenWrt, Emby, CloudDrive2]
order: 40
---

我最初考虑过把所有应用都挂到一个域名下，例如 `/app/emby/` 和 `/app/wrt/`。但 LuCI 会跳转到 `/cgi-bin/luci/`，Jellyfin 会进入 `/web/`，有些前端还会从根目录加载脚本。只改 Nginx 的路径前缀，很容易让首页能开、登录或资源加载却出错。

最后给每个应用分配一个子域名，让它继续从 `/` 提供服务。访问 `https://wrt.home.example.com/` 时，浏览器保留这个域名，Nginx 在后端连接路由器。原来的 IP 访问方式也保留。

> 本文把实际配置按功能整理成一套可组合的示例。地址和文件名已统一替换，假设第 3 篇中的证书已经就绪。已有站点请先核对监听地址、默认站点和重名配置，避免把同一站点加载两次。

## 一、先列出十个应用的真实回源协议

以下短名都拼接 `.home.example.com`。客户端访问的地址统一指向 `172.23.40.20`，右侧的地址只有 Nginx 回源时使用。

| 短名 | 应用 | 示例回源地址 | 需要保留的行为 |
| --- | --- | --- | --- |
| `wrt` | OpenWrt | `https://172.23.40.254` | LuCI 跳转和自签证书校验 |
| `pve` | Proxmox VE | `https://172.23.40.10:8006` | 控制台 WebSocket 和镜像上传 |
| `emby` | Emby | `http://172.23.40.31:8096` | 流媒体、分段请求 |
| `clouddrive2` | CloudDrive2 | `http://172.23.40.31:19798` | 网页端 gRPC-Web 长连接 |
| `fava` | Fava | `http://172.23.40.32:15001` | 经过现有认证前端 |
| `book` | Calibre-Web | `http://172.23.40.32:8083` | 登录和电子书上传 |
| `ql` | 青龙面板 | `http://172.23.40.32:5700` | 保留根路径 |
| `portainer` | Portainer | `http://172.23.40.32:9000` | 终端连接和上传 |
| `jellyfin` | Jellyfin | `http://172.23.40.33:8096` | 媒体传输、WebSocket |
| `file` | File Browser | `http://172.23.40.34` | 大文件上传 |

只有前两个服务使用已校验的 HTTPS 回源。后面八个在这套部署中仍使用局域网 HTTP，登录数据和文件在这一段没有 TLS 保护。若后端跨越不可信网络，应先给它补齐可校验的 HTTPS 或提供可信的加密链路。

## 二、统一处理来源限制、默认站点和跳转

假设 `nginx.conf` 的 `http` 块已经包含 `/etc/nginx/conf.d/*.conf`。文件按名称加载，先创建 `/etc/nginx/conf.d/00-home.conf`，让后面的站点可以使用这里定义的变量和日志格式。

```nginx
geo $home_client {
    default        0;
    172.23.40.0/24 1;
    10.42.8.0/24   1;
}

map $http_upgrade $home_connection {
    default upgrade;
    ''      '';
}

log_format home_no_args '$remote_addr [$time_local] $host '
                        '"$request_method $uri" $status $body_bytes_sent';

server {
    listen 172.23.40.20:80 default_server;
    listen 172.23.40.20:443 ssl default_server;
    server_name _;
    ssl_reject_handshake on;
    access_log off;
    return 444;
}

server {
    listen 172.23.40.20:80;
    server_name wrt.home.example.com pve.home.example.com
                emby.home.example.com clouddrive2.home.example.com
                fava.home.example.com book.home.example.com
                ql.home.example.com portainer.home.example.com
                jellyfin.home.example.com file.home.example.com;
    access_log /var/log/nginx/access.log home_no_args;
    if ($home_client = 0) { return 403; }
    return 308 https://$host$request_uri;
}
```

这里没有用通配符兜底。即使一个新名字已经解析到 Nginx，也不会误进某个管理后台。日志记录 `$uri`，避免把控制台票据等查询参数写入访问日志。错误日志和 URL 路径仍可能有敏感内容，分享前也要检查。

`geo` 默认按实际连接来源判断。若 PVE 做了源地址转换，Nginx 看到的可能是 PVE 的家庭地址。这个限制能缩小可访问范围，但无法识别具体用户，各后台的登录验证仍要保留。

## 三、把站点通用设置放在两个文件里

先建 `/etc/nginx/home-tls.inc`。这个文件由每个 HTTPS 站点在 `server` 层引入，静态导航页也能复用。

```nginx
ssl_certificate     /etc/letsencrypt/live/home.example.com/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/home.example.com/privkey.pem;
ssl_protocols TLSv1.2 TLSv1.3;
server_tokens off;
if ($home_client = 0) { return 403; }
access_log /var/log/nginx/access.log home_no_args;
```

再建 `/etc/nginx/home-proxy.inc`，供反代站点引入。两个文件都在 `conf.d` 之外，避免在 `http` 层被重复加载。

```nginx
include /etc/nginx/home-tls.inc;
client_max_body_size 256m;
proxy_http_version 1.1;
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $remote_addr;
proxy_set_header X-Forwarded-Host $host;
proxy_set_header X-Forwarded-Proto https;
proxy_set_header X-Forwarded-Port 443;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection $home_connection;
proxy_buffering off;
proxy_request_buffering off;
proxy_connect_timeout 10s;
proxy_read_timeout 3600s;
proxy_send_timeout 3600s;
proxy_ssl_verify on;
proxy_ssl_verify_depth 2;
proxy_ssl_server_name on;
```

这里只有一层面向客户端的 Nginx，所以直接使用实际来源重建 `X-Forwarded-For`。若还有上游负载均衡器，要单独配置可信代理范围。不要直接采信访问者自己提交的来源头。

普通请求的 `Connection` 值为空，WebSocket 请求则转发升级头。若在某个 `location` 里另加 `proxy_set_header`，应检查整组请求头的继承情况。具体行为见 [Nginx 代理模块](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_set_header)和 [WebSocket 代理说明](https://nginx.org/en/docs/http/websocket.html)。

## 四、PVE 和 OpenWrt 的回源证书怎么验证

先从已确认身份的管理通道取得两份公开证书，不复制私钥。

- 从 PVE 取得 `/etc/pve/pve-root-ca.pem`，放到 Nginx 的 `/etc/nginx/pve-root-ca.pem`。
- 从 OpenWrt 取得 uHTTPd 实际使用的公开证书，确认证书格式和 SHA-256 指纹。示例将 DER 格式转换成 PEM，若已经是 PEM 就省略转换。

```bash
openssl x509 -inform DER -in /root/uhttpd.crt -out /etc/nginx/home-openwrt.pem
openssl x509 -in /etc/nginx/home-openwrt.pem -noout -subject -dates -fingerprint -sha256
openssl s_client -brief -connect 172.23.40.10:8006 -servername pve \
  -verify_hostname pve -verify_return_error -CAfile /etc/nginx/pve-root-ca.pem </dev/null
openssl s_client -brief -connect 172.23.40.254:443 -servername OpenWrt \
  -verify_hostname OpenWrt -verify_return_error -CAfile /etc/nginx/home-openwrt.pem </dev/null
```

这次 PVE 证书中有节点名，却保留着旧的 IP。把连接地址设为当前 IP，`proxy_ssl_name` 设为证书实际覆盖的节点名，就能完成校验。下面的 `pve` 和 `OpenWrt` 都需要按自己的证书核实。

将两个站点写入 `/etc/nginx/conf.d/10-management.conf`。

```nginx
server {
    listen 172.23.40.20:443 ssl;
    server_name pve.home.example.com;
    include /etc/nginx/home-proxy.inc;
    location / {
        client_max_body_size 0;
        proxy_pass https://172.23.40.10:8006;
        proxy_ssl_name pve;
        proxy_ssl_trusted_certificate /etc/nginx/pve-root-ca.pem;
        proxy_redirect https://172.23.40.10:8006/ https://$host/;
    }
}

server {
    listen 172.23.40.20:443 ssl;
    server_name wrt.home.example.com;
    include /etc/nginx/home-proxy.inc;
    location / {
        proxy_pass https://172.23.40.254;
        proxy_ssl_name OpenWrt;
        proxy_ssl_trusted_certificate /etc/nginx/home-openwrt.pem;
        proxy_redirect https://172.23.40.254:443/ https://$host/;
        proxy_redirect https://172.23.40.254/ https://$host/;
    }
}
```

如果路由器重新生成了自签证书，要先核对新指纹，再替换 Nginx 信任的证书并重载。只续签外层泛域名证书解决不了回源信任问题。

## 五、其余八个 HTTP 后端

将下面的站点写入 `/etc/nginx/conf.d/20-apps.conf`。每个应用都有自己的根路径。`proxy_pass` 保留原请求 URI，适用于后端本身就运行在根路径的情况。

```nginx
server {
    listen 172.23.40.20:443 ssl;
    server_name emby.home.example.com;
    include /etc/nginx/home-proxy.inc;
    location / { proxy_pass http://172.23.40.31:8096; }
}

server {
    listen 172.23.40.20:443 ssl;
    server_name clouddrive2.home.example.com;
    include /etc/nginx/home-proxy.inc;
    location / {
        client_max_body_size 0;
        chunked_transfer_encoding on;
        proxy_pass http://172.23.40.31:19798;
    }
}

server {
    listen 172.23.40.20:443 ssl;
    server_name fava.home.example.com;
    include /etc/nginx/home-proxy.inc;
    location / { proxy_pass http://172.23.40.32:15001; }
}

server {
    listen 172.23.40.20:443 ssl;
    server_name book.home.example.com;
    include /etc/nginx/home-proxy.inc;
    location / {
        client_max_body_size 0;
        proxy_pass http://172.23.40.32:8083;
    }
}

server {
    listen 172.23.40.20:443 ssl;
    server_name ql.home.example.com;
    include /etc/nginx/home-proxy.inc;
    location / { proxy_pass http://172.23.40.32:5700; }
}

server {
    listen 172.23.40.20:443 ssl;
    server_name portainer.home.example.com;
    include /etc/nginx/home-proxy.inc;
    location / {
        client_max_body_size 0;
        proxy_pass http://172.23.40.32:9000;
    }
}

server {
    listen 172.23.40.20:443 ssl;
    server_name jellyfin.home.example.com;
    include /etc/nginx/home-proxy.inc;
    location / { proxy_pass http://172.23.40.33:8096; }
}

server {
    listen 172.23.40.20:443 ssl;
    server_name file.home.example.com;
    include /etc/nginx/home-proxy.inc;
    location / {
        client_max_body_size 0;
        proxy_pass http://172.23.40.34;
    }
}
```

这里有三个实际取舍。

- **Fava** 继续走带身份认证的前端。如果直接填应用容器的另一条映射端口，就可能丢掉原来的认证。
- **CloudDrive2** 使用网页端。关闭缓冲并延长读超时，避免长连接消息被积压。原生应用的其他协议不在这份网页反代的验收范围，见 [CloudDrive2 的反代说明](https://www.clouddrive2.com/help)。
- **上传大小** 在需要大文件的站点中用 `client_max_body_size 0` 取消 Nginx 这一层的大小限制。应用本身仍可能有限制。若已知最大文件大小，也可以改为明确的上限。

## 六、验收时，为什么有两个页面没有返回 200

修改前把现有配置备份到 `conf.d` 外面。测试通过后做平滑重载，从允许访问的客户端检查跳转和实际状态。

```bash
nginx -t && systemctl reload nginx
for app in wrt pve emby clouddrive2 fava book ql portainer jellyfin file; do
  curl --noproxy '*' -sSL --proto-redir '=https' --max-time 12 -o /dev/null \
    -w '%{url_effective} HTTP %{http_code} TLS %{ssl_verify_result}\n' \
    "http://$app.home.example.com/"
done
```

这次八个应用返回 200。Fava 返回 401，并带有 `WWW-Authenticate: Basic`，说明浏览器仍会要求原来的账号密码。OpenWrt 返回 403，但直连和反代都返回了完整的 LuCI 登录表单，登录页引用的 CSS 和 JavaScript 也能加载。

如果看到的是 Nginx 自己的 403 页面，先查 `/var/log/nginx/access.log` 中的来源地址。如果只出现单个站点 502，查 `/var/log/nginx/error.log` 并从 Nginx 容器验证回源连接。

最后把页面可访问和业务可用分开验收。静态文件的 Range 请求返回 206 可以验证该资源支持分段读取，不能代替实际拖动影片进度条。PVE 控制台、媒体播放和大文件上传仍需登录后分别测试。

---

**系列导航**　[1. PVE 与 EasyTier](/posts/homelab-01-easytier-pve/) · [2. Clash 分流](/posts/homelab-02-mihomo-lan/) · [3. 泛域名证书](/posts/homelab-03-wildcard-tls/) · **4. Nginx 反代** · [5. 家庭导航](/posts/homelab-05-navigation/) · [6. AdGuard Home](/posts/homelab-06-adguard-home/)
