# 日常启动、维护、续费与重装恢复教程

本教程适用于已经完成首次部署的 Windows 电脑，涵盖**日常开关机、升级更新、共享本机文件、订阅续费、数据备份与重装恢复**。

---

## 一、日常开机与停用（标准流程）

### 每天开机使用
1. 确认 **Docker Desktop** 已运行（左下角显示绿色 **`Engine running`**）。
   - *省心设置*：在 Docker Desktop → `Settings（设置） → General（常规）` 开启开机自启。
2. 确认 **Clash Verge** 软件处于运行状态（推荐在 `设置` 中开启**开机自启**与**静默启动**，开机自动缩到右下角托盘不弹窗）：
   - **必须保持运行**：Clash Verge 必须开着，容器才能连上本机混合端口（如 `7897`）；一旦彻底退出 Clash Verge，金丝笼会立刻断网。
   - **无需开启“系统代理”和“虚拟网卡模式”开关**：Clash 首页中「网络设置」下的 `系统代理` 与 `虚拟网卡模式（TUN）` 仅控制 Windows 宿主机自身的流量，**金丝笼容器直接连 `7897` 端口出网，不依赖这两个开关**。
   - 代理模式保持 **`全局（Global）`**，`GLOBAL` 分组选中你的独享 VPS（**切勿选 `DIRECT` 或 `直连`**）。
3. **打开金丝笼桌面（两种方式）**：
   - **日常最快方式**：直接双击桌面上的 **「GoldCage 金丝笼」快捷方式**，或者直接在 Windows 浏览器（Chrome / Edge）地址栏输入 **`http://127.0.0.1:3000`** 或 **`http://localhost:3000`** 回车即可（只能用这两个本机地址，不能用局域网 IP 或公网 IP）。容器配置了随 Docker 自动启动，**平时不需要手动找 `start.bat`**。
   - **若浏览器打不开 `127.0.0.1:3000`**：说明容器此前被手动停止过，此时按 `Win + E` 打开文件资源管理器，在顶部地址栏粘贴 `<你的项目目录>\goldcage\windows` 回车（注：若在 `.gemini` 等隐藏目录下，直接粘贴路径最快），双击 **`start.bat`** 启动即可。

### 日常关闭、停用与关键防封提醒
- **平时临时不用**：**直接点击浏览器窗口右上角的 `×` 关闭即可**。这只是关闭显示画面（类似关掉电视机屏幕），金丝笼容器依然在 Docker Desktop 后台低占用待机，保存着当前页面和聊天记录，下次双击桌面图标秒开。
- **⚠️ 重要防封警告（只关窗口 ≠ 停止容器）**：
  - 只点右上角 `×` 关掉窗口时，容器内的 Chrome / Claude 仍在后台运行并会发心跳包。此时如果手滑把 Clash Verge 切到 **`直连（Direct）`**，后台流量会走国内宽带出去，**依然存在泄露风险**！
  - **记住这条反直觉铁律**：**彻底退出 Clash 软件 = 安全**（金丝笼触发 Kill-Switch 断流保护，完全发不出包）；**开着 Clash 但切到 `直连` = 危险**（端口还通着，但把流量放回了国内宽带）。
- **彻底停止容器（释放内存或折腾网络前）**：先在金丝笼内保存好工作，再双击 **`windows\stop.bat`**（或在 Docker Desktop 的 `Containers` 中点停止），彻底停机后再调整代理不会影响 Claude。正常关机时 Docker 会自动安全停止容器。

---

## 二、常见疑问：这台独享 VPS 能否替代其他日常 VPN？

**可以！如果原有第三方共享 VPN（如机场）到期，不需要再续费，这台电脑平时上外网可以直接用你的独享美国 VPS。**

- **如何理解 Clash 里的两组开关（大白话）**：
  - **左边「网络设置」（`系统代理` / `虚拟网卡`）= 管“谁进 Clash 这道门”**：`系统代理` 只接管浏览器等常规软件；`虚拟网卡（TUN）` 强制接管全电脑所有软件；两个都不开时，Windows 软件都不进门，只有金丝笼容器自己连 `7897` 端口。
  - **右边「代理模式」（`全局` / `规则` / `直连`）= 管“进门后往哪出”**：`全局` 100% 走美国 VPS；`规则` 按国内外分流；`直连` 全部放回国内宽带。
- **不影响 Claude 的最稳日常口诀**：
  - **右边「代理模式」**：使用金丝笼期间**永远锁死 `全局` 不要动**（切回 `规则` 会把国内域名放回直连，切 `直连` 会直接泄露真实 IP）。只有在金丝笼彻底停止后，才可按需切回 `规则模式`。
  - **左边「网络设置」**：平时两个开关都关着（国内软件走宽带不卡）；本机浏览器想上 Google / YouTube / GitHub 时，**只点开 `系统代理`**，用完顺手关掉即可。**不建议开 `虚拟网卡（TUN）`**，避免国内网盘、迅雷、微信、游戏更新挤占美国 VPS 流量。
- **会不会“污染”这个独享 IP？**
  - **正常个人日常上网（查资料、看视频、逛 GitHub、用 AI 工具）不会污染 IP**。它是你一个人独享的固定 IP，1000 GB/月流量个人完全够用。
  - **需避免的高危行为**：不要把节点分享给多人共用；不要用它挂 BT/迅雷下载盗版资源、跑高频爬虫、群发垃圾邮件；不要在同一个 IP 下批量注册或切换大量不同人的 AI 账号。

---

## 三、如何让金丝笼调用本地文件与本地软件

由于 GoldCage 的核心目的是**隔离真机特征以防封号**，容器里的 Claude 默认看不到你 Windows 电脑里的文件和软件。后续协作分两种情况：

### 1. 调用与共享本地文件、文档、代码（推荐做法）
通过共享文件夹，让金丝笼里的 Claude 和你的 Windows 真机读写**同一份文件**：
1. 打开 `<你的项目目录>\goldcage\windows`，双击运行 **`config.bat`**；
2. 按向导填入你想共享的 Windows 文件夹路径（例如你的代码目录、桌面或下载目录），完成后双击 `start.bat` 重启容器生效；
3. 映射关系如下：
   - Windows 桌面 ↔ 容器内 `/workspace/Desktop`
   - Windows 下载目录 ↔ 容器内 `/workspace/Downloads`
   - Windows 代码/工作目录 ↔ 容器内 `/workspace/code`
   - Windows Skills 目录 ↔ 容器内 `/skills`
4. **日常用法**：把需要分析的文档、PDF、表格或代码项目放进你映射的 Windows 文件夹里，在金丝笼的 Claude Code 或 Chrome 中直接读取 `/workspace/...` 即可；Claude 修改或生成的结果会实时同步到你的 Windows 文件夹中。
5. **文字复制粘贴**：在 Windows 本机 `Ctrl+C` 复制的文字，可以直接在浏览器金丝笼界面内 `Ctrl+V` 粘贴。

### 2. 调用 Windows 本地软件（如 Office、剪映、PS、微信、本机显卡程序）
- **默认不能也不建议直接从容器内启动 Windows 桌面软件**（跨机控制会暴露真机环境，破坏防封隔离）。
- **最安全的协作方式（共享目录 + 人工接力）**：让金丝笼里的 Claude 在共享目录 `/workspace/...` 里写好代码、文案、脚本或处理好素材 → 切回 Windows 真机，直接用本机软件打开这些文件运行或后期加工。
- **关于原项目文档里的 `hostrun`（`box-hostrun-setup`）**：该功能通过 SSH 让容器直接操控宿主机终端，**目前仅适配 macOS（依赖 Mac 路径与 `tmux`），Windows 宿主机不适用**，直接跳过即可。Windows + WSL 2 下容器本身已接近真机 CPU 性能，无需折腾 `hostrun`。

### 3. CLI（Claude Code）与 MCP 在金丝笼里的能力边界
为了方便日常分工，只需记住金丝笼里的 Claude **能操作什么、不能操作什么**：

| 类别 | 金丝笼内 Claude 能否操作 | 说明与成品去向 |
| :--- | :--- | :--- |
| **共享文件夹内的文件与代码**（`/workspace/*`） | **可以直接读写与修改** | Claude Code 可全自动读素材、改代码、跑脚本；**只要让它把成品存到 `/workspace/...`，操作完成的那一刻 Windows 本地文件夹里就会直接出现最终作品**，无需手动传输 |
| **云端 / 网络型 MCP 与 API** | **可以直接调用** | 如 GitHub、Notion、网页抓取、云端生图/视频 API 等；Claude 通过独享美国 IP 直接调用，结果可写入云端或下载到 `/workspace/...` |
| **容器内置的 Linux 命令行工具** | **可以直接安装与运行** | 如 Python、Node.js、FFmpeg、容器内 Chrome 等，均可在隔离环境内直接跑出成品并存到共享目录 |
| **Windows 本地安装的桌面软件与本机接口** | **不能直接操作（刻意隔离）** | 如微信、剪映、WPS、Photoshop 等 Windows 桌面软件；由 Claude 把成品文件放进共享目录后，回到 Windows 本机双击使用 |

---

## 四、常用日常维护脚本速查

所有 Windows 脚本均位于 `<你的项目目录>\goldcage\windows\` 目录：

| 需求 | 操作方式 | 说明 |
| :--- | :--- | :--- |
| **一键升级 Claude 全家桶** | 双击 **`windows\update.bat`**（或在容器桌面双击 `Update Claude` 图标） | 同步升级 Claude Desktop、Claude Code CLI、Chrome 及插件 |
| **隐私与出口 IP 自检** | 双击 **`windows\check.bat`**（或在容器终端运行 `box-check`） | 检查出口 IP、DNS、时区、语言与硬件隔离；**输出结果含设备特征，切勿直接公开截图** |
| **修改共享文件夹** | 双击 **`windows\config.bat`** | 配置后重启容器，即可在容器 `/workspace/*` 中与 Windows 真机同步读写同一份文件 |
| **重建底层镜像** | 双击 **`windows\rebuild.bat`** | 仅在拉取了上游项目更新或修改了 `desktop/` 后使用；重建后需重新检查 `chrome://sandbox` |

---

## 五、Claude Pro 后续续费与取消订阅

Apple App Store 订阅默认**自动优先扣除你的 Apple Account Balance（账户余额）**，续费非常省心：

### 1. 每月续费方法
1. 在下个月扣款日之前，通过正规渠道购买新的美区 Apple Gift Card（也可一次多充 \$40 / \$60 放余额里，余额**永不过期**）。
2. 在你的干净 iPhone 上打开 **`App Store`** → 点右上角头像 → **`Redeem Gift Card or Code（兑换礼品卡或代码）`** 充入余额。
3. 确保余额 `≥ $20.00` 即可，到期当天苹果自动扣款续费，**无需重新打开 Claude App 操作**。

### 2. 查询扣款日期或取消订阅
- 在 iPhone 上打开 **`App Store`** → 点右上角头像 → **`Subscriptions（订阅）`** → 点击 **Claude**：
  - 可查看下次自动扣款日期；
  - 若下个月暂不使用，提前至少 1 天点击 **`Cancel Subscription（取消订阅）`**，当月剩余天数照常可用，到期后不再扣款。

---

## 六、数据备份、重装恢复与换机指南

GoldCage 的全部登录状态、Chrome 资料、Claude Code 配置及随机机器身份均保存在独立的数据卷（默认名为 `desktop_config`，且 `compose.yaml` 已设为 `external: true`，常规 `docker compose down` 不会误删它）。

### 1. 备份容器数据卷到本机压缩包
停用容器后，在 PowerShell 中运行（将目标目录替换为你的备份目录）：
```powershell
docker run --rm `
  -v desktop_config:/src:ro `
  -v "D:\Backup":/bak `
  alpine tar czf /bak/desktop_config-backup.tar.gz -C /src .
```
> 备份包内包含登录凭证与身份信息，**请仅保存在本地加密盘或私有存储，绝对不要上传到 GitHub 或公开网盘**。

### 2. 从备份恢复数据卷（重装系统 / 更换电脑）
在新电脑上按以下顺序恢复：
1. 安装 **WSL 2**、**Docker Desktop**（如需放 D 盘，先完成虚拟磁盘位置迁移）、**Git** 与 **Clash Verge**。
2. 克隆 [jidouqie/goldcage](https://github.com/jidouqie/goldcage)，并导入你私有保存的 Clash Verge 独享节点配置（开启全局模式，确认混合端口）。
3. 恢复数据卷（如果不需要继承旧登录态，可跳过此步直接全新初始化）：
   ```powershell
   docker volume create desktop_config
   docker run --rm `
     -v desktop_config:/dst `
     -v "D:\Backup":/bak:ro `
     alpine tar xzf /bak/desktop_config-backup.tar.gz -C /dst
   ```
4. 首次运行 `windows\start.bat`，输入实际混合端口并完成镜像构建与启动。
5. 按 **[验收标准与验证状态](docs/verification.md)** 跑一遍只读检查；如遇到 DNS 换行或 Chrome 沙箱问题，按 **[常见故障与解决方案](docs/troubleshooting.md)** 处理即可。

### 3. 升级上游项目时的注意事项
- 若你曾应用过本地 `chrome-local/` 沙箱补丁，在更新 GoldCage 上游代码前，请先对比新版上游启动器与本地挂载副本，避免旧副本遮盖上游更新。
- 每次升级或重建镜像后，请在容器 Chrome 地址栏打开 **`chrome://sandbox`**，确认底部显示 `You are adequately sandboxed.`。
