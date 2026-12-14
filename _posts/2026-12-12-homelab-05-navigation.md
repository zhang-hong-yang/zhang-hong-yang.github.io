---
title: HomeLab 实践（五）用一份 JSON 维护家庭服务导航页
description: 比较 Homepage、Homer 和静态页，用 Nginx 托管支持搜索与分类的导航，并演示如何增加第十一个入口和回滚错误清单。
date: 2026-12-12 13:00:00 +0800
categories: [教程, HomeLab]
tags: [Nginx, JavaScript, JSON, 导航页]
order: 50
---

十个服务都接入 HTTPS 以后，最常遇到的问题变成了「电子书那个地址叫 book 还是 calibre」。域名可以放进书签，但在手机、Mac 和多台电脑之间同步、分类、改名都需要维护。于是我做了一个家庭导航页。

我给它定了一个验收条件。下次加第十一个应用时，只改一份清单，刷新就能看到新的卡片和分类。页面打开时也不应该逐个请求管理后台。

## 一、选 Homepage、Homer 还是自己写

| 方案 | 适合的需求 | 要维护的内容 |
| --- | --- | --- |
| [Homepage](https://gethomepage.dev/) | 展示应用状态、服务数据和组件 | 部署应用，按需维护服务集成和凭据 |
| [Homer](https://github.com/homer-dashboard/homer) | 希望直接使用现成静态导航 | 静态资源和 YAML 配置 |
| 自写静态页 | 只需要可搜索、可分类的 HTTPS 入口 | Nginx 网站目录和 JSON 清单 |

如果想显示 PVE 正在运行的虚拟机数量、媒体库中有多少影片，我会优先评估 Homepage。现在已有 Nginx 和证书，目标只是快速找到入口。我选择把网页放在同一台主机上，无需额外容器、数据库或后台 API 密钥。

实际页面还有插画、时间、深浅色模式和列表视图。下面是保留相同清单格式的精简实现，包含搜索、分类、图标占位和手机布局。示例中的域名、地址均已替换。

## 二、把导航页放进现有 Nginx

沿用第 4 篇中的 `00-home.conf` 和 `home-tls.inc`。导航地址选 `nav.home.example.com`，确认它解析到 `172.23.40.20`，并且客户端能通过家庭局域网或已有的回家路由访问它。

```bash
install -d -m 0755 /var/www/home-nav/icons
```

创建 `/etc/nginx/conf.d/30-nav.conf`。静态站点只需要共用的 TLS 和来源限制，不需要配置反代目标。

```nginx
server {
    listen 172.23.40.20:80;
    server_name nav.home.example.com;
    access_log /var/log/nginx/access.log home_no_args;
    if ($home_client = 0) { return 403; }
    return 308 https://nav.home.example.com$request_uri;
}

server {
    listen 172.23.40.20:443 ssl;
    server_name nav.home.example.com;
    include /etc/nginx/home-tls.inc;
    root /var/www/home-nav;
    index index.html;
    charset utf-8;
    add_header Content-Security-Policy "default-src 'self'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'" always;
    add_header X-Content-Type-Options nosniff always;
    add_header Referrer-Policy no-referrer always;

    location / {
        expires -1;
        try_files $uri $uri/ =404;
    }
    location = /services.json {
        etag off;
        if_modified_since off;
        expires -1;
    }
    location ~ /\. { deny all; }
}
```

确认主配置加载了 `mime.types`，使 CSS、JavaScript 和 JSON 返回正确的类型。网站目录只放允许访问者读取的内容。运维手册、旧配置、备份、证书私钥都留在目录外。

## 三、用 JSON 表示十个服务

创建 `/var/www/home-nav/services.json`。`host` 只填一级子域名前缀，前端统一拼接 `https://` 和 `.home.example.com/`。这样换后端 IP 或端口时，导航不需要跟着改。

```json
[
  {"name":"Emby","host":"emby","desc":"媒体中心","group":"影音阅读"},
  {"name":"Jellyfin","host":"jellyfin","desc":"家庭影院","group":"影音阅读"},
  {"name":"Calibre-Web","host":"book","desc":"电子书库","group":"影音阅读"},
  {"name":"CloudDrive2","host":"clouddrive2","desc":"云盘挂载","group":"文件与工具"},
  {"name":"File Browser","host":"file","desc":"文件管理","group":"文件与工具"},
  {"name":"Fava","host":"fava","desc":"个人记账","group":"文件与工具"},
  {"name":"青龙面板","host":"ql","desc":"定时任务","group":"文件与工具"},
  {"name":"Portainer","host":"portainer","desc":"容器管理","group":"系统管理"},
  {"name":"Proxmox VE","host":"pve","desc":"虚拟化平台","group":"系统管理"},
  {"name":"OpenWrt","host":"wrt","desc":"路由管理","group":"系统管理"}
]
```

`name`、`host`、`group` 必填。`desc` 和 `icon` 可选。把可信图标放在网站的 `icons/` 下，然后在相应记录中加入 `"icon":"emby.png"`。缺失图标时用应用名称的首字符占位。图标从本站加载，浏览器无需把家庭应用清单发送给外部图标服务。

## 四、创建页面和样式

将下面三个文件放进 `/var/www/home-nav/`。保持脚本和样式独立，便于使用上面的内容安全策略。

### 1. index.html

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>HomeLab 家庭导航</title>
  <link rel="stylesheet" href="/home.css">
  <script src="/home.js" defer></script>
</head>
<body>
  <main>
    <h1>家庭服务</h1>
    <input id="find" type="search" placeholder="搜索应用或域名"
           aria-label="搜索应用或域名" autocomplete="off">
    <nav id="groups" aria-label="应用分类"></nav>
    <div id="apps"></div>
    <p id="notice" role="status">正在读取清单…</p>
  </main>
</body>
</html>
```

### 2. home.css

```css
* { box-sizing: border-box; }
body { margin: 0; background: #f5f8f7; color: #193633; font: 16px/1.6 system-ui, sans-serif; }
main { width: min(92%, 1080px); margin: 6vh auto; }
input, button { font: inherit; border: 1px solid #cededa; border-radius: 10px; background: white; }
input { width: 100%; padding: 12px 16px; }
nav { display: flex; flex-wrap: wrap; gap: 8px; margin: 22px 0; }
button { padding: 6px 14px; color: inherit; cursor: pointer; }
button[aria-pressed="true"] { background: #11665b; color: white; }
#apps { display: grid; gap: 14px; grid-template-columns: repeat(auto-fit, minmax(min(100%, 185px), 1fr)); }
a { color: inherit; text-decoration: none; background: white; border-radius: 15px; padding: 18px; overflow-wrap: anywhere; }
a:hover, :focus-visible { outline: 2px solid #218675; }
b { display: grid; place-items: center; width: 40px; height: 40px; background: #e0f1eb; border-radius: 10px; margin-bottom: 12px; }
img { width: 40px; height: 40px; object-fit: contain; }
small { display: block; color: #536d68; }
@media (max-width: 550px) {
  #apps { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px; }
  a { padding: 12px; }
}
```

### 3. home.js

部署时把 `suffix` 改成自己的服务域。清单中的名称和说明以文本方式写入页面。链接只接受单个合法的子域名前缀，避免把任意 URL 直接当作站点入口。

```javascript
const suffix = "home.example.com";
const find = document.getElementById("find");
const groups = document.getElementById("groups");
const apps = document.getElementById("apps");
const notice = document.getElementById("notice");

async function start() {
  const response = await fetch("/services.json", {cache: "no-store"});
  if (!response.ok) throw Error("manifest");
  const data = await response.json();
  const valid = item =>
    typeof item?.host === "string" &&
    /^[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?$/.test(item.host) &&
    typeof item.name === "string" && item.name.trim() &&
    typeof item.group === "string" && item.group.trim();
  if (!Array.isArray(data) || !data.length || !data.every(valid) ||
      new Set(data.map(item => item.host)).size !== data.length) {
    throw Error("invalid service");
  }

  const cards = data.map(({name, host, desc, group, icon}) => {
    const domain = host + "." + suffix;
    const link = document.createElement("a");
    link.href = "https://" + domain + "/";
    link.target = "_blank";
    link.rel = "noopener noreferrer";
    link.title = domain;
    const badge = document.createElement("b");
    badge.textContent = Array.from(name)[0].toUpperCase();
    if (icon && /^[a-z0-9_-]+\.(png|webp|svg|ico)$/i.test(icon)) {
      const image = new Image();
      image.alt = "";
      image.onload = () => badge.replaceChildren(image);
      image.src = "/icons/" + icon;
    }
    const label = document.createElement("strong");
    label.textContent = name;
    const detail = document.createElement("small");
    detail.textContent = desc || domain;
    link.append(badge, label, detail);
    apps.append(link);
    return {link, group, text: [name, domain, desc, group].join(" ").toLowerCase()};
  });

  let active = "";
  function filter() {
    let count = 0;
    const query = find.value.trim().toLowerCase();
    for (const card of cards) {
      card.link.hidden = (active && active !== card.group) || !card.text.includes(query);
      if (!card.link.hidden) count++;
    }
    for (const button of groups.children) {
      button.setAttribute("aria-pressed", button.value === active);
    }
    notice.textContent = count ? "" : "没有匹配的应用";
  }
  for (const group of ["", ...new Set(data.map(item => item.group))]) {
    const button = document.createElement("button");
    button.value = group;
    button.textContent = group || "全部应用";
    button.onclick = () => { active = group; filter(); };
    groups.append(button);
  }
  find.oninput = filter;
  filter();
}

start().catch(() => {
  notice.textContent = "清单加载失败，请检查 services.json 后刷新。";
});
```

首次安装后执行 `nginx -t && systemctl reload nginx`。访问 `https://nav.home.example.com/`，先确认出现十张卡片，再搜索 `book`、`电子书` 和 `pve`。若样式或脚本没有加载，查看浏览器中对应请求的 HTTP 状态、内容类型和内容安全策略提示。

## 五、加第十一个服务时怎么改

假设已经为音乐服务配置好 `music.home.example.com` 并验证登录页可达。以下命令只更新导航，先备份，再检查重复项，最后在同一文件系统内替换清单。示例使用 Python 3 标准库。

```bash
python3 - <<'PY'
import json
import os
import shutil
import tempfile
from pathlib import Path

src = Path("/var/www/home-nav/services.json")
rows = json.loads(src.read_text(encoding="utf-8"))
item = {"name": "音乐库", "host": "music", "group": "音乐", "desc": "家庭音乐"}
if any(row["host"] == item["host"] for row in rows):
    raise SystemExit("此域名已经在清单中")
backup = Path(tempfile.mkdtemp(prefix="nav-", dir="/root")) / "services.json"
shutil.copy2(src, backup)
print("原清单已备份到", backup)
rows.append(item)
with tempfile.NamedTemporaryFile(mode="w", dir=src.parent, prefix=".nav-",
                                 encoding="utf-8", delete=False) as tmp:
    json.dump(rows, tmp, ensure_ascii=False, indent=2)
    tmp.write("\n")
os.chmod(tmp.name, 0o644)
os.replace(tmp.name, src)
PY
```

刷新页面后应新增「音乐」分类和「音乐库」卡片。没有图标时显示「音」。若选错了域名，用 `install -m 0644 备份文件的完整路径 /var/www/home-nav/services.json` 恢复刚才输出的备份即可。

## 六、哪些操作需要重载

| 变更 | 需要做什么 |
| --- | --- |
| 新增分类、调整顺序、改图标 | 更新清单或静态文件，刷新网页 |
| 现有应用迁移到另一个 IP | 改回源地址，检查配置并重载 Nginx，域名不变时保留原卡片 |
| 接入一个全新的子域名 | 核对 DNS、证书范围、反代和访问权限，再加入清单 |
| 下线一个服务 | 移除卡片，并按需要停用反代及后端 |

导航只列出选中的入口。删除一张卡片不会阻止知道地址的人直接访问该服务。把真正的访问限制留在 Nginx、网络路由和应用认证中，清单才能始终保持简单。

---

**系列导航**　[1. PVE 与 EasyTier](/posts/homelab-01-easytier-pve/) · [2. Clash 分流](/posts/homelab-02-mihomo-lan/) · [3. 泛域名证书](/posts/homelab-03-wildcard-tls/) · [4. Nginx 反代](/posts/homelab-04-nginx-services/) · **5. 家庭导航** · [6. AdGuard Home](/posts/homelab-06-adguard-home/)
