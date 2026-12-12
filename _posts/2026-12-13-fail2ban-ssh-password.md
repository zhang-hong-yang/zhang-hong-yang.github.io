---
title: Linux 使用 Fail2ban 防护 SSH：自动封禁、日志查看与手动解封
description: 在 Debian 和 Ubuntu 上用 Fail2ban 读取 systemd journal，只统计 SSH 密码认证失败，10 分钟内累计 5 次后用 nftables 封禁来源 IP 24 小时。
date: 2026-12-13 00:01:00 +0800
categories: [教程, Linux]
tags: [Linux, SSH, Fail2ban, nftables, systemd]
---

同一个 IP 先后尝试 `root`、`admin` 和几个不存在的用户，每个用户名只试一次。这样的记录该怎么统计？

我的做法是按来源 IP 累计。只要同一地址在 10 分钟内出现 5 条 SSH 的 `Failed password` 日志，就禁止它访问 SSH 端口 24 小时。换用户名继续尝试也会累计，网站的 80 和 443 端口不受这条规则影响。

这里选用一个范围很窄的过滤器。一次登录过程可能同时出现 `Invalid user`、PAM 认证失败和 `Failed password`，只取最后一种记录，方便对照日志核算次数。如果主机已经关闭密码登录，这条规则能匹配的事件就很少，建议保留发行版自带的 `sshd` 过滤器，不必为了测试重新开放密码登录。

## 一、先核对 SSH 端口和日志

以下以使用 systemd、nftables 的 Debian / Ubuntu 主机为例。远程操作前保留当前 SSH 会话，确认可以使用云控制台登录。多人共用公司或家庭出口时，封禁一个公网 IP 会同时影响这个出口下的其他人。

```bash
sudo ss -lntp | grep -E 'sshd|systemd'
sudo journalctl -u ssh.service --since '1 day ago' -g 'Failed password' -n 10
```

如果服务单元叫 `sshd.service`，将全文的 `ssh.service` 换成实际名称。检查日志时尤其注意两个端口的区别：

```text
Dec 13 09:15:02 vps sshd[1234]: Failed password for invalid user demo from 192.0.2.10 port 51842 ssh2
```

这里的 `51842` 是客户端的临时源端口。Fail2ban 要配置的是服务器实际监听的端口，下面用 `22` 举例。若 SSH 监听 `2222`，就把配置中的 `port` 改成 `2222`。

```bash
sudo apt update
sudo apt install fail2ban python3-systemd nftables
sudo fail2ban-client status
sudo ls /etc/fail2ban/action.d/nftables.conf
```

安装后先看已有的 jail。一个 jail 把日志来源、匹配规则和封禁动作组合在一起。下面修改已有的 `sshd` jail，原先依赖默认过滤器识别的其他失败类型将不再由它统计。已有自定义配置请先备份，并检查 `/etc/fail2ban/jail.local` 和 `jail.d/` 下是否存在同名配置。

## 二、只匹配 Failed password

新建 `/etc/fail2ban/filter.d/sshd-password-only.conf`：

```ini
[INCLUDES]
before = common.conf

[Definition]
_daemon = sshd(?:-session)?
failregex = ^%(__prefix_line)sFailed password for (?:invalid user )?.+? from <HOST> port \d+ ssh2(?: \[preauth\])?\s*$
ignoreregex =
journalmatch = _SYSTEMD_UNIT=ssh.service
```

`%(__prefix_line)s` 使用 Fail2ban 的公共日志前缀规则。`<HOST>` 从 `from` 后面提取来源地址，后面继续匹配端口和行尾。`sshd` 和 `sshd-session` 两种进程名都能匹配。

先用三行样例验证过滤器，不需要在自己的 SSH 连接上连续输错密码：

```bash
sample=$(mktemp)
cat > "$sample" <<'EOF'
Dec 13 09:15:01 vps sshd[1234]: Invalid user demo from 192.0.2.10 port 51842
Dec 13 09:15:02 vps sshd[1234]: Failed password for invalid user demo from 192.0.2.10 port 51842 ssh2
Dec 13 09:15:03 vps sshd[1235]: Failed password for alice from 2001:db8::10 port 51843 ssh2
EOF
sudo fail2ban-regex "$sample" /etc/fail2ban/filter.d/sshd-password-only.conf --print-all-matched
rm -- "$sample"
```

预期是 2 条匹配、1 条未匹配。第一条只说明用户名不存在，后两条分别是 IPv4 和 IPv6 来源的密码失败。

再用本机的 journal 验证真实日志格式：

```bash
sudo fail2ban-regex systemd-journal /etc/fail2ban/filter.d/sshd-password-only.conf \
  --journalmatch='_SYSTEMD_UNIT=ssh.service'
```

如果样例能匹配，真实日志却匹配不到，先用 `journalctl -u ssh.service -g 'Failed password' -n 1 -o verbose` 核对 `_SYSTEMD_UNIT`、`SYSLOG_IDENTIFIER` 和 `MESSAGE`。没有密码失败记录时，匹配数为零是正常的。

## 三、设置 10 分钟 5 次，封禁 24 小时

新建 `/etc/fail2ban/jail.d/sshd-password-only.local`：

```ini
[sshd]
enabled = true
backend = systemd
filter = sshd-password-only
port = 22
protocol = tcp
usedns = no
maxretry = 5
findtime = 10m
bantime = 24h
banaction = nftables
```

`backend = systemd` 直接读取 journal，日志范围由过滤器的 `journalmatch` 指定，无须再填 `logpath`。`nftables.conf` 默认使用 `multiport`，将封禁范围限定在配置的端口上。若 SSH 同时监听两个端口，可以写 `port = 22,2222`。

假设一个地址在 09:00、09:02、09:04、09:06、09:08 各失败一次，第五次就达到阈值。如果前四次相同，第五次到 09:11 才发生，09:00 的记录已离开最近 10 分钟的窗口，此时只累计了四次。

先检查语法，检查通过后启动服务并加载配置：

```bash
sudo fail2ban-client -t &&
  sudo systemctl enable --now fail2ban &&
  sudo fail2ban-client reload
```

再确认运行中的参数：

```bash
sudo fail2ban-client status sshd
sudo fail2ban-client get sshd journalmatch
sudo fail2ban-client get sshd maxretry
sudo fail2ban-client get sshd findtime
sudo fail2ban-client get sshd bantime
sudo fail2ban-client get sshd actions
```

三个数值应依次为 `5`、`600`、`86400`，后两项的单位是秒。后续只修改这个 jail 时，可以用 `sudo fail2ban-client -t && sudo fail2ban-client reload sshd`。

## 四、从登录日志查到防火墙规则

排查时按顺序回答三个问题：SSH 记录了失败吗？Fail2ban 做出了封禁决定吗？内核里有对应的规则吗？

### SSH 收到了哪些失败请求

```bash
sudo journalctl -u ssh.service --since '1 hour ago' -g 'Failed password'
```

用时间和来源 IP 对照。`status sshd` 里的 `Total failed` 是整个 jail 的累计统计，不能拿它当作某个 IP 在最近 10 分钟内的失败次数。

### 哪些地址还在封禁中

```bash
sudo fail2ban-client status sshd
sudo fail2ban-client get sshd banip --with-time
```

支持 `--with-time` 的版本会显示封禁起止时间。旧版本可以去掉这个参数，再从日志查找 `Ban` 和 `Unban` 事件。

```bash
sudo fail2ban-client get logtarget
sudo grep -E '\[sshd\] (Ban|Unban) ' /var/log/fail2ban.log | tail -n 30
```

SSH 日志和 Fail2ban 自己的日志可以写到不同位置。如果 Fail2ban 输出到 systemd journal，改用：

```bash
sudo journalctl -u fail2ban.service --since '1 day ago' -g '\[sshd\] (Ban|Unban) '
```

### nftables 里有没有对应的地址

```bash
sudo nft list table inet f2b-table
```

默认的 nftables 动作通常在第一次封禁时才创建表。刚启动时查不到表，可以先用文档示例地址测试动作：

```bash
sudo fail2ban-client set sshd banip 192.0.2.10
sudo nft list table inet f2b-table
sudo fail2ban-client set sshd unbanip 192.0.2.10
```

检查集合里有没有 `192.0.2.10`，以及引用它的规则是否匹配实际 SSH 目标端口。手动封禁能验证防火墙动作，日志匹配还要看前面的 `fail2ban-regex` 结果。

## 五、误封后手动解封

从保留的管理会话或云控制台登录，先确认被封的是哪个公网出口地址，再替换下面的示例 IP：

```bash
sudo fail2ban-client get sshd banip
sudo fail2ban-client set sshd unbanip 192.0.2.10
sudo fail2ban-client status sshd
```

解封后另开一个终端验证登录，确认成功再退出管理会话。手动解封不会把该地址加入白名单。如果某台机器还在用旧密码运行定时任务，同一个 IP 很快就可能再次被封。

不要为了清除一个地址执行 `nft flush ruleset`。这会清空整套 nftables 规则，影响主机上的其他服务。

## 参考资料

- [Fail2ban 的 jail 配置与参数说明](https://manpages.debian.org/trixie/fail2ban/jail.conf.5.en.html)
- [Fail2ban 默认 SSH 过滤器](https://github.com/fail2ban/fail2ban/blob/master/config/filter.d/sshd.conf)
- [Fail2ban 的 nftables 动作定义](https://github.com/fail2ban/fail2ban/blob/master/config/action.d/nftables.conf)
