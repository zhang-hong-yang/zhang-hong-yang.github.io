---
title: HomeLab 实践（六）让 OpenWrt 在 AdGuard Home 停机时自动回退
description: 在 PVE 里单独运行 AdGuard Home，让 dnsmasq 通过 servers-file 切换上游，保留 MosDNS 和 OpenClash 分流，并用一次停机演练验证恢复过程。
date: 2026-12-14 21:10:00 +0800
categories: [教程, HomeLab]
tags: [OpenWrt, AdGuard Home, MosDNS, OpenClash, PVE, DNS]
order: 60
---

把 AdGuard Home 接进家庭网络之前，我最关心一件事。以后升级容器时，家里人还能不能打开网页？

我试着停掉 AdGuard Home。在独立测试端口上，最初两次查询超时，随后普通域名恢复解析，广告域名也重新返回了真实地址。等服务启动后，广告域名又变回了 `0.0.0.0`。这次演练说明自动回退有效，也让我知道它有几十秒的检测窗口。

## 一、让客户端只记住路由器

如果通过 DHCP 同时下发过滤 DNS 和普通 DNS，部分设备会在两台都在线时使用普通 DNS。我把选择上游的工作交给 OpenWrt。客户端继续使用路由器原来的 IPv4 和 IPv6 DNS 地址。

沿用前几篇的示例网段，以下地址和域名都已替换。

```text
家庭设备 → OpenWrt dnsmasq（172.23.40.254:53）
             │
             ├─ 正常 → AdGuard Home（172.23.40.35:53）──┐
             └─ 故障 → 本机 127.0.0.1:5335 ──────────┤
                                                     ↓
                                    OpenWrt 上的 MosDNS
                                      ├─ 国内域名 → 国内上游
                                      └─ 需代理的域名 → OpenClash :7874
```

两条路径最终都经过 MosDNS。这样可以保留原有分流，代价是 AGH 查询日志里大多只有路由器地址。如果需要按儿童平板、电视分别制定策略，就要重新设计客户端入口。自行使用加密 DNS 的应用也可能绕开这条链路。

## 二、先把 AGH 单独跑起来

我在 PVE 建了一台 Debian 13 非特权 LXC，分配 1 核、512 MB 内存和 4 GB 磁盘。固定地址放在 DHCP 池外，先核对地址占用。按 [AdGuard Home 安装说明](https://github.com/AdguardTeam/AdGuardHome/wiki/Getting-Started) 安装官方程序，创建管理员账号并启用开机启动。我的配置文件在 `/opt/AdGuardHome/AdGuardHome.yaml`。

| 设置 | 本例取值 |
| --- | --- |
| DNS 监听 | `172.23.40.35:53`，UDP 和 TCP |
| 允许的 DNS 客户端 | 路由器、容器自身和指定测试电脑 |
| 上游 DNS | `172.23.40.254:5335` |
| AGH 的备用上游 | 留空，由 OpenWrt 负责切换 |
| DHCP、AGH DNS 缓存 | 关闭，分别由 dnsmasq 和 MosDNS 负责 |
| 查询日志、统计 | 1 天、7 天 |
| 管理页面 | 内网端口 3000，经 Nginx 接入 `https://agh.home.example.com/` |

**注意上游端口。** 这里只有 OpenWrt 可以用 `127.0.0.1:5335` 访问本机 MosDNS。容器要填路由器 LAN 地址和端口 5335。填成路由器的 53 会绕回 dnsmasq，形成循环。还要确认 MosDNS 接受来自容器的查询，防火墙只放行需要的来源，别把 DNS 服务开放到公网。

我保留了 [AdGuard DNS filter](https://github.com/AdguardTeam/AdGuardSDNSFilter)，再补一条 [217heidai Lite](https://github.com/217heidai/adblockfilters) 国内域名规则，更新间隔为 24 小时。官方列表已覆盖部分中文广告，两份列表的条数不能直接当作独立拦截域名数。

```text
https://adguardteam.github.io/HostlistsRegistry/assets/filter_1.txt
https://raw.githubusercontent.com/217heidai/adblockfilters/dist/adblockdnslite.txt
```

先在允许访问 AGH 的电脑上直查，确认普通网站正常、广告被拦截，再动主路由。

```sh
nslookup www.12306.cn 172.23.40.35
nslookup ad.12306.cn 172.23.40.35
nslookup doubleclick.net 172.23.40.35
```

## 三、为什么在 LuCI 的 DNS 转发栏看不到 AGH

打开「网络 → DHCP/DNS → 高级设置 → 额外的服务器文件」。这里填写的是文件名。对应的 `/etc/config/dhcp` 中，已有的 dnsmasq 段保留其他配置，只调整以下两项。

```text
option noresolv '1'
option serversfile '/tmp/dnsmasq.d/.agh-upstream'
```

`noresolv` 避免读入光猫下发的 DNS。普通 DNS 转发栏不再配置其他默认上游，已有按域名分流的规则要逐条核对。我的 MosDNS 仍在运行，关闭了它自动改写 dnsmasq 的选项。OpenClash 也关闭了自动 DNS 接管。不同插件版本的恢复脚本可能重写配置，保存后要核对实际生成的文件。

[DNSMasq 手册](https://thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html) 中的 `--servers-file` 支持在收到 SIGHUP 时重读。这个文件同一时间只有一行。

| 状态 | 文件内容 |
| --- | --- |
| 正常 | `server=172.23.40.35` |
| 启动或回退 | `server=127.0.0.1#5335` |

这个目录在我的固件里对 dnsmasq 的隔离进程可见。文件名开头的点可以让常规 `conf-dir` 扫描跳过它。不要手改这个临时文件，脚本会重新生成。

## 四、让 OpenWrt 自动切换

先确认固件有 Python 3、procd 和 ubus，dnsmasq 支持 `servers-file`。备份 `/etc/config/dhcp` 和 `/etc/config/mosdns`，保留 SSH 或 PVE 控制台。以下是实机脚本的简化版，省略了独立测试进程的信号处理。

创建 `/etc/agh106/check.py`。每轮先查百度，失败再查腾讯。只要有一次成功就算本轮通过。这种轻量探测只能判断基本解析能力，不能确认每个代理节点或过滤规则都正常。

```python
import os
import socket
import time

path = "/tmp/dnsmasq.d/.agh-upstream"
agh = "172.23.40.35"
primary = f"server={agh}\n"
backup = "server=127.0.0.1#5335\n"


def probe(host):
    ident = os.urandom(2)
    name = b"".join(bytes([len(x)]) + x.encode() for x in host.split("."))
    query = ident + bytes.fromhex("01000001000000000000") + name + bytes.fromhex("0000010001")
    try:
        with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sock:
            sock.settimeout(1.8)
            sock.connect((agh, 53))
            sock.send(query)
            reply = sock.recv(4096)
        return (len(reply) > len(query) and reply[:2] == ident
                and reply[2] & 128 and not reply[3] & 15
                and int.from_bytes(reply[6:8], "big") > 0
                and not reply.endswith(bytes(4)))
    except OSError:
        return False


def activate(target):
    with open(path + ".new", "w") as stream:
        stream.write(target)
    os.replace(path + ".new", path)
    if os.system("""ubus call service signal '{"name":"dnsmasq","signal":1}' >/dev/null"""):
        raise RuntimeError("dnsmasq reload failed")
    print(time.strftime("%F %T"), target.strip(), flush=True)


good = bad = 0
while True:
    start = time.monotonic()
    ok = probe("www.baidu.com") or probe("www.qq.com")
    good, bad = (good + 1, 0) if ok else (0, bad + 1)
    try:
        with open(path) as stream:
            current = stream.read()
    except FileNotFoundError:
        current = ""
    if not current or (bad >= 3 and current != backup):
        activate(backup)
    elif good >= 3 and current != primary:
        activate(primary)
    time.sleep(max(0.2, 10 - (time.monotonic() - start)))
```

创建 `/etc/init.d/agh106`。我的 dnsmasq 在 S19 启动，所以把这个服务排在 S18，先写入本机 MosDNS 地址。即使容器还没启动，路由器也有可用的上游配置。

```sh
#!/bin/sh /etc/rc.common
START=18
STOP=89
USE_PROCD=1
start_service() {
    mkdir -p /tmp/dnsmasq.d
    [ -s /tmp/dnsmasq.d/.agh-upstream ] || echo 'server=127.0.0.1#5335' >/tmp/dnsmasq.d/.agh-upstream
    procd_open_instance
    procd_set_param command /usr/bin/python3 -u /etc/agh106/check.py
    procd_set_param stdout 1
    procd_set_param stderr 1
    procd_set_param respawn 3600 5 0
    procd_close_instance
}
```

先启动守护程序，确认上游文件已经生成，再应用第三节中的 dnsmasq 设置。首次启用需要重新加载配置，之后切换只需发送信号。

```sh
chmod 755 /etc/init.d/agh106
/etc/init.d/agh106 enable
/etc/init.d/agh106 start
cat /tmp/dnsmasq.d/.agh-upstream
```

## 五、从客户端验证，给自己留条退路

我在正式切换前，用另一份仅监听回环地址的 dnsmasq 做了停机演练。接入后，从电脑分别向路由器的 IPv4 和 IPv6 DNS 地址查询。以下是当时的结果，规则更新后个别域名可能变化。

| 查询 | 实测结果 |
| --- | --- |
| `www.12306.cn` | 返回真实地址 |
| `ad.12306.cn` | 217heidai Lite 命中，返回 `0.0.0.0` |
| `doubleclick.net` | AdGuard 官方规则命中，返回 `0.0.0.0` |
| `github.com` | 返回 OpenClash 的 Fake-IP，HTTPS 访问正常 |

排查时我会先看当前上游，再查真实结果。文件内容只能说明脚本选择了哪条路径，查询结果才能说明 dnsmasq 是否已经采用它。

```sh
/etc/init.d/agh106 status
cat /tmp/dnsmasq.d/.agh-upstream
logread | grep agh106 | tail
nslookup www.baidu.com 127.0.0.1
nslookup doubleclick.net 127.0.0.1
```

如果要撤掉 AGH，先停止并禁用 `agh106`，移除 `serversfile`，将默认上游恢复为 `127.0.0.1#5335`，保持 `noresolv=1`。再恢复原有 MosDNS 接管设置，重启 dnsmasq 并验证解析。确认成功后才能关闭容器。只删导航卡片或停掉探测脚本，dnsmasq 仍可能继续使用最后一次写入的地址。

这套回退解决的是 AGH 暂时不可用。MosDNS 停机、路由器故障或整台 PVE 断电时，两条路径都会受影响。

---

**系列导航**　[1. PVE 与 EasyTier](/posts/homelab-01-easytier-pve/) · [2. Clash 分流](/posts/homelab-02-mihomo-lan/) · [3. 泛域名证书](/posts/homelab-03-wildcard-tls/) · [4. Nginx 反代](/posts/homelab-04-nginx-services/) · [5. 家庭导航](/posts/homelab-05-navigation/) · **6. AdGuard Home**
