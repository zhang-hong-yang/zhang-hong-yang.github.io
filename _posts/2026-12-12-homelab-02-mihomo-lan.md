---
title: HomeLab 实践（二）手机和 OpenWrt 共用一份 Clash 配置访问家庭内网
description: 为三条 EasyTier 连接和家庭服务分别设置选择组，解释手机能打开内网 IP 却打不开域名的原因，并给出不同网络下的选择方法。
date: 2026-12-12 10:00:00 +0800
categories: [教程, HomeLab]
tags: [Mihomo, Clash, OpenClash, EasyTier, Xray]
order: 20
---

手机在外面只开 Clash，输入路由器的内网 IP 能看到登录页，换成 `wrt.home.example.com` 却打不开。把下面这条规则放到通用私网规则和父域直连规则之前，域名访问就恢复了。

```yaml
- DOMAIN-SUFFIX,home.example.com,📡 内网访问
```

为什么 IP 和域名的表现会不同？这次配置里，访问 IP 时目标是路由器，访问域名时目标是 Nginx。即使二者最终走同一台 VPS，Clash 用来匹配的条件、目标主机和端口也可能全部不同。

> 本文延续第 1 篇的脱敏地址。假设三台自管 VPS 已加入 EasyTier，各自的 Xray 出口都能访问 `172.23.40.0/24`。示例使用 Mihomo 规则语法，客户端采用规则模式。

## 一、同一个 YAML，四个选择组

我把手机、Mac 和 OpenWrt 的订阅规则统一了，运行时分别选择出口。这里要回答两个独立的问题。

| 要决定的事情 | 选择组 | 示例 |
| --- | --- | --- |
| EasyTier 发往某个对端的连接交给谁 | `📡 ET-A`、`📡 ET-B`、`📡 ET-C` | 对端 B 的连接只交给 B 的代理线路 |
| 浏览器访问家庭服务时从哪里出去 | `📡 内网访问` | 在家直连，外出可选 A、B 或 C |

第一个问题决定组网连接的传输路径。第二个问题决定一条新建的应用连接走本机路由还是 VPS。修改「内网访问」不会把三个 EasyTier 对端同时切换到同一台服务器。

本例把订阅里的可用节点统一改名为 `A-主线`、`A-备用` 等。使用前替换成客户端中实际存在的节点名。订阅到期日、剩余流量等展示项不要放入候选列表。

```yaml
proxy-groups:
  - name: "📡 ET-A"
    type: select
    proxies: ["A-主线", "A-备用", DIRECT, REJECT]
  - name: "📡 ET-B"
    type: select
    proxies: ["B-主线", "B-备用", DIRECT, REJECT]
  - name: "📡 ET-C"
    type: select
    proxies: ["C-主线", "C-备用", DIRECT, REJECT]
  - name: "📡 内网访问"
    type: select
    proxies: [DIRECT, "A-主线", "B-主线", "C-主线", "B-备用", "C-备用"]
```

`DIRECT` 适用于本机已有可用路由的情况。对于只允许经代理连接的 EasyTier 对端，选择 `DIRECT` 可能无法建立连接。`REJECT` 会拒绝匹配的请求，排查时可以用来隔离单个对端。

选择 [select](https://wiki.metacubex.one/config/proxy-groups/select/) 是为了保留每台设备的手动选择。若改用自动故障转移，至少要让健康检查覆盖真正的家庭服务。外部测试网址返回成功，只能证明某个代理可以上网。它的 EasyTier 子网路由可能已经失效。

## 二、合并规则时保留这个顺序

把下面的条目合并到已有 `rules` 的前部，不要重复定义顶层 `rules` 或 `proxy-groups`。保留原配置中的订阅、通用规则集和最终兜底规则。以下示例只列与回家访问有关的部分。

```yaml
rules:
  # 1. EasyTier 逻辑目标，按对端分别选路
  - DOMAIN,et-a.example.com,📡 ET-A
  - DOMAIN,et-b.example.com,📡 ET-B
  - DOMAIN,et-c.example.com,📡 ET-C

  # 2. 先匹配家庭服务，再处理其余私网
  - DOMAIN-SUFFIX,home.example.com,📡 内网访问
  - IP-CIDR,10.42.9.0/24,DIRECT,no-resolve
  - IP-CIDR,10.42.8.0/24,📡 内网访问,no-resolve
  - IP-CIDR,172.23.40.0/24,📡 内网访问,no-resolve

  # 3. 只有目标 IP 时，先匹配 EasyTier 的特定端口
  - AND,((IP-CIDR,192.0.2.11/32,no-resolve),(DST-PORT,21010)),📡 ET-A
  - AND,((IP-CIDR,198.51.100.12/32,no-resolve),(DST-PORT,21010)),📡 ET-B
  - AND,((IP-CIDR,203.0.113.13/32,no-resolve),(DST-PORT,21010)),📡 ET-C

  # 4. Xray 服务器本身和这些 IP 的其他连接按原设计直连
  - DOMAIN,edge-a.example.com,DIRECT
  - DOMAIN,edge-b.example.com,DIRECT
  - DOMAIN,edge-c.example.com,DIRECT
  - IP-CIDR,192.0.2.11/32,DIRECT,no-resolve
  - IP-CIDR,198.51.100.12/32,DIRECT,no-resolve
  - IP-CIDR,203.0.113.13/32,DIRECT,no-resolve

  # 5. 仅当父域的其余业务确实都应直连时才保留
  - DOMAIN-SUFFIX,example.com,DIRECT
```

这里的 `10.42.9.0/24` 代表另一个始终直连的虚拟网段。没有第二张网就删掉这一行。父域还有其他例外业务时，也要把具体的域名规则放在父域直连之前。

有三个容易踩坑的细节。

1. `DOMAIN-SUFFIX,home.example.com` 同时匹配本域和下级域名，不需要在前面加 `*.`。规则命中本域并不意味着泛域名证书也覆盖本域。
2. `no-resolve` 让这条目标 IP 规则跳过主动 DNS 查询。如果已经有目标 IP，仍然可以匹配。只保留私网 CIDR 时，拿到域名的连接可能继续往下走，最后落到父域直连。
3. 上面的 `DOMAIN,et-a.example.com` 匹配该主机名的所有端口。后面的 `AND` 只限制按 IP 匹配的分支。若同一域名还有其他业务，要给域名规则也加端口条件，或把组网入口独立出来。

这些行为可以对照 [Mihomo 的规则顺序、域名匹配和 no-resolve 说明](https://wiki.metacubex.one/config/rules/)。如果配置由订阅工具生成，要在生成模板中保存修改，并检查最终下发的 YAML 顺序，以免刷新订阅后复原。

## 三、每台设备应该选什么

| 场景 | 「📡 内网访问」 | 成立条件 |
| --- | --- | --- |
| 家中 OpenWrt | `DIRECT` | 家庭局域网直接可达 |
| 手机连家里 Wi-Fi | `DIRECT` | Wi-Fi 没有隔离到目标主机的访问 |
| 手机在外面，只开 Clash | A、B 或 C 的可用代理 | 所选 VPS 能解析家庭域名并有回家路由 |
| Mac 在外面，EasyTier 已连接 | 优先试 `DIRECT` | 系统到家庭网段的路由确实经 EasyTier，且 TUN 未形成回环 |
| Mac 只开 Clash | 同手机外出场景 | 所选 VPS 能通家庭网段 |

YAML 定义可选线路，实际选中项由各客户端管理。首次导入时，示例把 `DIRECT` 放在「内网访问」首位，外出的手机要手动选择一条 VPS 线路。订阅更新或切换配置后，检查客户端是否保留了上次选择。

`DIRECT` 不会为 OpenWrt 自动创建前往 `10.42.8.0/24` 的路由。只访问家庭局域网的服务时，OpenWrt 能到达 `172.23.40.20` 就足够了。

## 四、用同一个网址区分规则、DNS 和回源问题

手机关闭 Wi-Fi，选中 A，打开 `https://wrt.home.example.com/`。查看 Clash 的连接面板，确认命中的是家庭后缀规则，策略链最终落到 A。若客户端只显示真实 IP，也可以由家庭 CIDR 规则命中。然后分别切到 B 和 C，新建连接再测，避免复用旧连接。

在对应 VPS 的出站网络环境中执行以下命令。

```bash
getent ahostsv4 wrt.home.example.com.
ip route get 172.23.40.20
curl --noproxy '*' --max-time 10 -sSL -o /dev/null \
  -w '%{url_effective} %{http_code}\n' https://wrt.home.example.com/
curl --noproxy '*' --max-time 10 -sSL -o /dev/null \
  --resolve wrt.home.example.com:443:172.23.40.20 \
  -w '%{url_effective} %{http_code}\n' https://wrt.home.example.com/
```

| 结果 | 优先排查 |
| --- | --- |
| 命中父域直连或通用私网组 | 订阅合并后实际规则的优先级 |
| 指定地址能访问，普通请求失败 | 实际执行解析的一端能否得到 Nginx 的私网地址 |
| 两次都超时 | VPS 的子网路由、容器网络和 Nginx 可达性 |
| 显示 Nginx 403 | 查看访问日志里真正的来源地址是否属于允许网段 |
| 返回 403 但页面是完整的 LuCI 登录框 | 和路由器直连结果对照，本次部署中这是未登录时的正常响应 |

如果客户端使用 Fake-IP，手机看到一个合成地址并不奇怪。关键在于 Mihomo 能否保留目标域名，以及最终拨号的一端能否解析并访问真实地址。不要仅因看到合成地址就把整个家庭域名改成强制直连。

## 五、VPS 上能打开，走同一台 VPS 的 Xray 却超时

这次排查时，切到 A 能打开家庭导航，切到 B、C 就失败。登录 B 和 C，直接用 curl 访问导航站都返回 200。前一节的命令验证了 VPS 到家里的链路，但请求没有经过 Xray。接下来要看 **Xray 把请求交给哪个出站，以及这个出站是否允许连接最终地址**。

在 3x-ui v3.12.0、Xray-core v26.11.9 上，我保留了默认出站的私网限制，给自用入站单独配置了一个 Freedom 出站。这里用前面的路由器域名举例。

| 客户端交给 Xray 的目标 | 原配置下发生了什么 |
| --- | --- |
| `172.23.40.20:443` | 路由先命中 `geoip:private`，直接进入 `blocked` |
| `wrt.home.example.com:443` | 在本例的 `AsIs` 策略下，域名走到了 `direct`，解析出的私网地址又被 Freedom 的 `finalRules` 拦下 |

所以，日志里看到 `direct` 也可能超时。实测只改路由时，IP 请求从 `blocked` 变成了 `direct`，页面仍然打不开。

### 先建专用出站

进入 **3x-ui → Xray 设置 → 出站规则**，新增协议为 `freedom`、标签为 `easytier-direct` 的出站。下面是单个出站对象。如果编辑框只接受 `settings`，就只填里面的内容。

```json
{
  "tag": "easytier-direct",
  "protocol": "freedom",
  "settings": {
    "finalRules": [
      { "action": "allow", "ip": ["172.23.40.0/24", "10.42.8.0/24"] },
      { "action": "block", "ip": ["geoip:private"] },
      { "action": "allow" }
    ]
  }
}
```

把允许的地址放在私网拦截之前。这里同时开放家庭局域网和 EasyTier 网段，选中入站的所有用户都能尝试连接这些地址的任意端口。若只访问家庭反代，建议把这里和下方 IP 规则的地址列表都缩小到 `["172.23.40.20/32"]`，再给两条路由都加上 `"port": "443"`。不要加入 `127.0.0.0/8`，否则可能把 VPS 本机的管理服务也开放给代理用户。

### 再把域名和 IP 分成两条路由

进入 **Xray 设置 → 路由规则**，在原有 `geoip:private → blocked` 之前插入下面两条规则，保留顶部的 API 规则。两条都在「入站标签」中勾选允许回家的节点，出站都选 `easytier-direct`。示例中的标签请按本机实际入站替换。

```json
[
  {
    "type": "field",
    "inboundTag": ["in-10443-tcp", "in-10080-tcp", "in-10444-tcp"],
    "ip": ["172.23.40.0/24", "10.42.8.0/24"],
    "outboundTag": "easytier-direct"
  },
  {
    "type": "field",
    "inboundTag": ["in-10443-tcp", "in-10080-tcp", "in-10444-tcp"],
    "domain": ["domain:home.example.com"],
    "outboundTag": "easytier-direct"
  }
]
```

同一条规则里的不同字段要同时满足。把域名和 IP 填进同一行，只有 IP 的请求就无法满足域名条件。拆开后，两条规则各自仍受入站标签限制。共享给其他人的入站不要勾选，也不要把入站标签留空。

### 从外网验证两种目标

保存并重启 Xray。在外网电脑上把「📡 内网访问」切到待测节点，下面的 `7890` 换成 Mihomo 本机的 SOCKS 或 mixed 端口。第一条把域名交给代理，第二条指定连接 IP，同时保留原域名用于 TLS 和 HTTP。

```bash
curl --noproxy "" -x socks5h://127.0.0.1:7890 --max-time 10 \
  -sS -o /dev/null -w '%{http_code}\n' https://wrt.home.example.com/
curl --noproxy "" -x socks5h://127.0.0.1:7890 --max-time 10 \
  --connect-to wrt.home.example.com:443:172.23.40.20:443 \
  -sS -o /dev/null -w '%{http_code}\n' https://wrt.home.example.com/
```

这里的 `127.0.0.1` 指电脑上运行的 Mihomo。逐个切换节点，在 Clash 连接面板确认实际出口。如果开启了 Xray 访问日志，再核对目标和类似 `[in-10443-tcp -> easytier-direct]` 的记录。启用嗅探时，目标 IP 可能被还原成域名。最后与上一节的直连结果对照，尤其要区分路由器正常返回的登录页和代理超时。

---

**系列导航**　[1. PVE 与 EasyTier](/posts/homelab-01-easytier-pve/) · **2. Clash 分流** · [3. 泛域名证书](/posts/homelab-03-wildcard-tls/) · [4. Nginx 反代](/posts/homelab-04-nginx-services/) · [5. 家庭导航](/posts/homelab-05-navigation/) · [6. AdGuard Home](/posts/homelab-06-adguard-home/)
