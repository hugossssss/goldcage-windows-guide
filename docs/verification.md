# 验收标准、只读检查命令与验证状态记录

本文件提供一套**纯只读、不修改任何配置**的验收命令，并严格区分本次部署中**实机已验证**、**历史截图确认**与**尚未验证**的项目，方便后续复盘与移机验收。

---

## 一、Windows 电脑端只读验收命令

在运行 Docker Desktop 的同一 Windows 用户下打开 PowerShell，进入 GoldCage 项目根目录后依次执行：

```powershell
Set-Location -LiteralPath "<你的项目目录>\goldcage"

# 1. 检查 Compose 配置语法与容器运行状态
docker compose config --quiet
docker compose ps

# 2. 检查容器内 DNS 配置文件换行符（行尾应为 $，不应出现 ^M$）
docker compose exec -T desktop cat -A /etc/resolv.conf

# 3. 检查容器内域名解析是否正常
docker compose exec -T desktop getent ahostsv4 ipinfo.io

# 4. 检查非特权用户命名空间（Chrome 沙箱前置条件，应输出 USERNS_OK）
docker compose exec -T -u abc desktop unshare -U /usr/bin/echo USERNS_OK

# 5. 运行 GoldCage 官方全面自检（出口 IP / DNS / 时区 / 语言 / 硬件隔离）
docker compose exec -T -u root desktop box-check
```

### 额外手动浏览器核查（在金丝笼桌面 Chrome 内打开）
- `chrome://sandbox`：底部应显示 **`You are adequately sandboxed.`**
- `https://ipinfo.io/json`：核对出口 IP 与你的独享 VPS 一致，时区为 `America/Los_Angeles`
- `https://www.dnsleaktest.com/`（Extended Test）：确认未出现国内运营商 DNS 解析器

> **隐私提醒**：`box-check` 与浏览器检测页会输出公网 IP、主机名和机器标识，仅作本地核对，**切勿将原始输出或完整截图公开**。

---

## 二、手机端纯净环境验收清单

在打开 Claude iOS App 前，使用手机 Safari 访问以下页面核对：

| 检测网址 | 合格标准 |
| :--- | :--- |
| `https://test-ipv6.com` | IPv4 显示你的独享美国洛杉矶 IP；IPv6 显示 **`No IPv6 address detected (0/10)`** |
| `https://ipip.la` | HTTP、`claude.ai`、`claude.com`、WebRTC 出口全部为你的独享美国 IP；浏览器语言 `en-US`；系统时区 `America/Los_Angeles (UTC-08:00)` |

---

## 三、本次实机验证状态总表

以下记录严格按证据级别分类，**不夸大、不推断未发生的步骤**：

### 1. 实机已验证（通过）

| 模块 | 验收项 | 实机验证结果 |
| :--- | :--- | :--- |
| **宿主与 Docker** | Windows 10 + WSL 2 + Docker Desktop（Engine 29.10.2） | 正常运行，D 盘虚拟磁盘迁移目录可见 `docker_data.vhdx` / `ext4.vhdx` |
| **容器运行** | `net` 与 `desktop` 双容器状态 | 均正常运行，桌面入口 `http://127.0.0.1:3000/` 可访问 |
| **DNS 与解析** | `/etc/resolv.conf` 换行与域名解析 | 修复 CRLF 为 LF 后，`getent ahostsv4 ipinfo.io` 正常解析 |
| **Chrome 沙箱** | 用户命名空间与沙箱策略 | `unshare -U` 返回 `USERNS_OK`；桌面启动项无 `--no-sandbox`；`compose.yaml` 与 `profile.json` 哈希核对一致 |
| **金丝笼全项自检** | `box-check` 完整检查 | 国内外双出口均为同一独享美国洛杉矶 IP；DNS 为 `1.1.1.1,8.8.8.8`（纯透明网关无明文代理变量）；时区 `America/Los_Angeles`；语言 `en_US.UTF-8`；无 Wi-Fi/蓝牙/原始 SMBIOS；身份独立随机生成 |
| **手机代理与防泄露** | iPhone + Karing（Shadowsocks 2022 全局模式） | `test-ipv6.com` 显示独享洛杉矶 IP 且 IPv6 为 `0/10`；`ipip.la` 全出口一致、无 WebRTC 泄露、语言 `en-US`、时区 `America/Los_Angeles` |
| **美区礼品卡入账** | 美区 Apple ID + 官方 \$20 礼品卡兑换 | 16 位兑换码在美区 App Store 兑换成功，`Account Balance` 到账 `$20.00` |

### 2. 历史截图确认

| 模块 | 验收项 | 说明 |
| :--- | :--- | :--- |
| **Chrome 沙箱页面** | `chrome://sandbox` | 历史截图确认沙箱状态通过 |
| **DNS 扩展测试** | 第三方 DNS 泄露测试 | 历史截图当次测试仅观察到 Cloudflare 洛杉矶解析器（仅覆盖当次快照） |
| **电脑端 Claude** | 金丝笼 Chrome 访问 `claude.ai` | 历史截图确认 Free plan 账号成功登录并可正常对话 |
| **手机端 Claude** | Claude iOS App 登录 | 历史截图确认成功登录账号，显示 `Free plan` |

### 3. 尚未验证 / 不适用

| 模块 | 状态 | 说明 |
| :--- | :--- | :--- |
| **Claude Pro 最终扣款与权限同步** | **待验证** | 首次订阅触发苹果新号风控 `Purchase Not Completed`，已按官方流程在手机端提交自助审核（`Your request is submitted.`），待苹果审核放行后完成最终 \$20 扣款并验证电脑端 Pro 权限同步 |
| **次月礼品卡自动续费** | **待验证** | 尚未到达首个续费周期 |
| **Claude Desktop 沙箱化** | **未验证** | 本次沙箱补丁仅验证了 Chrome；容器内 Claude Desktop 仍沿用 `--no-sandbox` 启动参数 |
| **`hostrun`（宿主机跨机执行）** | **不适用（Windows）** | 上游 `box-hostrun-setup` 脚本面向 macOS 设计，未在 Windows 宿主机验证 |
| **Windows 一机多开** | **未验证** | 当前仅部署并验证了默认单实例 |
| **Google Play 绑卡订阅路径** | **未验证** | 本次实际走的是美区 Apple App Store 路径，未实机测试安卓 Google Play 扣款流程 |

---

## 四、上传 GitHub 前的安全自检清单

在将本文档目录初始化为 Git 仓库并推送到 GitHub 之前，请务必核对：

- [ ] **只提交纯文档目录**（本目录内的 `README.md` 与 `docs/*.md`），**不要**把 GoldCage 源码目录、`.env`、`proxy/sing-box.json`、Clash 配置文件、`chrome-local/`、备份压缩包或原始截图放进来。
- [ ] **不含任何敏感信息**：无真实服务器 IP、SSH 端口、密码、密钥、订单号、邮箱、姓名、手机号、信用卡尾号、本机真实路径中的隐私用户名。
- [ ] **提交前执行以下检查命令**，逐行确认拟提交的文件列表与改动内容：
  ```powershell
  git status
  git diff --cached --name-only
  git diff --cached
  ```
