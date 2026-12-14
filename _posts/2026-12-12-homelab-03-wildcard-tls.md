---
title: HomeLab 实践（三）用 Cloudflare DNS 验证申请内网泛域名证书
description: 用私网 DNS 记录、Certbot 和 Cloudflare DNS-01 为内网服务申请公开信任的证书，并验证自动续期和 Nginx 重载。
date: 2026-12-12 11:00:00 +0800
categories: [教程, HomeLab]
tags: [Nginx, Cloudflare, TLS, Certbot, DNS]
order: 30
---

之前一直用 `https://172.23.40.10:8006` 打开 PVE。浏览器报证书错误时，能看到登录框并不等于已经确认了服务器身份。Emby 一类服务又只提供了局域网 HTTP 地址。想让手机和电脑使用相同的可信入口，我把证书集中放在独立的 Nginx 容器里。

最终浏览器只需要记住 `pve.home.example.com`、`emby.home.example.com` 这类名字。它们都指向 `172.23.40.20`，后端主机和端口由 Nginx 选择。

> 示例域名和地址已替换。申请前需要一个自己控制、由 Cloudflare 托管 DNS 的真实域名。`example.com` 仅供文档举例，不能拿来申请本例证书。

## 一、先分清三种容易混淆的配置

| 配置 | 解决的问题 | 本例 |
| --- | --- | --- |
| 应用域名的 A 记录 | 客户端把连接送到哪里 | `nav.home.example.com` → `172.23.40.20` |
| DNS-01 验证记录 | 证书机构怎样验证域名控制权 | Certbot 临时维护 `_acme-challenge.home.example.com` 的 TXT 记录 |
| Nginx 的 `server_name` | 连接到达后由哪个站点处理 | `pve.home.example.com` → PVE 的 HTTPS 服务 |

我选择 `*.home.example.com` 作为证书范围。它覆盖 `nav.home.example.com` 和 `pve.home.example.com`，但不覆盖 `home.example.com`，也不覆盖 `a.b.home.example.com`。这也是导航页取名 `nav` 的原因。若确实需要父域，应把父域也列入证书申请并给它准备解析记录。

应用解析有两种常用做法，可以按自己的环境选择。

- 家庭 DNS 和自管 VPS 都能使用同一套内部记录时，可在内部 DNS 返回私网地址。外出时记得检查真正发起解析的那台设备。
- 如果使用 Cloudflare 的公开权威 DNS 返回私网地址，可按需添加单独的 A 记录，或者添加 `*.home` 指向 `172.23.40.20` 的通配记录，选择 **仅 DNS**。公开查询可能看到该私网地址，某些解析器也会过滤这类应答。

通配 DNS 不会替你开通所有站点。第 4 篇会让 Nginx 拒绝未配置的主机名。反过来，单有泛域名证书也不会自动产生任何 A 记录。

## 二、准备独立的 Nginx 主机

本文假设使用 Ubuntu 容器、systemd 和以 root 身份执行的命令。实际部署用的是 Nginx 主线包。以下给出使用发行版软件包的最短安装路径，已有 Nginx 的机器只需补齐 Certbot 和 DNS 插件。

```bash
apt-get update
apt-get install -y nginx certbot python3-certbot-dns-cloudflare
nginx -v
nginx -t
systemctl enable --now nginx
certbot plugins
```

检查 `certbot plugins` 输出里是否包含 `dns-cloudflare`。检查 `nginx -T`，确认主配置在 `http` 中加载 `/etc/nginx/conf.d/*.conf`。新机上的默认欢迎页、其他虚拟主机和端口占用也要先核对，尤其是已有生产站点的机器。

## 三、把令牌留在服务器上

按照 [Certbot 的 Cloudflare 插件说明](https://certbot-dns-cloudflare.readthedocs.io/en/stable/)，创建只对目标区域生效的 API Token，授予所需的 `Zone:DNS:Edit` 权限。续期时仍然需要它。

下面的 Bash 片段用于首次创建凭据文件。它从终端隐藏输入，不把真实值写进命令行历史，已有文件时会停止。

```bash
(
  set -eu
  set +x
  umask 077
  cred=/etc/letsencrypt/cloudflare.ini
  mkdir -p /etc/letsencrypt
  set -C
  read -r -s -p 'Cloudflare API Token > ' token
  printf '\n'
  test -n "$token"
  printf 'dns_cloudflare_api_token = %s\n' "$token" > "$cred"
  stat -c '%a %U %n' "$cred"
)
```

预期权限为 `600 root`。如果服务器上已经有插件使用的凭据文件，核对路径和权限即可。不要把令牌、私钥或完整的运行日志放进博客、导航清单或静态网站目录。

## 四、通过 DNS-01 签发泛域名证书

[Let's Encrypt 的 DNS-01 验证](https://letsencrypt.org/docs/challenge-types/#dns-01-challenge)允许签发泛域名证书。验证端查询的是公网权威 DNS 上的 TXT 记录，家里的 Nginx 不需要为这次验证开放公网 80 或 443 端口。

把下面的域名改为自己控制的域名。首次运行时按提示完成账户注册并阅读订户协议。

```bash
certbot certonly \
  --dns-cloudflare \
  --dns-cloudflare-credentials /etc/letsencrypt/cloudflare.ini \
  --dns-cloudflare-propagation-seconds 35 \
  --cert-name home.example.com \
  -d '*.home.example.com'
```

这里 `--cert-name` 是 Certbot 管理证书时使用的名字，真正申请的名称由 `-d` 决定。星号需要引号保护。35 秒是这次环境中的等待值，若验证端还看不到 TXT 记录，应先确认权威 DNS 和区域权限，再调整等待时间。

```bash
certbot certificates
openssl x509 -in /etc/letsencrypt/live/home.example.com/fullchain.pem \
  -noout -issuer -dates -ext subjectAltName
```

核对证书的 SAN 包含预期泛域名。Nginx 使用 `live` 目录中的 `fullchain.pem` 和 `privkey.pem`，不要把某次签发的文件复制成固定副本，否则续期后仍可能送出旧证书。

## 五、让续期后的证书真正生效

我把重载逻辑放到了 Certbot 的 deploy hook 中。这样正常的定时检查不会反复重载 Nginx。创建 `/etc/letsencrypt/renewal-hooks/deploy/50-home-nginx`，内容如下。

```bash
#!/bin/sh
set -eu
/usr/sbin/nginx -t -q
/usr/bin/systemctl reload nginx
/usr/bin/logger -t home-nginx "Reloaded nginx for $RENEWED_DOMAINS"
```

确认本机的可执行文件路径和脚本一致，再启用定时器。

```bash
chmod 750 /etc/letsencrypt/renewal-hooks/deploy/50-home-nginx
systemctl enable --now certbot.timer
systemctl list-timers certbot.timer --no-pager
```

这台机器的软件包每天安排两次检查，实际启动时间带随机延迟。定时器显示 `active` 仅代表有调度。要验证令牌仍有效、DNS 验证能完成以及钩子能执行，还需要做一次演练。轮换令牌后也应更新插件实际使用的 `cloudflare.ini` 并重新演练。

```bash
certbot renew --cert-name home.example.com \
  --dry-run --run-deploy-hooks --no-random-sleep-on-renew
journalctl -t home-nginx -n 5 --no-pager
journalctl -u certbot.service -n 20 --no-pager
```

带 `--run-deploy-hooks` 的演练会实际运行钩子，并使用当前有效证书。演练期间会临时修改 DNS 验证记录，测试证书不会替换正式证书。详见 [Certbot 续期和钩子说明](https://eff-certbot.readthedocs.io/en/stable/using.html#renewing-certificates)。

## 六、从客户端验收

完成下一篇的站点配置后，再从局域网客户端检查 Nginx 实际送出的证书。

```bash
openssl s_client -connect 172.23.40.20:443 \
  -servername pve.home.example.com \
  -verify_hostname pve.home.example.com -verify_return_error </dev/null |
  openssl x509 -noout -serial -dates -ext subjectAltName
```

可以把序列号和主机上 `openssl x509 -in /etc/letsencrypt/live/home.example.com/fullchain.pem -noout -serial` 的输出对照。若两处不同，先查域名是否走错机器、站点是否引用了正确路径，以及上一次重载是否成功。

最后还要记住两段连接。浏览器验证的是 Nginx 的证书。Nginx 访问 PVE 和 OpenWrt 时验证的是各自的回源证书。任何一张回源证书过期，都可能出现浏览器显示 HTTPS 正常、某个站点却报 502 的情况。

---

**系列导航**　[1. PVE 与 EasyTier](/posts/homelab-01-easytier-pve/) · [2. Clash 分流](/posts/homelab-02-mihomo-lan/) · **3. 泛域名证书** · [4. Nginx 反代](/posts/homelab-04-nginx-services/) · [5. 家庭导航](/posts/homelab-05-navigation/) · [6. AdGuard Home](/posts/homelab-06-adguard-home/)
