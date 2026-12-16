<p align="center"><img src="images/icon.png" width="112" alt="AIBarrier"></p>
<h1 align="center">AIBarrier</h1>
<p align="center">Mac 上的 AI 地区守卫：网络出口不在支持地区时，在连接发出前拦下 Claude 和 ChatGPT。</p>
<p align="center">
  <a href="https://github.com/nsflare/AIBarrier/releases/latest"><b>下载最新版</b></a> ·
  <a href="https://license.nestssl.com/zh/buy/aibarrier-macos">购买</a> ·
  <a href="README.zh-Hant.md">繁體中文</a> ·
  <a href="README.en.md">English</a>
</p>

<p align="center"><img src="images/overview.png" width="760" alt="AIBarrier 防护概览"></p>

## 它解决什么问题

Claude、ChatGPT 等服务只在部分国家和地区提供。网络稍有疏忽，连接就可能从不支持的地区发出去：

- 忘记开代理，或代理软件崩溃、没有随开机启动；
- 浏览器走了代理，但命令行工具直连；
- 节点切到了不支持的地区，例如香港；
- 合盖唤醒后，代理还没恢复，后台的 AI 应用已经开始重连。

AIBarrier 会检测真实的网络出口。出口不合规，或者检测不出来时，就先把连接拦下；恢复后自动放行。

## 功能

- **AI 地区守卫**：保护 Claude（默认开启）和 ChatGPT（需手动开启），覆盖直连的桌面端、命令行工具和浏览器。
- **自定义规则**：可以追加域名、调整允许的地区。
- **网络变化保护**：唤醒、切换网络时，先暂停相关连接，检测完再放行或拦截。
- **全链路体检**：分别查看系统路由、系统代理、IPv6 和物理直连的出口。
- **禁止联网的应用**：让指定的应用或命令行程序不能联网。
- **拦截记录**：查看谁、在什么时候、因为什么被拦，只保存在本机。
- 支持简体中文、繁体中文和英文，自动检查更新。

AIBarrier **不提供代理或节点**，也不改变你的网络路由。

## 系统要求

macOS 13 或更高版本，支持 Apple 芯片和 Intel。

## 安装

<p align="center"><img src="images/install.png" width="560" alt="安装窗口"></p>

1. 在 [Releases](https://github.com/nsflare/AIBarrier/releases/latest) 下载 `AIBarrier-*.dmg` 并打开。
2. 把 AIBarrier 拖到 Applications 文件夹，再**从“应用程序”里打开它**。直接在安装窗口里运行时，macOS 不允许启用防护。
3. 点“启用防护内核”，按提示在系统设置中允许：
   - macOS 15 及以上：系统设置 → 通用 → 登录项与扩展 → 网络扩展；
   - macOS 13 / 14：系统设置 → 隐私与安全性。
4. 系统询问是否允许过滤网络内容时，点“允许”。

安装包已由 NSFLARE LTD 签名，并通过 Apple 公证。

## 使用前请了解

- **系统代理模式下有盲区。** 经系统代理或本机代理端口转发的流量，AIBarrier 看不到目标，无法拦截；节点在不允许的地区时只能提醒你。想要完整保护，请使用代理软件的 **TUN（增强）模式并关闭系统代理**，或者使用路由器代理。
- **用路由器代理时**，请打开“软路由 / 上游代理模式”。
- **在代理软件里切换节点**，AIBarrier 最长可能需要约 45 秒才能发现。切换前建议先退出 AI 应用。
- **已经建立的连接不会被切断**，规则只对新连接生效。
- **请保持 AIBarrier 运行。** 退出约 2 分钟后检测结果会过期，受保护的连接会被拦截，直到重新打开。

AIBarrier 用来减少误连，不能保证账号不会被服务商限制。

## 防护被关掉了怎么恢复

打开 AIBarrier，进入“**设置与诊断**”，点防护内核一栏的“**检查并修复**”。它会逐项检查并修好能修的；修不了的会告诉你去系统设置的哪里，并给出直达按钮。

想自己在系统设置里恢复，按被关掉的位置处理（以 macOS 15 及以上为例，旧版本的名称可能略有不同）：

- **过滤器被停用或删除**（系统设置 → 网络 → 过滤条件）：在 AIBarrier 里点“重新启用”（删除后重新打开过 AIBarrier 的，按钮是“启用防护内核”）。
- **网络扩展被关闭**（系统设置 → 通用 → 登录项与扩展 → 扩展 → 网络扩展 ⓘ）：把 AIBarrier 的开关重新打开，不需要重启。AIBarrier 改不了这个开关，只能你来打开。打开后如果 AIBarrier 仍显示已关闭，再点一次“重新启用”。
- **开机自启被关闭**：从“登录时打开”里移除的，在 AIBarrier 设置里重新打开“开机时自动启动”；在“后台 App 活动”里关掉的，要在那里重新打开 AIBarrier。
- **AIBarrier 被退出**：从“应用程序”里重新打开它。

## 价格

免费试用 7 天，功能不受限。之后一次买断：**¥19**（支付宝）或 **£2.99**（Stripe），1.x 版本免费更新，每个激活码可用于 2 台 Mac。

试用到期后如果没有激活，AIBarrier 会**停止拦截**，所有连接照常发出。

- [购买激活码](https://license.nestssl.com/zh/buy/aibarrier-macos)
- [管理我的授权](https://license.nestssl.com/zh/manage)（更换设备等）

## 隐私

- 拦截判断全部在本机完成，不上传访问记录，不做统计，不需要注册账号，也看不到你与 AI 服务的通信内容。
- 检测出口时，会向 Cloudflare、所保护服务的公开检测地址和公共 IP 查询接口发送请求，不带账号信息；这些服务会看到你的出口 IP。
- 检查更新时访问 GitHub。
- 激活和每 7 天一次的授权同步，会向 `license.nestssl.com`（服务器在中国境内）发送激活码、设备标识的哈希值、机型和 App 版本。

完整说明见[隐私声明](PRIVACY.md)。

## 卸载

1. 打开 AIBarrier → 设置与诊断 → “卸载防护内核…”。
2. 完成后退出 AIBarrier，把它移到废纸篓。

请先卸载防护内核，再删除 App。

## 反馈

在 [Issues](https://github.com/nsflare/AIBarrier/issues) 里提交问题。可以附上“设置与诊断”里的诊断报告，它已经脱敏，但 Issues 是公开的，发布前请先看一遍。**不要公开你的激活码。**

---

本仓库只提供安装包和更新信息，不包含源代码。© NSFLARE LTD

AIBarrier 是独立产品，与 Anthropic、OpenAI 没有关联，也未获其认可。Claude 和 ChatGPT 是各自所有者的商标。
