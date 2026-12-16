<p align="center"><img src="images/icon.png" width="112" alt="AIBarrier"></p>
<h1 align="center">AIBarrier</h1>
<p align="center">A region guard for AI apps on your Mac. It blocks Claude and ChatGPT before they connect when your network exit isn't in a supported region.</p>
<p align="center">
  <a href="https://github.com/nsflare/AIBarrier/releases/latest"><b>Download</b></a> ·
  <a href="https://license.nestssl.com/en/buy/aibarrier-macos">Buy</a> ·
  <a href="README.md">简体中文</a> ·
  <a href="README.zh-Hant.md">繁體中文</a>
</p>

<p align="center"><img src="images/overview.en.png" width="760" alt="AIBarrier overview"></p>

## Why

Claude, ChatGPT and similar services are only available in some countries and regions. A small network slip can send a connection out from the wrong place:

- you forgot to turn on your proxy, or the proxy app crashed;
- your browser uses the proxy, but command-line tools connect directly;
- your server was switched to an unsupported region, such as Hong Kong;
- your Mac woke from sleep and AI apps reconnected before the proxy did.

AIBarrier checks your real network exit. If the exit isn't allowed, or can't be confirmed, it blocks the connection first and allows it again once things are back to normal.

## Features

- **AI Region Guard** for Claude (on by default) and ChatGPT (off by default), covering direct connections from desktop apps, command-line tools and browsers.
- **Custom rules**: add domains and choose allowed regions.
- **Network change protection**: connections wait while the exit is rechecked after wake or a network switch.
- **Full check** of the system route, system proxy, IPv6 and physical connection.
- **Blocked Apps**: keep chosen apps or command-line programs offline.
- **Activity log**, stored only on your Mac.
- English, Simplified Chinese and Traditional Chinese, with automatic update checks.

AIBarrier **does not provide proxies or servers** and does not change your network routing.

## Requirements

macOS 13 or later, on Apple silicon or Intel.

## Install

1. Download `AIBarrier-*.dmg` from [Releases](https://github.com/nsflare/AIBarrier/releases/latest) and open it.
2. Drag AIBarrier to the Applications folder, then **open it from Applications**. macOS won't let protection be turned on from the disk image.
3. Click **Enable Protection Engine** and allow it in System Settings:
   - macOS 15 and later: General → Login Items & Extensions → Network Extensions
   - macOS 13 / 14: Privacy & Security
4. When macOS asks whether AIBarrier may filter network content, choose Allow.

The app is signed by NSFLARE LTD and notarized by Apple.

## Know before you use it

- **The system proxy is a blind spot.** AIBarrier can't see the destination of traffic sent through the system proxy or a local proxy port, so it can only warn you if that server is in a region you don't allow. For full protection, use your proxy app's **TUN (enhanced) mode with the system proxy off**, or a proxy on your router.
- **If your proxy runs on a router**, turn on **Router / upstream proxy mode**.
- **Switching servers inside a proxy app** can take up to about 45 seconds to be noticed. Quit your AI apps before switching.
- **Connections that are already open aren't cut.** Rules apply to new connections.
- **Keep AIBarrier running.** About 2 minutes after you quit it, the last check expires and protected connections are blocked until you open it again.

AIBarrier reduces accidental connections. It can't guarantee that a provider won't restrict your account.

## If protection was turned off

Open AIBarrier, go to **Settings & Diagnostics** and click **Check & Repair** in the protection engine section. It checks each part and fixes what it can. For anything it can't fix, it tells you where to go in System Settings and gives you a button that opens that page.

To fix it yourself in System Settings, start from where it was turned off (names are from macOS 15 and later and may differ a little on older versions):

- **Filter disabled or removed** (System Settings → Network → Filters): click **Re-enable** in AIBarrier (if you reopened AIBarrier after the filter was removed, the button is **Enable Protection Engine**).
- **Network extension turned off** (System Settings → General → Login Items & Extensions → Extensions → Network Extensions ⓘ): turn AIBarrier back on. No restart needed. AIBarrier can't change this switch itself. If AIBarrier still shows protection as off afterwards, click **Re-enable**.
- **Open at login turned off**: if AIBarrier was removed from “Open at Login”, turn on **Open at login** again in AIBarrier's settings. If it was turned off under “Allow in the Background”, turn it back on there.
- **AIBarrier was quit**: open it again from Applications.

## Pricing

Free for 7 days with every feature. After that, a one-time purchase: **£2.99** (Stripe) or **¥19** (Alipay), with free 1.x updates and up to 2 Macs per license key.

If the trial ends and you haven't activated, AIBarrier **stops blocking** and all connections go out as usual.

- [Buy a license](https://license.nestssl.com/en/buy/aibarrier-macos)
- [Manage my license](https://license.nestssl.com/en/manage)

## Privacy

- All blocking decisions are made on your Mac. There are no browsing uploads, analytics or accounts, and AIBarrier can't read what you exchange with AI services.
- Exit checks contact Cloudflare, public check addresses of the services you protect, and public IP lookup services. No account information is sent, but those services see your exit IP.
- Update checks contact GitHub.
- Activation and a license sync every 7 days send your license key, a hash of the device identifier, Mac model and app version to `license.nestssl.com`, which is hosted in mainland China.

See the full [Privacy Policy](PRIVACY.md#english).

## Uninstall

1. In AIBarrier, go to **Settings & Diagnostics** and click **Uninstall Protection Engine…**
2. Quit AIBarrier and move it to the Trash.

Uninstall the protection engine before deleting the app.

## Feedback

Open an [issue](https://github.com/nsflare/AIBarrier/issues). You can attach the diagnostic report from Settings & Diagnostics. It is redacted, but issues are public, so read it first. **Never post your license key.**

---

This repository hosts downloads and the update feed only, not source code. © NSFLARE LTD

AIBarrier is an independent product. It is not affiliated with or endorsed by Anthropic or OpenAI. Claude and ChatGPT are trademarks of their respective owners.
