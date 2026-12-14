---
title: HomeLab 实践（一）PVE 发布家庭子网，EasyTier 接入三台 VPS
description: 从 Mac 节点列表只有自己开始，分清 EasyTier 入网、P2P 邻接和子网路由，验证三台 VPS 能否分别回到家庭局域网。
date: 2026-12-12 09:00:00 +0800
categories: [教程, HomeLab]
tags: [EasyTier, PVE, OpenWrt, Xray, 异地组网]
order: 10
---

Mac 已经填了三台 VPS，EasyTier 的节点列表却只有自己。日志里能看到远端地址、收发字节，紧接着又出现「对端连接移除」。最后解决这次故障的操作只有一个，**把 Mac 上填错的网络名称改回与 PVE 一致**。

这次排查还带出了另一个问题。手机没有运行 EasyTier，为什么也能通过代理打开家里的路由器？要讲清楚这件事，得先把组网连接和应用请求分开看。

> 全系列共五篇。示例统一使用 `example.com`、文档示例公网地址和重新编排的私网地址。实际部署要替换域名、网段、节点名和凭据，并避开本地 Wi-Fi、容器和其他 VPN 的网段。

## 一、谁负责把家庭网段带进来

家里用 PVE 承载 OpenWrt 虚拟机和多台应用容器。OpenWrt 负责家庭设备上网和 OpenClash 分流。PVE 自己能访问家庭局域网，因此让它运行 EasyTier 并发布子网。另一个容器运行 Nginx，负责所有网页入口。

| 角色 | 家庭地址或公网示例 | EasyTier 地址 |
| --- | --- | --- |
| OpenWrt | `172.23.40.254` | 未安装 |
| PVE | `172.23.40.10` | `10.42.8.10` |
| Nginx | `172.23.40.20` | 未安装 |
| VPS A | `192.0.2.11` | `10.42.8.11` |
| VPS B | `198.51.100.12` | `10.42.8.12` |
| VPS C | `203.0.113.13` | `10.42.8.13` |
| Mac | 随接入网络变化 | `10.42.8.21` |

在这套部署中，同一个网页有三种访问路径。

```text
家里 Wi-Fi   → 家庭局域网 → Nginx → 应用
外地 Mac     → 本机 EasyTier → PVE 子网代理 → Nginx → 应用
手机仅 Clash → 选定 VPS 上的 Xray → 该 VPS 的 EasyTier → PVE 子网代理 → Nginx → 应用
```

图中省略了 EasyTier 可能使用的中继。只有第三条路径明确指定某台 VPS 承接应用请求。手机本身没有加入虚拟网，所以在 PVE 的节点列表里找不到手机也正常。

## 二、让三台 VPS 加入同一个网络

以下配置以已有的 EasyTier 2.6.x 和自管 Xray 连接为起点。每台 VPS 上运行一个 EasyTier 节点，配置独立虚拟地址。三台 VPS、PVE 和 Mac 使用同一网络名称和密钥。单台 VPS 同时承担两种角色。

- **EasyTier 对端**。允许自己的客户端通过已经配置好的传输路径连接该节点。
- **应用代理出口**。当手机选中它时，Xray 进程所在网络环境能通过 EasyTier 向家庭网段建立连接。

本例中，`et-a.example.com:21010` 是 EasyTier 要连接的逻辑目标，`edge-a.example.com` 是代理客户端真正连接的 Xray 服务器名。两者分开写规则，避免代理客户端绕回自己的入口。仅在 DNS 中添加一条记录并不会建立这条转发路径。

以 A 为例，PVE 发起连接后，家里的 OpenClash 选择 A 对应的 Xray 线路。连接到达 VPS A 后，代理出站必须能把请求交给本机的 EasyTier 监听端口。若后端只监听回环地址，就要检查实际出站目标是否也指向该回环地址，以及两个进程是否在同一个网络命名空间。B 和 C 可以逐台按相同方式核对。

下面是 PVE 侧需要核对的 TOML 片段。合并进现有实例时保留自己的实例标识、监听和其他设置，替换示例密钥。不要直接覆盖已有配置。

```toml
ipv4 = "10.42.8.10/24"
rpc_portal = "127.0.0.1:15888"

[network_identity]
network_name = "homelab-demo"
network_secret = "REPLACE_WITH_YOUR_OWN_RANDOM_SECRET"

[[peer]]
uri = "tcp://et-a.example.com:21010"

[[peer]]
uri = "tcp://et-b.example.com:21010"

[[peer]]
uri = "tcp://et-c.example.com:21010"

[[proxy_network]]
cidr = "172.23.40.0/24"
```

使用命令行启动实例时，发布上述网段对应 `--proxy-networks 172.23.40.0/24`。本例只在 PVE 发布该路由。VPS 和 Mac 各自使用独立虚拟地址，省略 `[[proxy_network]]`。Mac 可以直接在图形界面填写三个对端地址。

如果只需要访问 Nginx，可以评估仅发布 `172.23.40.20/32`。这样经过该路由可以访问导航和反代，直接用内网 IP 访问其他设备则需要额外路由。原来还要访问路由器 IP，所以本例保留了整个家庭网段。更多选项见 [EasyTier 子网代理](https://easytier.rs/guide/network/point-to-networking)。

## 三、先看节点，再看路由，最后看应用

### 1. 确认命令连到了正确的实例

PVE 可能同时运行多个 EasyTier 实例。下面的 RPC 地址只用于本机管理，和对端连接端口是两回事。

```bash
ET=/opt/easytier/easytier-cli
"$ET" --rpc-portal 127.0.0.1:15888 peer
"$ET" --rpc-portal 127.0.0.1:15888 route
```

先看 `Local` 行的虚拟地址是否为 `10.42.8.10`。然后找 A、B、C 和已启动的 Mac。某节点显示 `p2p`，说明在 EasyTier 的拓扑中与它直接相邻，不需要另一个 EasyTier 节点代为中继这条邻接。

**这张表无法证明底层 TCP 连接有没有经过 Xray。** 例如，OpenClash 把一条 TCP 连接交给代理转发，EasyTier 仍可能把两端视为直接邻居。要确认实际路径，需要同时看发起端的分流记录、代理连接和 EasyTier 的路由。节点列表也不能用来判断链路对外是否可识别。

### 2. 在每台 VPS 上分别验证回家路由

在使用默认 RPC 地址的 VPS 上执行以下命令。若 RPC 端口不同，按实例配置指定。

```bash
/opt/easytier/easytier-cli route
ip route get 172.23.40.20
curl --noproxy '*' --connect-timeout 5 -sS -o /dev/null \
  -w 'HTTP %{http_code}\n' http://172.23.40.254/
```

第一条检查家庭网段是否由 PVE 发布，第二条查看当前 Linux 网络环境如何选择下一跳，第三条验证真实的 HTTP 请求。如果 Xray 运行在隔离的容器里，还要从相同的网络环境核对路由和 DNS。宿主机能访问不代表容器也能访问。

等第 4 篇的反代部署好，再用下面的命令单独检查 HTTPS。这样可以在暂时不依赖 DNS 的情况下保留正确的主机名和证书校验。

```bash
curl --noproxy '*' --resolve pve.home.example.com:443:172.23.40.20 \
  --max-time 10 -sS -o /dev/null -w '%{http_code}\n' https://pve.home.example.com/
```

### 3. 在外地 Mac 上验证实际走向

```bash
route -n get 172.23.40.20
```

在家时，Mac 往往直接走本地局域网。连上外地 Wi-Fi 再测，才能说明回家路径可用。若外地 Wi-Fi 恰好也使用同一个网段，先检查路由冲突。开启 Clash TUN 时还要对照连接面板，系统路由只展示了请求所经过的一部分。

## 四、节点列表只有自己时，按现象缩小范围

| 现象 | 下一步 |
| --- | --- |
| 本机虚拟地址都不对 | 核对当前选中的网络和 RPC 实例 |
| 三个目标都没有连接尝试 | 核对运行配置里的对端 URI、解析结果和分流命中情况 |
| 已经收发少量数据，随后断开 | 对照两端日志，逐字检查网络名称、密钥及认证模式 |
| 只有某一台 VPS 连接失败 | 只查该节点的监听地址、转发目标、协议与访问策略 |
| 节点都在，家庭应用打不开 | 检查子网发布、实际出口、回程以及应用监听 |

此次 Mac 的网络名修正后就能加入原来的网络。仅凭「连接移除」这条日志无法判断密钥是否错误，也没有证据说明所有 VPS 都需要放开公网 `21010`。

还有一个容易误判的地方。VPS 上的 `nat/OUTPUT` 规则处理本机发起的连接。即便计数器增加，也只能说明有本地连接命中了它。把所有目标端口为 `21010` 的 TCP 连接重写到回环地址，还可能影响这台 VPS 主动连接其他节点。因此应先确认哪一个进程向哪个目标发起连接，再判断需不需要做地址转换。

## 五、怎样判断三台 VPS 有没有参与传输

让 Mac 和 PVE 单独传输一个测试文件，在两端对比传输前后的 `peer` 字节计数，同时检查 Clash 当前连接。若数据量主要增长在 Mac 与 PVE 的邻接上，说明这次传输大多走这条邻接。三台 VPS 仍可能承担控制流量和备用路径。

换成没有启动 EasyTier 的手机，若「内网访问」选中 VPS B，应用流量就明确经过 B。这个差别决定了下一篇中两个选择组为什么要分开。

---

**系列导航**　**1. PVE 与 EasyTier** · [2. Clash 分流](/posts/homelab-02-mihomo-lan/) · [3. 泛域名证书](/posts/homelab-03-wildcard-tls/) · [4. Nginx 反代](/posts/homelab-04-nginx-services/) · [5. 家庭导航](/posts/homelab-05-navigation/) · [6. AdGuard Home](/posts/homelab-06-adguard-home/)
