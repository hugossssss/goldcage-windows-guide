# 从零开始完整部署指南（Windows + 独享 VPS + iOS 订阅）

本指南面向**没有 Linux 基础的新手**，按照真实部署顺序拆分为 6 个阶段。请严格按顺序操作，避免跳步导致环境泄露。

---

## 阶段一：准备 Windows 基础环境

### 1. 硬件与系统要求
- **操作系统**：Windows 10 / 11 64 位（AMD64），需已启用 **WSL 2**。
- **内存**：建议 **16 GB 及以上**（Docker 容器默认限制 6 GB 内存，空闲占用极低）。
- **磁盘空间**：至少预留 **15 GB 以上**可用空间（GoldCage 镜像约 5.7 GB）。
- **基础工具**：已安装 Git（用于克隆项目）和 Chrome / Edge 浏览器。

### 2. 检查 WSL 2 状态
按 `Win + R` 输入 `powershell` 回车，运行：
```powershell
wsl --status
```
确认默认版本为 **`2`** 且已安装 Linux 发行版（如 `Ubuntu-24.04`）。如未安装，运行 `wsl --install` 并按提示重启电脑。

### 3. 安装并启动 Docker Desktop
1. 前往 [Docker Desktop 官网](https://www.docker.com/products/docker-desktop/) 下载 **Windows (AMD64)** 官方安装包（`Docker Desktop Installer.exe`）。
2. 双击安装，配置页保持默认推荐项：
   - 选中 **`Per-user installation (Recommended)`** + **`WSL 2`**
   - 勾选 **`Add shortcut to desktop`**
3. 安装完成后按提示重启或注销电脑。
4. 打开桌面上的 **Docker Desktop**：
   - 协议页点击 **`Accept（接受）`**；
   - 登录页点击 **`Continue without signing in（不登录继续）`** 跳过；
   - 问卷页点击 **`Skip（跳过）`**；
   - 等待左下角状态条变成绿色 **`Engine running`**。

### 4. （可选）将 Docker 虚拟磁盘迁移到 D 盘
如果 C 盘空间紧张，建议在拉取镜像前迁移 Docker 虚拟磁盘：
1. 打开 Docker Desktop → 右上角齿轮 **`Settings（设置）`** → **`Resources（资源）`** → **`Advanced（高级）`** / **`VM resources`** → **`Disk image location`**；
2. 选择 D 盘目录（例如 `D:\DockerData\DockerDesktopWSL`）；
3. 点击 **`Apply & Restart Engine（应用并重启引擎）`**，重启后复核路径生效（可在目标目录看到 `docker_data.vhdx` 和 `ext4.vhdx`）。
   - *说明：此设置仅迁移 Docker 虚拟磁盘数据，项目源码路径不受影响。*

---

## 阶段二：选购独享海外 VPS 并部署代理服务端

### 1. VPS 选购原则（避坑要点）
- **不要买共享机场**，也**不要在第三方平台买所谓“纯净住宅 IP”**（极易连坐风控）。
- **地区**：优先选择 **美国西海岸（洛杉矶）**，与 GoldCage 默认时区（`America/Los_Angeles`）完全对齐。**严禁选择香港、澳门等 Anthropic 不支持地区**。
- **线路**：如果不想额外折腾中转，选择带 **国内三网优化线路（如电信 CN2 GIA / 联通 9929 / 移动 CMIN2）** 的独享 IP 服务器。
- **配置**：基础入门款（1 核 CPU / 1 GB 内存 / 100 Mbps / 1000 GB 月流量）即可完全满足个人使用，**首次购买建议选月缴**（优先选支持 24 小时退款的商家，方便先测速验 IP）。
- **操作系统**：务必选择 **`Debian 12.0`**（轻量稳定、教程兼容性最好，不要选冷门发行版）。

### 2. SSH 登录与安全初始化
在商家后台等待实例变为“运行中”后，记录公网 IP、SSH 端口与初始 root 密码（**切勿截图公开**）：
```powershell
ssh -p <SSH_PORT> root@<VPS_IP>
```
- 首次连接提示 `yes/no` 时输入 `yes` 回车；
- 粘贴密码时屏幕**不会显示任何字符或星号**，直接回车即可；
- 建议登录后立即使用 `passwd` 命令修改默认 root 密码。

### 3. 部署代理服务端与验证 IP 归属地
- 本次实机采用的组合为：**Debian 12 + `sing-box` + Shadowsocks 2022（`2022-blake3-aes-128-gcm`，端口 `443`）**。服务端具体配置、端口与认证密钥请单独妥善保存在本机，不要上传公开仓库。
- 部署完成后，在本地终端确认该公网 IP 的归属地与时区：
  ```powershell
  curl.exe -sS "https://ipinfo.io/<VPS_IP>/json"
  ```
  核对返回的 `country` 为 `US`、`timezone` 为 `America/Los_Angeles`。

---

## 阶段三：配置 Windows 本地代理客户端（Clash Verge）

1. 安装开源代理客户端 **Clash Verge Rev**（或其他支持 HTTP + SOCKS5 混合端口的客户端，如 v2rayN / Karing）。
2. 导入你独自保管的美国洛杉矶 VPS 节点配置（例如命名为 `US-LosAngeles-VPS`）。
3. 核对并完成以下 3 项关键设置：
   - **混合端口（Mixed Port）**：记下实际监听端口（本次实机为 **`7897`**，同时支持 HTTP 和 SOCKS5）。
   - **代理模式**：切换为 **`全局（Global）`**，并在 **`GLOBAL`** 分组下手动选中你的独享 VPS 节点（**不要选 `DIRECT` 或自动测速切换**）。
   - **容器连接权限**：确保宿主机防火墙允许 Docker 通过 `host.docker.internal:<端口>` 访问该端口；如开启 `Allow LAN（允许局域网连接）`，请确保仅限本地可信网络，不要暴露到公网。
4. *说明*：GoldCage 容器直接连 Clash 的混合端口出网，**不依赖** Clash Verge 的“系统代理”或“TUN 虚拟网卡”开关；但若宿主机同时开启其他 VPN，可能干扰路由，建议关闭无关 VPN。

---

## 阶段四：下载并首次启动 GoldCage（金丝笼）

### 1. 克隆开源项目
打开 PowerShell，将项目克隆到本地工作目录（可替换为任意不含中文和空格的路径）：
```powershell
git clone https://github.com/jidouqie/goldcage.git "<你的项目目录>\goldcage"
```

### 2. 若拉取镜像受阻，为 Docker Desktop 配置代理
如果后续构建时拉取 `ghcr.io` / `lscr.io` 镜像缓慢或失败：
- 打开 Docker Desktop → `Settings（设置）` → `Resources（资源）` → `Proxies（代理）`；
- 勾选手动代理，填入 `http://127.0.0.1:7897`（按你实际混合端口填写）→ 点击 `Apply & restart`。

### 3. 运行 Windows 一键启动脚本
1. 进入 `<你的项目目录>\goldcage\windows\`，双击运行 **`start.bat`**。
2. 按命令行向导提示依次输入：
   - **上游代理端口**：输入你 Clash Verge 的实际混合端口（例如 **`7897`**；注意向导默认显示 `7890`，必须改成你自己的实际端口）。脚本会当场测试连通性。
   - **数据目录**：首次建议直接按回车，选择 **Docker 内部存储**（用户资料挂载在容器 `/config` 下，数据卷名 `desktop_config`，且设为 `external: true` 防误删）。
3. 等待首次拉取并构建镜像（约 5.7 GB，视网速需几分钟）。
4. 启动完成后，在 Windows 浏览器打开：
   ```text
   http://127.0.0.1:3000/
   ```
   > 必须使用 `127.0.0.1` 或 `localhost` 打开，使用其他局域网 IP 访问 HTTP 会因浏览器安全上下文限制报错。

### 4. 首次验收（必做）
登录 Claude 之前，请先执行 **[验收标准与验证状态](docs/verification.md)** 中的检查步骤（及双击 `windows\check.bat`），确认：
- 国内外出口 IP 完全一致（均为你的独享洛杉矶 IP）；
- DNS 解析正常（若遇到 `DNS_PROBE_FINISHED_BAD_CONFIG`，参见 [常见故障与解决方案](docs/troubleshooting.md#二容器内-dns-解析失败与-crlf-换行修复)）；
- 时区为 `America/Los_Angeles`，语言为 `en_US.UTF-8`；
- 如 Chrome 报沙箱异常，参见 [Chrome 沙箱修复与回退](docs/troubleshooting.md#三chrome-沙箱报错修复与回退)。

---

## 阶段五：搭建干净 iPhone 纯净环境（用于订阅）

### 1. 设备与系统前置要求
- 使用一台**从未登录过被封 Claude 账号**的干净 iPhone（**必须支持升级到 iOS 17 及以上**，因为官方 Claude iOS App 要求 iOS 17+）。
- 如为长期闲置的旧手机，先升级系统并检查 `设置 → 通用 → 日期与时间` 确保日期正确。

### 2. 获取美区 Apple ID（最稳做法：国区 ID 改美区）
苹果对在代理环境下网页直接新建“美区新号”风控极严（易报 `无法验证你的身份`）。最稳的方法是将一个**闲置国区 Apple ID 改为美区**：
1. 准备一个余额为 0、无生效订阅、未加入家庭共享的国区 Apple ID；
2. 用电脑浏览器（**国内直连，不要开代理**）登录 [account.apple.com](https://account.apple.com/)；
3. 进入 **`个人信息`** → **`国家或地区`** → **`更改国家或地区`** → 选择 **`美国（United States）`**；
4. 付款方式保持 **`无（None）`**，账单地址填写**美国免税州地址**（推荐俄勒冈州 Oregon，0% 消费税）：
   - 街道：`1000 SW Broadway`
   - 城市：`Portland`
   - 州：`Oregon (OR)`
   - 邮编：`97205`
   - 电话：`503` + `2241234`（10 位美国区号格式）
5. 保存后即成为正规美区 Apple ID。

### 3. 在 iPhone 的 App Store 登录并下载软件
> **关键提醒**：**仅在 `App Store` App 内切换美区账号**，不要去系统 `设置` 顶部退出 iCloud，以免影响手机本地数据。

1. 打开 **`App Store`** → 右上角头像 → 滑到底部退出原账号 → 登录美区 Apple ID（此时国内网络直连即可，无需开梯子）；
2. 搜索并下载以下 2 个免费 App（下载完先**不要打开 Claude**）：
   - **`Karing`**（蓝色链条图标，开发者 `Supernova Nebula LLC`；**注意避开搜索结果顶部的商业 VPN 广告位**）
   - **`Claude`**（Anthropic 官方出品）

### 4. 将电脑独享节点生成二维码并扫码导入 Karing
由于 Clash Verge 不自带节点二维码按钮，可在电脑上运行如下脱敏脚本，把你本机的 Shadowsocks 节点临时转成二维码图片供手机扫码（仅在本地生成，用完请删除二维码图片）：

```python
import base64, urllib.parse, qrcode

# 按你本机实际节点信息填写（切勿提交到公开仓库）
name = "US-LosAngeles-VPS"
server = "<VPS_IP>"
port = 443
cipher = "2022-blake3-aes-128-gcm"
password = "<你的节点密码>"

userinfo = base64.urlsafe_b64encode(f"{cipher}:{password}".encode()).decode().rstrip("=")
uri = f"ss://{userinfo}@{server}:{port}#{urllib.parse.quote(name)}"
qrcode.make(uri, box_size=10, border=4).save("us_vps_qr.png")
print("已生成 us_vps_qr.png，扫码后请删除")
```

在手机上配置 **`Karing`**：
1. 首次打开按引导完成初始化；到 **`预置[自定义分流组]`** 页面时，务必**关闭 `苹果服务 -> 直连`**，确保苹果商店流量也走你的美国节点。
2. 点 **`+ 添加配置`** → **`扫描二维码`** 扫电脑屏幕上的二维码并保存。
3. 主界面将模式切为 **`全局（Global）`**，点底部 **`自动选择 >`** 选中 `US-LosAngeles-VPS`，再点中间红色盾牌开启连接（弹窗请求添加 VPN 配置点 **`允许`**，变绿即成功）。

### 5. 调整 iPhone 纯净环境并验货（5 条硬性要求）
打开 Claude App 之前，确认全部满足：
1. **拔掉 SIM 卡**（只连 Wi-Fi）；
2. **`Settings → General → Language & Region`**：首选语言改为 **`English`**，地区改为 **`United States`**；
3. **`Settings → General → Date & Time`**：关闭 **`Set Automatically`**，将 **`Time Zone`** 改为 **`Los Angeles`**；
4. **`Karing`** 保持绿色 **`Global（全局）`** 连接状态；
5. **用 Safari 验货**（全部通过才可打开 Claude）：
   - 访问 `test-ipv6.com`：确认 IPv4 为 `<VPS_IP>`，且 IPv6 显示 **`No IPv6 address detected (0/10)`**（无国内 IPv6 泄露）；
   - 访问 `ipip.la`：确认 `claude.ai` / `claude.com` / WebRTC 均为 `<VPS_IP>`，语言为 `en-US`，时区为 `America/Los_Angeles (UTC-08:00)`。（iOS 默认自带 `PingFang SC / Heiti SC` 字体属全美版 iPhone 正常标配，无需担心。）

---

## 阶段六：购买美区礼品卡、兑换与订阅 Claude

### 1. 购买美区 Apple Gift Card（正规白卡渠道）
> **严禁**：不要在闲鱼/淘宝买低于汇率的低价黑卡；不要在 `claude.ai` 网页端直接绑大陆 Visa / 虚拟卡 / U 卡；**强烈不建议**买 Google Play 美区礼品卡（谷歌锁区风控极严，极易锁死余额）。

| 购买渠道 | 支付方式 | 特点与注意事项 |
| :--- | :--- | :--- |
| **Apple 美国官网**（`apple.com/shop/buy-giftcard/giftcard`） | 支持美元的 Visa / MasterCard 实体卡（或绑了外币卡的 Apple Pay） | 100% 官方白卡、零手续费；选 **`Email`**、访客结账（`Continue as Guest`）、账单地址填俄勒冈免税州、姓名与卡面拼音一致。注意：节假日或首次跨国卡下单可能审核数小时，甚至被风控取消（预授权自动撤销，不扣钱）。 |
| **Amazon 美国官网**（`amazon.com`） | 国内全币种 Visa / MasterCard 信用卡 | 搜 `Apple Gift Card Email Delivery`（官方自营），通常 5–15 分钟发货，对国内双币卡通过率高于苹果官网。 |
| **支付宝 Pockyt Shop** | 支付宝人民币直付 | 支付宝左上角切换定位至 `旧金山` → `出境` → `大牌礼卡 / Pockyt Shop` → 搜 `Apple Gift Card`（美区）。注：苹果调整礼品卡政策期间可能临时缺货。 |

- **收码提醒**：苹果官网下单后会发**两封邮件**——第一封是订单确认通知（无兑换码），第二封（标题含 `sent you an Apple Gift Card`）里才是 **`X` 开头的 16 位兑换码**，请同时检查 Gmail 的 `推广` 与 `垃圾邮件` 文件夹。

### 苹果官网 Apple Pay 付款实测填写模板（免税州）
本次实测通过 iPhone 端 **Apple Pay** 成功出卡的填写参考如下（隐私项已脱敏，请按你自己的信息填写）：

| 字段 | 填写内容 | 说明 |
| :--- | :--- | :--- |
| **付款方式** | `Apple Pay` | 绑定支持美元扣款的实体 Visa / MasterCard 信用卡 |
| **街道（第 1 行）** | `1000 SW Broadway` | 美国俄勒冈免税州地址 |
| **大楼/单元（第 2 行）** | `Suite 1200` | 写字楼单元号 |
| **城市** | `Portland` | 波特兰 |
| **州** | `OR (Oregon)` | 俄勒冈州（0% 消费税） |
| **邮编** | `97205` | 对应邮编 |
| **国家/地区** | `美国 (United States)` | — |
| **姓氏 / 名字** | `<你的信用卡拼音姓>` / `<你的信用卡拼音名>` | 与信用卡卡面拼音一致（注：后续续费可进一步测试拼音全大写格式） |
| **联系电话** | `+15032241234` | **务必带 `+1`**（iPhone 数字键盘长按 `0` 键输入 `+`） |
| **接收邮箱** | `<你的收卡邮箱>` | 用于接收订单确认与 16 位兑换码 |
| **网络环境备注** | 本次实测为**开梯子（洛杉矶独享节点）**下单成功 | 后续续费可按需对比不开梯子直连下单的成功率 |

### 2. 兑换礼品卡并订阅 Claude
1. 保持手机 **`Karing` 绿色全局连接**。
2. 打开 **`App Store`** → 右上角头像 → **`Redeem Gift Card or Code（兑换礼品卡或代码）`** → 输入 16 位兑换码，确认余额显示 **`$20.00`**。
   - *避坑*：兑换完成后若弹出 **Apple TV 免费试用广告**，点击右上角 **`×`** 或 **`No Thanks / OK`** 放弃，**切勿误按侧边键确认订阅**。
3. 打开 **`Claude`** App（联网权限弹窗建议选 **`WLAN Only`**）→ 使用你的邮箱登录账号 → 点击 **`Free plan · Upgrade`** → 选择 **Pro 月付（`$20.00 / month`）** → 按提示双击侧边电源键完成内购扣款。
   - *如遇到 `Invalid Address` 或 `Purchase Not Completed` 弹窗*，请立即参考 **[常见故障与解决方案](docs/troubleshooting.md#五app-store-首次订阅报错处理)** 处理，切勿反复狂点。
4. 扣款成功后，回到电脑浏览器 `http://127.0.0.1:3000/` 刷新 Claude 页面即可同步使用。
