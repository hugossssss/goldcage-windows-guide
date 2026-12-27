# 常见故障与解决方案

本文档汇总了本次 Windows 全流程实机部署中真实遇到并验证过的故障排查方法，按“电脑端容器”和“手机端苹果/订阅”两部分整理。

---

## 一、Docker 与容器启动常见报错

| 报错 / 现象 | 原因 | 解决方法 |
| :--- | :--- | :--- |
| **`no configuration file provided`** | PowerShell 当前所在目录不是 GoldCage 项目根目录 | 先用 `Set-Location` 切换到包含 `compose.yaml` 的目录，再运行 `docker compose` 命令 |
| **`Docker API permission denied`** | 当前终端用户无权访问 Docker 引擎，或 Docker Desktop 未启动 | 确认 Docker Desktop 左下角为绿色 `Engine running`，并在启动 Docker Desktop 的同一 Windows 用户会话下运行终端 |
| **`error reading from server: EOF`** | 构建或拉取镜像时 Docker 引擎短暂断开/重启 | 确认 Docker Desktop 恢复正常运行后，重新运行 `windows\start.bat` 或 `docker compose up -d` 即可继续 |
| **浏览器打不开 `127.0.0.1:3000`** | 容器未启动、端口映射异常或 `net` 网关未连上代理 | 运行 `docker compose ps` 检查 `net` 与 `desktop` 状态，并用 `docker compose logs --tail 30 net desktop` 查看最近 30 行日志 |
| **容器无法连上宿主机 Clash 端口** | 端口号填错（向导默认 `7890`，Clash Verge 常用 `7897`）或防火墙拦截 | 核对 `.env` 与 `proxy/sing-box.json` 中的端口是否与 Clash 实际混合端口一致；检查 Windows 防火墙及 Clash 监听设置 |

---

## 二、容器内 DNS 解析失败与 CRLF 换行修复

### 现象
在容器内直接访问 IP 可通，但访问域名报 **`DNS_PROBE_FINISHED_BAD_CONFIG`**；执行 `docker compose exec -T desktop cat -A /etc/resolv.conf` 看到行尾带有 Windows 换行符 **`^M$`**。

### 解决方法（转换为 LF 换行并自动备份）
> 若 `cat -A` 显示行尾仅为 `$` 且域名解析正常，请跳过本节。

在 GoldCage 项目根目录下打开 PowerShell 执行以下命令（脚本会自动生成带时间戳的备份文件，且保留原有 `nameserver 1.1.1.1` 与 `nameserver 8.8.8.8` 内容）：

```powershell
$p = (Resolve-Path -LiteralPath '.\proxy\resolv.conf').Path
$s = [IO.File]::ReadAllText($p)
if ($s.Contains("`r`n")) {
    $bak = "$p.$(Get-Date -Format yyyyMMddHHmmss).bak"
    [IO.File]::Copy($p, $bak, $false)
    [IO.File]::WriteAllText($p, $s.Replace("`r`n", "`n"), [Text.UTF8Encoding]::new($false))
    Write-Output "Backup = $bak"
}
docker compose exec -T desktop cat -A /etc/resolv.conf
docker compose exec -T desktop getent ahostsv4 ipinfo.io
```

- **验证成功标准**：`cat -A` 不再显示 `^M$`，且 `getent ahostsv4 ipinfo.io` 正常返回 IPv4 地址。
- **如需撤销**：在同一窗口核对 `$bak` 文件名后运行 `Copy-Item -LiteralPath $bak -Destination $p` 恢复。

---

## 三、Chrome 沙箱报错修复与回退

### 现象
在容器桌面打开 Chrome 时提示 **`--no-sandbox`** 警告，或因权限受限报 **`Operation not permitted`**；访问 `chrome://sandbox` 未通过沙箱检测。

### 原因与修复机制
WSL 2 宿主机中的非特权用户可创建用户命名空间，但默认 Docker 容器 seccomp 策略拦截了相关系统调用。本次实机通过为 `desktop` 容器配置定制 seccomp 策略并移除 Chrome 启动参数中的 `--no-sandbox` 解决：

| 本地补丁文件（不随本公开文档发布） | 用途 |
| :--- | :--- |
| `compose.yaml` | 为 `desktop` 服务增加 `security_opt` 指向 `./chrome-local/profile.json`，并只读挂载定制启动器到 `/usr/local/bin/box-launchers` |
| `chrome-local/box-launchers` | 去除 Chrome 启动参数开头的 `--no-sandbox`，保留其余参数 |
| `chrome-local/profile.json` | 测试通过的 seccomp 策略（允许用户命名空间相关调用；作用于整个 `desktop` 服务，应用前请评估权限变化） |
| `chrome-local/compose.before` / `compose.after` | 修改前后快照，用于对比与安全回退 |

- 本次实机验证通过的 `profile.json` 校验摘要（SHA-256）：
  `cc3e61cabda6bbc1e53e54d27ba4d55a9d3be829b6dd1a596f4a7b31b1cc7849`
- **应用与回退原则**：
  - **已打补丁的电脑切勿重复运行**。
  - 若使用配套脚本（如本地保管的 `ChromeSandbox.py`），移机前需先适配脚本内的绝对路径，依次执行 `--check` 预检 → 正式应用 → 确认输出 `CHROME SANDBOX OK` 并在 Chrome 打开 `chrome://sandbox` 验证底部显示 `You are adequately sandboxed.`。
  - **回退方式**：保存桌面工作后运行 `python .\ChromeSandbox.py --undo`（要求当前 `compose.yaml` 与 `compose.after` 一致，否则拒绝覆盖）。
- **范围说明**：本修复**仅覆盖 Chrome**；容器内的 Claude Desktop 仍沿用默认 `--no-sandbox` 启动参数，未做同等沙箱验证。

---

## 四、美区 Apple ID 与礼品卡购买常见坑

| 问题现象 | 原因 | 解决方法 |
| :--- | :--- | :--- |
| **旧 iPhone 在 App Store 登录新美区 ID 提示「无法登录」** | 1. 长期未用导致系统日期错乱；<br>2. 旧版 iOS 直接登录新号被风控；<br>3. 账号实际未完成注册 | 1. 检查 `设置 → 通用 → 日期与时间`；<br>2. 将 iPhone 系统升级到 iOS 17+（Claude App 亦强制要求）；<br>3. 用电脑浏览器访问 `account.apple.com` 核实账号是否可登录 |
| **网页新建美区 Apple ID 报错「无法验证你的身份」** | 挂代理在网页直接新建美区账号触发苹果反欺诈风控 | **改用最稳方案**：关掉代理，在国内直连下用一个闲置国区 Apple ID 登录 `account.apple.com` → 将国家/地区改为美国（免税州地址） |
| **苹果美国官网用国内信用卡/Apple Pay 报「支付授权失败」** | 1. 银行卡未开“境外无卡交易”开关；<br>2. Apple Pay 联系人电话漏加国际区号 **`+1`**；<br>3. 大陆发卡行不支持美区 Apple Pay 通道或触发苹果跨国风控 | 1. 在手机银行 App 检查“一键锁卡 / 境外无卡交易”已解锁；<br>2. Apple Pay 电话栏长按 `0` 键输入 `+`，填成 `+1 (503) 224-1234` 格式，姓名填卡面拼音；<br>3. 仍失败时勿反复刷卡，改去 **Amazon US** 买官方自营电子礼品卡 |
| **苹果官网订单长期卡在 `Processing` 或最终变成 `Canceled`** | 首次跨国访客订单或遇美国节假日触发人工审核 | 1. `Canceled` 页面提示 `you have not been billed` 说明仅预授权冻结、**未实际扣款**，银行会在 3–7 个工作日自动释放额度（通常无专门退款短信）；<br>2. 若急用可直接改去 Amazon US 购买，官方白卡永不过期 |
| **收到 `Your gift card has been sent` 邮件但里面没有兑换码** | 这封是发给“购买人”的发货通知，不是卡密邮件 | 去 Gmail 找另一封标题含 **`sent you an Apple Gift Card`** 的邮件（务必检查 **`推广`** 与 **`垃圾邮件`** 文件夹），里面才有 `X` 开头的 16 位兑换码 |

---

## 五、App Store 首次订阅报错处理

### 1. 弹窗 `Invalid Address — Tap Continue to sign in`
- **原因**：美区 Apple ID 账单地址缺少必填项。
- **解决**：点击 **`Continue`** → 登录美区 Apple ID → 付款方式保持 `None` → 补全俄勒冈免税州地址（`Street: 1000 SW Broadway`、`City: Portland`、`State: Oregon`、`Zip: 97205`、`Phone: 503 2241234`）→ 点击右上角 **`Done`** 保存后重试订阅。

### 2. 弹窗 `Purchase Not Completed — Submit a request to Apple Support for review.`
- **原因**：全新美区 Apple ID 刚充礼品卡立刻购买 \$20 高额订阅，触发苹果常规防盗刷自动审核锁（**不是 Claude 封号，余额 \$20 安全未扣**）。
- **解决方法（按苹果最新自助流程）**：
  1. 在手机弹窗中直接点击左边的 **`Continue（继续）`** → 跳转网页后点击 **`Get started（开始）`**；
  2. 登录美区 Apple ID 并通过 6 位双重验证码（若手机未弹窗，可在 `Settings → 顶部 Apple Account → Sign-In & Security → Two-Factor Authentication → Get Verification Code` 手动查看）；
  3. 在 **`Additional Details`** 框中填写简短英文说明：
     ```text
     Subscribing to Claude Pro monthly ($20) using my Apple Account balance.
     ```
  4. 点击 **`Continue`** 提交，看到 **`Your request is submitted.`** 即提交成功（页面提示最多 72 小时，实际常为几小时至 24 小时，完成后会邮件通知；**等待期间切勿反复狂点订阅**）。
- **如需联系苹果人工客服**（附实用技巧）：
  - 在 `getsupport.apple.com` 聊天窗口中若遇到 AI 机器人（`Support Assistant`），回复 `No, please connect me to a live Apple Advisor now.` 可转接真人；
  - 真人客服索要 `Support PIN` 时，登录 `account.apple.com` 滑到**页面最左下角**点击 **`Support PIN`** 即可生成 4 位临时验证码。

---

## 六、手机端 `test-ipv6.com` 突然显示 `10/10` 国内 IP

- **现象**：之前测出来是 `0/10` + 独享美国 IP，过一段时间重测变成 `10/10` 且 IPv4/IPv6 显示国内运营商地址。
- **原因**：手机后台的 **`Karing`** 自动断开或未处于开启状态。
- **解决**：切回 `Karing`，确认模式为 **`全局（Global）`** 且选中了你的独享 VPS，重新点开中间盾牌变成绿色，再回 Safari 刷新 `test-ipv6.com` 恢复为 **`<VPS_IP>` + `0/10`** 后再打开 Claude App。
