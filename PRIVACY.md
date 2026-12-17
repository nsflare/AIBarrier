# AIBarrier 隐私声明 / 私隱聲明 / Privacy Policy

---

## 简体中文

生效日期：2026 年 12 月 17 日

AIBarrier 由 NSFLARE LTD 开发。AIBarrier 在你的 Mac 上检查出站连接，在网络出口不合规时阻止 AI 应用连接。我们尽量少收集数据：**拦截判断全部在本机完成，不上传访问记录，不做统计埋点，不需要注册账号。**

### 1. 在本机处理、不离开你电脑的数据

- **出站连接信息**：防护内核（系统扩展）在本机查看连接的目标域名、地址、端口，以及发起连接的程序（名称、路径、签名标识），用于判断是否拦截。这些信息不上传。
- **拦截记录**：被拦截或临时放行的连接会记录时间、程序、目标、出口国家或地区和原因，保存在本机（`~/Library/Application Support/AIBarrier/`），用于“拦截与审计”页面。你可以随时清空。
- **设置**：受保护的服务、允许的地区、禁止联网的应用等，保存在本机。
- **终端状态栏**：当前状态（如“🟢 AIBarrier US”）写在本机 `~/Library/Application Support/AIBarrier/status.json`，供 Claude Code 等终端工具显示。只有你在设置中点“添加到 Claude Code”时，AIBarrier 才会在 `~/.claude/settings.json` 中加入一行状态栏设置，并在同一目录留一份备份；该文件的其他内容不作他用、不上传。

### 2. 会发出的网络请求

| 用途 | 发往 | 发送的内容 |
| :-- | :-- | :-- |
| 出口检测 | Cloudflare（`1.1.1.1`、`www.cloudflare.com`）、受保护 AI 服务公开的 `/cdn-cgi/trace`（如 `claude.ai`、`chatgpt.com`） | 普通 HTTPS 请求，不带任何账号信息或 Cookie。对方会看到你的出口 IP，这正是检测要读取的 |
| 出口检测兜底 | `api.ip.sb`、`ipinfo.io` | 同上，只用于获取出口 IP 所在的国家或地区 |
| 解析检测域名 | 阿里 DNS（`223.5.5.5`，DNS over HTTPS） | 只查询检测用域名（`www.cloudflare.com`、`api.ip.sb`、`ipinfo.io`）的地址 |
| 检查更新 | GitHub | 应用名称和版本号，不发送设备信息 |
| 激活与授权同步（每 7 天一次） | `license.nestssl.com` | 激活码、设备标识的哈希值（不是原始硬件标识）、Mac 机型（如 Mac15,3）、App 版本 |

### 3. 授权服务

激活码的签发、激活与同步由 NSFLARE LTD 运营的授权服务 `license.nestssl.com` 提供，服务器位于中国境内。它只用这些数据完成激活和防止激活码滥用（每个激活码最多 2 台 Mac），**不保存你的 IP 地址**。购买时的付款由支付宝或 Stripe 处理；选择 Stripe 时，Stripe 是法律上的卖家，付款信息由 Stripe 按其隐私政策处理，我们看不到你的卡号。

试用开始时间、授权令牌和激活码保存在你本机的登录钥匙串里，不上传。

### 4. 诊断报告

只有你主动点“复制诊断报告”或“导出”时才会生成，由你自己决定是否发给我们。报告已脱敏：出口 IP 只保留前两段，用户目录替换为 `~`，只包含受保护服务的域名，不含账号信息；会包含最近被拦截程序的名称与路径。

### 5. 不做的事

- 不读取、不上传你与 AI 服务之间的通信内容（HTTPS 内容本来也看不到）。
- 不提供代理或节点，不改变你的网络路由。
- 不出售或与第三方共享数据，不投放广告。

### 6. 联系我们

如对本声明有疑问，请发邮件至 [support@nsflare.com](mailto:support@nsflare.com)。

---

## 繁體中文

生效日期：2026 年 12 月 17 日

AIBarrier 由 NSFLARE LTD 開發。AIBarrier 在你的 Mac 上檢查對外連線，在網絡出口不合規時阻止 AI 應用程式連線。我們盡量少收集資料：**攔截判斷全部在本機完成，不上傳瀏覽紀錄，不做統計追蹤，不需要註冊帳户。**

### 1. 在本機處理、不離開你電腦的資料

- **對外連線資料**：防護核心（系統延伸功能）在本機查看連線的目標網域、地址、連接埠，以及發起連線的程式（名稱、路徑、簽名識別碼），用於判斷是否攔截。這些資料不上傳。
- **攔截紀錄**：被攔截或暫時放行的連線會記錄時間、程式、目標、出口國家或地區和原因，儲存在本機（`~/Library/Application Support/AIBarrier/`），用於「攔截與稽核」頁面。你可以隨時清空。
- **設定**：受保護的服務、允許的地區、禁止連網的應用程式等，儲存在本機。
- **終端機狀態列**：目前狀態（如「🟢 AIBarrier US」）寫在本機 `~/Library/Application Support/AIBarrier/status.json`，供 Claude Code 等終端機工具顯示。只有你在設定中點「加入 Claude Code」時，AIBarrier 才會在 `~/.claude/settings.json` 中加入一行狀態列設定，並在同一目錄留一份備份；該檔案的其他內容不作他用、不會上載。

### 2. 會送出的網絡請求

| 用途 | 送往 | 傳送的內容 |
| :-- | :-- | :-- |
| 出口檢測 | Cloudflare（`1.1.1.1`、`www.cloudflare.com`）、受保護 AI 服務公開的 `/cdn-cgi/trace`（如 `claude.ai`、`chatgpt.com`） | 一般 HTTPS 請求，不帶任何帳户資料或 Cookie。對方會看到你的出口 IP，這正是檢測要讀取的 |
| 出口檢測備援 | `api.ip.sb`、`ipinfo.io` | 同上，只用於取得出口 IP 所在的國家或地區 |
| 解析檢測網域 | 阿里 DNS（`223.5.5.5`，DNS over HTTPS） | 只查詢檢測用網域（`www.cloudflare.com`、`api.ip.sb`、`ipinfo.io`）的地址 |
| 檢查更新 | GitHub | 應用程式名稱和版本號，不傳送裝置資料 |
| 啟用與授權同步（每 7 天一次） | `license.nestssl.com` | 啟用碼、裝置識別碼的雜湊值（不是原始硬件識別碼）、Mac 機型（如 Mac15,3）、App 版本 |

### 3. 授權服務

啟用碼的簽發、啟用與同步由 NSFLARE LTD 營運的授權服務 `license.nestssl.com` 提供，伺服器位於中國境內。它只用這些資料完成啟用和防止啟用碼濫用（每個啟用碼最多 2 台 Mac），**不保存你的 IP 地址**。購買時的付款由支付寶或 Stripe 處理；選擇 Stripe 時，Stripe 是法律上的賣家，付款資料由 Stripe 依其私隱政策處理，我們看不到你的卡號。

試用開始時間、授權令牌和啟用碼儲存在你本機的登入鑰匙圈裏，不上傳。

### 4. 診斷報告

只有你主動點「複製診斷報告」或「輸出…」時才會產生，由你自己決定是否傳給我們。報告已移除個人識別資料：出口 IP 只保留前兩段，用户目錄替換為 `~`，只包含受保護服務的網域，不含帳户資料；會包含最近被攔截程式的名稱與路徑。

### 5. 不做的事

- 不讀取、不上傳你與 AI 服務之間的通訊內容（HTTPS 內容本來也看不到）。
- 不提供代理或節點，不改變你的網絡路由。
- 不出售或與第三方分享資料，不投放廣告。

### 6. 聯絡我們

如對本聲明有疑問，請發電郵至 [support@nsflare.com](mailto:support@nsflare.com)。

---

## English

Effective date: December 17, 2026

AIBarrier is developed by NSFLARE LTD. It checks outgoing connections on your Mac and blocks AI apps when your network exit is in a region the AI service does not support. We collect as little as possible: **all blocking decisions are made on your Mac. We do not upload your browsing records, we do not use analytics, and no account is required.**

### 1. Data processed on your Mac only

- **Outgoing connections**: the protection engine (a system extension) looks at each connection's destination domain, address and port, and the program making it (name, path, signing ID), to decide whether to block it. None of this is uploaded.
- **Block log**: blocked or temporarily allowed connections are logged with time, program, destination, exit country or region and reason, stored on your Mac (`~/Library/Application Support/AIBarrier/`) for the Activity page. You can clear it at any time.
- **Settings**: protected services, allowed regions, blocked apps and so on are stored on your Mac.
- **Terminal status line**: the current status (such as "🟢 AIBarrier US") is written to `~/Library/Application Support/AIBarrier/status.json` on your Mac so Claude Code and other terminal tools can show it. Only when you click **Add to Claude Code** in Settings does AIBarrier add one status line setting to `~/.claude/settings.json`, keeping a backup in the same folder. Nothing else in that file is used or uploaded.

### 2. Network requests AIBarrier makes

| Purpose | Sent to | What is sent |
| :-- | :-- | :-- |
| Exit check | Cloudflare (`1.1.1.1`, `www.cloudflare.com`) and the public `/cdn-cgi/trace` of protected AI services (such as `claude.ai`, `chatgpt.com`) | Plain HTTPS requests with no account information or cookies. The server sees your exit IP, which is exactly what the check reads |
| Exit check fallback | `api.ip.sb`, `ipinfo.io` | Same as above, only to learn the country or region of your exit IP |
| Resolving the check domains | AliDNS (`223.5.5.5`, DNS over HTTPS) | Only the addresses of the check domains (`www.cloudflare.com`, `api.ip.sb`, `ipinfo.io`) |
| Update check | GitHub | App name and version only, no device information |
| Activation and license sync (every 7 days) | `license.nestssl.com` | License key, a hash of the device identifier (not the hardware identifier itself), Mac model (such as Mac15,3), app version |

### 3. License service

License keys are issued, activated and synced by `license.nestssl.com`, operated by NSFLARE LTD with servers in mainland China. This data is used only to activate your license and to prevent misuse of license keys (each key works on up to 2 Macs). **The server does not store your IP address.** Payments are handled by Alipay or Stripe. When you pay with Stripe, Stripe is the merchant of record and processes your payment details under its own privacy policy; we never see your card number.

The trial start time, license token and license key are stored in your login keychain on your Mac and are not uploaded.

### 4. Diagnostic reports

A report is created only when you choose Copy Diagnostic Report or Export, and you decide whether to send it to us. Reports are redacted: exit IPs keep only the first two parts, your home folder is replaced with `~`, only protected services' domains are included, and no account information is included. They do include the names and paths of recently blocked programs.

### 5. What we don't do

- We don't read or upload what you exchange with AI services (HTTPS content isn't visible to us anyway).
- We don't provide proxies or nodes, and we don't change your network routing.
- We don't sell or share data with third parties, and we don't show ads.

### 6. Contact

If you have questions about this policy, email [support@nsflare.com](mailto:support@nsflare.com).
