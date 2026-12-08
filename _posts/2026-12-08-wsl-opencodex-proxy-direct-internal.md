---
title: WSL 中 OpenCodex 外网走 Mihomo 代理、内网直连配置
description: 通过 systemd 用户服务 Drop-in 保留 HTTP_PROXY/HTTPS_PROXY，用 NO_PROXY 指定内网直连地址，让 OpenCodex 外网走 Mihomo 代理、内网直连，且不影响 WSL 全局代理配置。
date: 2026-12-08 12:00:00 +0800
categories: [教程, WSL]
tags: [WSL, OpenCodex, Mihomo, 代理, NO_PROXY, systemd]
---

在 WSL 中使用 **Mihomo** 代理访问外网时，OpenCodex 连接的 Provider 既有外网服务，也有内网服务（例如局域网里的 NewAPI）。本文给出最终确定的一套配置：**保留原有的 HTTP_PROXY、HTTPS_PROXY，通过 NO_PROXY 指定内网直连地址**，并用 systemd 用户服务 Drop-in 独立管理，避免 OpenCodex 升级覆盖自定义设置。

## 你将完成什么

- 让 OpenCodex 的外网 Provider 走 Mihomo 代理、内网地址直连
- 用 systemd Drop-in 管理网络配置，OpenCodex 升级后配置仍在
- 验证实际进程的环境变量、内网直连与健康接口
- WSL 重启后配置持续生效

## 一、配置目标

-   **访问外网 Provider：走 Mihomo 代理。**
-   **访问内网服务：不走代理，直接连接。**
-   WSL 其他程序继续使用原有 Mihomo 代理。
-   不修改 WSL 全局代理配置。
-   使用 systemd 用户服务 Drop-in 独立管理 OpenCodex 配置，避免 OpenCodex 升级覆盖自定义设置。
-   WSL 重启后配置仍然有效。

本方案只采用一种配置方式：**保留 HTTP_PROXY、HTTPS_PROXY，通过 NO_PROXY 指定内网直连地址。**

> 不要使用清除全部代理变量的 UnsetEnvironment 方案，否则 OpenCodex 的外网请求也不会通过 Mihomo。

## 二、工作原理

WSL 当前通过环境变量配置 Mihomo，例如：

```bash
HTTP_PROXY=http://192.168.0.187:7897
HTTPS_PROXY=http://192.168.0.187:7897
http_proxy=http://192.168.0.187:7897
https_proxy=http://192.168.0.187:7897
```

OpenCodex 启动时继承代理变量后：

- 请求外网地址时，支持代理环境变量的 HTTP 客户端通过 Mihomo 访问。
- 请求命中 NO_PROXY 的内网地址时，支持 NO_PROXY 的 HTTP 客户端直接连接目标地址，不经过 Mihomo。

| 访问目标 | 网络方式 |
|----------|----------|
| 外网 Provider 域名 | Mihomo 代理 |
| 192.168.0.175:3000（NewAPI） | 内网直连 |
| localhost、127.0.0.1 | 本机直连 |
| 其他加入 NO_PROXY 的内网地址 | 内网直连 |

> 注意：NO_PROXY 是否生效，取决于 OpenCodex 使用的 HTTP 客户端是否支持该环境变量。配置后仍需通过实际请求和日志验证。

## 三、配置 OpenCodex 的 systemd Drop-in

### 1. 创建配置目录

在 WSL 中执行：

```bash
mkdir -p ~/.config/systemd/user/opencodex-proxy.service.d
```

不要直接修改 OpenCodex 自动生成的：

```text
~/.config/systemd/user/opencodex-proxy.service
```

升级时该文件可能被重新生成。个人配置应放在 .service.d 目录中。

### 2. 创建 90-network.conf

执行：

```bash
cat > ~/.config/systemd/user/opencodex-proxy.service.d/90-network.conf <<'EOF'
[Service]
Environment="NO_PROXY=localhost,127.0.0.1,::1,192.168.0.175"
Environment="no_proxy=localhost,127.0.0.1,::1,192.168.0.175"
EOF
```

其中：

- 192.168.0.175：当前 NewAPI 所在内网地址。
- localhost,127.0.0.1,::1：本机回环地址。
- NO_PROXY 和 no_proxy 同时设置，兼容读取不同大小写变量的客户端。

如果还有其他需要直连的内网地址，可以追加到两个变量中，以逗号分隔。例如：

```ini
[Service]
Environment="NO_PROXY=localhost,127.0.0.1,::1,192.168.0.175,192.168.0.200"
Environment="no_proxy=localhost,127.0.0.1,::1,192.168.0.175,192.168.0.200"
```

请只填写实际需要直连的内网地址或域名，不要把外网 Provider 加入 NO_PROXY。

### 3. 保留原有自定义配置

如果已有：

```text
~/.config/systemd/user/opencodex-proxy.service.d/override.conf
```

例如：

```ini
[Service]
Environment="OPENCODEX_ENABLE_UNVERIFIED_CODEX_IMPORT=1"
```

可以继续保留，不需要修改。

建议最终目录：

```text
~/.config/systemd/user/opencodex-proxy.service.d/
├── override.conf       # 原有 OpenCodex 自定义功能配置
└── 90-network.conf     # 外网代理、内网绕过代理配置
```

### 4. 移除冲突的旧配置

如果之前创建过下面这个文件：

```text
~/.config/systemd/user/opencodex-proxy.service.d/no-proxy.conf
```

并且内容为：

```ini
[Service]
UnsetEnvironment=HTTP_PROXY HTTPS_PROXY ALL_PROXY NO_PROXY
UnsetEnvironment=http_proxy https_proxy all_proxy no_proxy
```

需要删除它：

```bash
rm -f ~/.config/systemd/user/opencodex-proxy.service.d/no-proxy.conf
```

原因：UnsetEnvironment 会在 systemd 组装服务最终环境时清除指定变量。若清除规则包含 NO_PROXY，那么即使 90-network.conf 设置了 NO_PROXY，最终也会被清除；若清除 HTTP_PROXY、HTTPS_PROXY，外网也无法按预期走 Mihomo。

本方案不应再配置清除代理变量的 UnsetEnvironment。

## 四、重新加载 systemd 配置

执行：

```bash
systemctl --user daemon-reload
```

检查 systemd 是否加载了 Drop-in：

```bash
systemctl --user cat opencodex-proxy.service
```

再检查最终环境配置：

```bash
systemctl --user show opencodex-proxy.service \
  -p Environment \
  -p UnsetEnvironment \
  -p DropInPaths \
  --no-pager
```

预期：

- DropInPaths 中包含 90-network.conf。
- Environment 中保留 HTTP_PROXY、HTTPS_PROXY，并包含内网地址对应的 NO_PROXY、no_proxy。
- UnsetEnvironment 不应清除这些代理变量。

## 五、让新配置应用到 OpenCodex 实际进程

仅执行 daemon-reload 不会改变已经运行进程的环境变量。OpenCodex 还可能复用旧代理进程，因此必须确认旧进程已退出，再让新进程启动。

### 1. 检查当前进程

```bash
echo "===== OpenCodex 相关进程 ====="
pgrep -af 'opencodex|ocx'

echo "===== PID 文件 ====="
cat ~/.opencodex/ocx.pid
```

### 2. 确认并停止旧代理进程

先查看 PID 文件对应的进程：

```bash
PID=$(cat ~/.opencodex/ocx.pid)
ps -fp "$PID"
```

确认它确实是当前 OpenCodex 代理进程后，再优雅停止：

```bash
kill -TERM "$PID"
```

检查旧进程是否退出：

```bash
pgrep -af 'opencodex|ocx'
```

> 不要在没有确认 PID 身份时直接执行 kill。

### 3. 使用新配置启动

确认旧代理进程已退出后执行：

```bash
systemctl --user start opencodex-proxy.service
```

再检查实际进程：

```bash
pgrep -af 'opencodex|ocx'
```

OpenCodex 的启动包装程序可能在真正的代理进程启动后自行退出。因此，systemd 显示 inactive (dead) 不一定代表代理没有运行；需要结合实际进程、PID 文件和健康接口判断。

## 六、验证配置是否生效

### 1. 验证 WSL 全局代理没有改变

```bash
env | grep -i proxy
```

仍应看到原有 Mihomo 代理，例如：

```text
http_proxy=http://192.168.0.187:7897
https_proxy=http://192.168.0.187:7897
HTTP_PROXY=http://192.168.0.187:7897
HTTPS_PROXY=http://192.168.0.187:7897
```

这说明 WSL 全局代理没有受到影响。

### 2. 验证 OpenCodex 实际进程环境

```bash
PID=$(cat ~/.opencodex/ocx.pid)

echo "OpenCodex PID=$PID"

tr '\0' '\n' < /proc/$PID/environ \
  | grep -iE '^(HTTP_PROXY|HTTPS_PROXY|ALL_PROXY|NO_PROXY|http_proxy|https_proxy|all_proxy|no_proxy)='
```

预期至少包含：

```text
HTTP_PROXY=http://192.168.0.187:7897
HTTPS_PROXY=http://192.168.0.187:7897
NO_PROXY=localhost,127.0.0.1,::1,192.168.0.175
no_proxy=localhost,127.0.0.1,::1,192.168.0.175
```

如果 /proc/<PID>/environ 不存在，说明 PID 文件可能指向旧进程或无效 PID。先通过 pgrep -af 'opencodex|ocx' 找到当前实际代理进程，再检查其环境。

### 3. 验证内网 NewAPI 直连

下面的命令只用于验证内网连接是否可达，并强制 curl 不使用代理：

```bash
curl --noproxy '*' -sS \
  http://192.168.0.175:3000/v1/models \
  -H "Authorization: Bearer 你的NewAPI_KEY"
```

预期返回模型列表及 HTTP 成功响应。

> 注意：这条命令验证的是 WSL 到 NewAPI 的直连能力，并不能单独证明 OpenCodex 的 HTTP 客户端遵守了 NO_PROXY。还应结合 OpenCodex 的实际 Provider 请求和日志验证。

### 4. 验证 OpenCodex 健康接口

```bash
curl http://127.0.0.1:10100/healthz
```

### 5. 查看 OpenCodex 日志

```bash
tail -n 100 ~/.opencodex/service.log
```

如果模型发现失败，结合日志进一步区分网络、认证、Provider 接口或模型发现逻辑问题。

## 七、WSL 重启后的验证

在 Windows PowerShell 中执行：

```powershell
wsl --shutdown
```

重新打开 WSL 后，依次检查：

1. env | grep -i proxy：WSL 全局 Mihomo 代理仍存在。
2. systemctl --user cat opencodex-proxy.service：确认 90-network.conf 已加载。
3. pgrep -af 'opencodex|ocx'：确认实际 OpenCodex 进程存在。
4. 检查 /proc/<PID>/environ：确认进程保留代理变量和内网绕过名单。
5. curl http://127.0.0.1:10100/healthz：确认 OpenCodex API 正常。

## 八、最终配置与效果

最终只保留：

```text
~/.config/systemd/user/opencodex-proxy.service.d/
├── override.conf
└── 90-network.conf
```

90-network.conf：

```ini
[Service]
Environment="NO_PROXY=localhost,127.0.0.1,::1,192.168.0.175"
Environment="no_proxy=localhost,127.0.0.1,::1,192.168.0.175"
```

不要保留会清除代理变量的 no-proxy.conf。

| 项目 | 最终效果 |
|------|----------|
| WSL 其他程序访问外网 | Mihomo 代理 |
| OpenCodex 访问外网 Provider | Mihomo 代理 |
| OpenCodex 访问 192.168.0.175 | 内网直连 |
| OpenCodex 访问 localhost | 本机直连 |
| WSL 全局代理配置 | 不修改 |
| OpenCodex 自定义功能配置 | 保留 |
| WSL 重启后配置 | 持续生效 |

**最终原则：保留 HTTP_PROXY 和 HTTPS_PROXY，只通过 NO_PROXY 指定需要直连的内网地址。这样外网走 Mihomo，内网不走代理，且不影响 WSL 其他程序。**
