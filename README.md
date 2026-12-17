<p align="center">
  <img src="docs/images/mascot.png" width="128" alt="EPLAY mascot">
</p>

<h1 align="center">EPLAY</h1>

<p align="center"><b>OneXPlayer 3 掌机游戏工坊</b><br>画质增强 · Mod 工坊 · N网下载 · 风灵月影修改器 · 个性化主题</p>

<p align="center">
  <a href="https://github.com/eviefryec/eplay-releases/releases/latest"><img src="https://img.shields.io/github/v/release/eviefryec/eplay-releases?label=latest" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/device-OneXPlayer%203%20(OP3)%20only-0A7F78" alt="Only adapted for OneXPlayer 3">
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-2563EB" alt="Windows 10/11 x64">
</p>

<p align="center"><a href="#zh">简体中文</a> · <a href="#en">English</a></p>

---

<a id="zh"></a>

## 简体中文

> [!IMPORTANT]
> **目前仅适配 OneXPlayer 3（OP3，Intel Arc G3 Extreme / Arc B390，Windows 10/11 x64）。** 尚未适配其他 OneX 机型、其他掌机或普通 PC，请不要把本工具当作通用版本使用。
>
> EPLAY 是非官方个人工具，与 OneXPlayer、Intel、Nexus Mods、风灵月影等官方无关。仅供个人使用；修改游戏文件和启用修改器都有风险，请先备份、自行判断并遵守游戏规则。

![EPLAY 主界面](docs/images/home.png)

### EPLAY 是什么

EPLAY 是一个给 OneXPlayer 3 用的 Windows 掌机工具箱，把画质增强、Mod 管理、N网（Nexus Mods）下载、风灵月影修改器和界面个性化集中在一个窗口里。界面支持鼠标、键盘和手柄，设置了较大的触控按钮和清晰的焦点提示。

### 主要功能

- **画质增强**：按游戏选择超分辨率、帧生成等方案，一键安装、备份与恢复（包含 OptiScaler 的 FSR4 XMX / XeSS / 帧生成等），以及 REFramework 管理。具体可用性取决于游戏、显卡驱动和显示模式；仅建议用于单人游戏，不要在联机或反作弊游戏中使用。
- **模组工坊**：自动扫描 Steam 游戏，也支持手动添加游戏 exe；导入本地 ZIP / 7z / RAR，启用或停用 Mod 时可备份还原、提示同名文件冲突。同一个 N网 Mod 页面的主文件、补丁和可选文件会合并成一个「大项目」，可逐个子文件勾选，下载完成会自动进入工坊。
- **N网下载**：内置官方网页登录与下载流程，下载确认开始后会回到 EPLAY 显示进度，完成后自动导入。N网 API Key 和 AI 翻译 Key 都是**可选**的，不填完全不影响普通下载；详见下方 [N网 API Key 对下载的影响](#api-zh)。
- **风灵月影修改器中心**：按游戏查找并下载官网修改器，可独立启动或「内嵌运行（实验）」。内嵌模式会自动排版、支持垂直滚动；不同修改器的兼容性不同，显示不全时可独立启动。仅限单机使用。
- **手柄与界面**：方向键 / 摇杆按版面移动焦点，右键优先跳到主操作，A 确认、B 返回 / 收起修改器；支持界面字号、深色模式、个人头像与背景、界面音效。
- **自动更新**：启动后检查 GitHub Releases，也可在「设置 → 软件更新」手动检查。发现新版本时首页会出现红色更新提示，确认一次即可自动下载、校验 SHA-256、替换并重启；更新日志会在新版第一次启动时弹出，可点「关闭」、按 `Esc` 或点右上角 `×` 关闭。

![EPLAY 模组工坊](docs/images/mods.png)

### 下载与安装

前往 **[最新 Releases](https://github.com/eviefryec/eplay-releases/releases/latest)**。每次正式发布同时提供两个下载：

| 文件 | 用途 |
|---|---|
| `EPLAY_vX.Y.Z_full.zip` | **首次安装 / 离线安装推荐**（本次为 `EPLAY_v3.75.0_full.zip`）。把整个 ZIP 解压到普通目录（例如 `D:\EPLAY`），再运行里面的 `EPLAY.exe`。不要只复制 exe；同目录的 `payload`、`reframework`、WebView2 的 DLL 和 `使用说明.md` 都要保留。 |
| `EPLAY.exe` | 单个主程序，供 EPLAY 内置的自动更新使用；也可用于替换已有完整安装目录里的同名单个文件。**单独下载它无法组成全新可运行安装。** |

系统需求：**仅 OneXPlayer 3（OP3）**，Windows 10/11 x64，通常需要系统自带的 .NET Framework 4.8；使用内置 N网浏览器需要 Microsoft Edge WebView2 Runtime。程序没有代码签名，Windows SmartScreen 可能提示「未知发布者」，请确认来源后再运行。

压缩包内已自带 [`使用说明.md`](使用说明.md) 与 `update-source.txt`。分享包**不包含**任何人的 API Key、N网登录信息、私人主题、下载的 Mod 或修改器。

<a id="api-zh"></a>
### N网 API Key 对下载的影响（重点）

**结论：不填 N网 API Key 也能用模组工坊和下载 Mod。API Key 只是可选的原生卡片库高级模式，绝不是会员，也不能绕过 N网的免费账号限制。**

![Key 设置向导：N网 Key 和 AI 翻译 Key 都是可选的](docs/images/key-setup.png)

*首次进入模组工坊的 Key 向导：两项 Key 互相独立，都可以不填。*

![N网 Personal API Key 向导：免费账号仍需在官方网页确认下载](docs/images/nexus-api-key.png)

*N网 API Key 向导原文明确提示：免费账号仍需在内置网页确认下载，API Key 不会让免费账号变会员。只复制自己的 Personal API Key，验证后加密保存在本机。*

| 方式 | 在 EPLAY 里怎么用 | 对 N网下载的实际影响 |
|---|---|---|
| **不填 API Key（默认，推荐）** | 点「登录 N网下载 Mod…」打开内置的 N网官方网页，登录你自己的 N网账号并浏览。EPLAY 不读取你的密码、不截取 Cookie。 | 按 N网网页的官方流程下载：免费账号通常要对每个文件点 `Manual Download → Slow Download`，可能需要等倒计时或看广告。下载确认开始后可以回到 EPLAY 看进度，完成后会自动导入工坊。EPLAY 不会绕过这个限制。 |
| **填写自己的 N网 Personal API Key（可选高级）** | EPLAY 用你提供的 Key 向 N网官方验证，启用原生 Mod 卡片库、搜索排序和多文件选择等界面。 | 下载权限由 **Key 所属的 N网账号** 的会员等级决定：**免费账号**的 Key 仍须走官方网页确认下载，EPLAY 不会伪造直链；**Premium 会员账号**的 Key 才可以直接通过官方 API 下载，受 N网 API 配额与规则限制。仅用浏览器登录另一个会员账号，不会改变 EPLAY 里已保存 Key 的账号身份；请用该会员账号生成的新 Key 在向导中验证替换。 |
| **填写 AI 翻译 Key（可选的另一个 Key）** | 只用于把当前 Mod 简介发送给你选择的 OpenAI 兼容接口进行翻译（默认示例 DeepSeek，可改接口地址和模型）。 | **与 N网完全无关**：不影响下载、不代表 N网会员，也不会提交 API Key 到 EPLAY 之外；AI 请求费用由对应服务商收取。 |

**使用 API Key 时请记住：**

- API Key 相当于账号凭证，**不要发给别人，也不要公开截图**。EPLAY 只把 Key 用 Windows DPAPI 加密保存在本机 `%LOCALAPPDATA%\EPLAY`，不会写进 GitHub 仓库或分享包。
- 在 N网的 API 页面只复制 **Personal API Key** 一整串；不要复制 AppID / Application ID / Client ID / Client Secret / 其他应用的 OAuth Token。
- 如果 Key 所属账号是免费账号，即使网页里登录的是会员账号，EPLAY 也会显示 Key 对应的真实账号/套餐；免费 Key 不能 API 直接下载。
- N网 的 API 权限和配额由 N网 决定，可能调整；如果 API 方式不可用，清除 Key 后仍可使用官方网页登录下载。要恢复普通方式：`设置 → 网络与密钥（或接口设置）→ 清空 N网 API Key → 保存设置`。
- N网页面可能要求验证码、地区限制或重新登录；内置网页无法保证永远兼容，失败时可用系统浏览器下载后，再回到模组工坊以「＋ 导入 Mod 压缩包…」导入。

### 数据、更新和注意

- 设置、密钥、Mod 仓库和缓存位于 `%LOCALAPPDATA%\EPLAY`；删除该目录会清掉本机 Key、主题和仓库记录，请谨慎操作。卸载 EPLAY 不会自动删除游戏目录里已经部署的 Mod。
- 更新只替换 EPLAY 主程序，不清 Mod、设置、密钥、游戏文件或修改器。更新时如果 Mod 还在下载，请等下载完成。
- 只有发布者正式上传的 GitHub Release 才会出现在在线更新中；本地测试版本不会自动推送给其他人。
- 完整操作说明、各游戏已确认的 Mod 规则、故障排查与风险提示都在 [使用说明.md](使用说明.md)。

---

<a id="en"></a>

## English

> [!IMPORTANT]
> **Currently adapted ONLY for OneXPlayer 3 (OP3, Intel Arc G3 Extreme / Arc B390, Windows 10/11 x64).** Other OneX models, other handhelds and regular PCs are not supported or tested yet.
>
> EPLAY is an unofficial personal project, not affiliated with OneXPlayer, Intel, Nexus Mods or FLiNG. Use at your own risk; back up game files and follow each game's rules and anti-cheat policies. Do not use mods or trainers in online or anti-cheat games.

![EPLAY home screen](docs/images/home.png)

### What is EPLAY

EPLAY is an all-in-one Windows handheld companion built for the OneXPlayer 3. It brings graphics enhancement, mod management, Nexus Mods downloads, FLiNG trainer downloads and UI personalization into one mouse-, keyboard- and gamepad-friendly window.

### Highlights

- **Graphics enhancement** — Per-game upscaling and frame-generation options (OptiScaler with FSR4 XMX / XeSS / frame generation, plus REFramework management) with install, backup and uninstall/restore actions. Availability depends on the game, driver and display mode; single-player use only.
- **Mod Workshop** — Scan Steam games automatically or add a game exe manually; import local ZIP / 7z / RAR archives; enable/disable with backup and restore, conflict prompts and undeploy. Files from the same Nexus mod page are grouped as one project whose sub-files can be enabled individually. Finished downloads are imported automatically.
- **Nexus Mods downloads** — Sign in and download through the built-in official Nexus Mods web page. After a download starts, EPLAY returns to its own progress view and imports the archive when done. Nexus API keys and AI translation keys are **optional** and never required for normal downloads.
- **FLiNG trainer center** — Find and download official FLiNG trainers per game, then run them separately or try the experimental embedded pane. Embedded trainers lay out automatically and scroll vertically where needed; some trainers work better standalone. Single-player use only.
- **Gamepad and personalization** — D-pad/stick navigation, right on the gamepad jumps to the main action, A confirms, B goes back / collapses an embedded trainer. Adjustable UI font scale, dark mode, custom avatar/background and UI sounds.
- **Built-in updates** — Checks GitHub Releases on startup or from Settings → Software Update. When a new version exists, a red update notice appears on the home screen; one confirmation downloads, verifies SHA-256, swaps the exe and restarts. A dismissible changelog pops up on the first start of the new version (Close, `Esc` or the title-bar `×`).

![EPLAY Mod Workshop](docs/images/mods.png)

### Download and install

Open **[Latest Releases](https://github.com/eviefryec/eplay-releases/releases/latest)**. Every published release ships two assets:

| File | Purpose |
|---|---|
| `EPLAY_vX.Y.Z_full.zip` | **Recommended for a fresh or offline install** (`EPLAY_v3.75.0_full.zip` for this release). Extract the entire ZIP to a normal folder such as `D:\EPLAY`, then run `EPLAY.exe` inside it. Do not copy only the exe: `payload`, `reframework`, the WebView2 DLLs and the bundled usage guide must stay beside it. |
| `EPLAY.exe` | Single main executable used by EPLAY's built-in automatic updater. It can also replace the exe inside an existing complete installation. **It is not a complete fresh install by itself.** |

Requirements: **OneXPlayer 3 (OP3) only**, Windows 10/11 x64, .NET Framework 4.8 (normally included with Windows), and Microsoft Edge WebView2 Runtime for the embedded Nexus Mods browser. The executable is unsigned, so Windows SmartScreen may say “Unknown publisher”; verify the source before running it.

The ZIP bundles a Chinese [`使用说明.md`](使用说明.md) (usage guide) and `update-source.txt`. Sharing packages contain no personal API keys, Nexus login data, private themes, downloaded mods or trainers.

<a id="api-en"></a>
### How a Nexus API key affects downloads

**Bottom line: you can use the Mod Workshop and download mods without a Nexus API key. The key is only an optional advanced path (native mod-card library). It does not grant Premium membership and cannot bypass Nexus Mods' limits for free accounts.**

![Key setup wizard: both Nexus and AI keys are optional](docs/images/key-setup.png)

*The Key setup wizard shown on first entering Mod Workshop: the Nexus and AI keys are independent and both optional.*

![Nexus Personal API Key guide: free accounts still confirm downloads on the official page](docs/images/nexus-api-key.png)

*The Nexus key guide states this explicitly: API keys do not turn a free account into Premium, and free accounts still confirm downloads in the built-in web page. Copy only your own Personal API Key; it is validated and encrypted on this PC.*

| Mode | What happens inside EPLAY | Effect on Nexus Mods downloads |
|---|---|---|
| **No API key (default, recommended)** | “Log in to Nexus Mods to download” opens the official Nexus Mods website in EPLAY's embedded WebView2 browser. You sign in with your own account. EPLAY does not read your password or scrape cookies. | Downloads follow the official website flow. Free accounts normally click `Manual Download → Slow Download` for each file, possibly waiting through a countdown or ads. Once the download starts, return to EPLAY to watch progress; finished archives are imported automatically. EPLAY does not bypass this flow. |
| **Your own Nexus Personal API Key (optional advanced mode)** | EPLAY validates the key through Nexus's official API and enables its native mod-card library, search/sorting and multi-file selection UI. | Access follows the membership of the account that owns the key: a **free-account key** still requires official web confirmation — EPLAY does not fabricate direct links; a **Premium-account key** can use the official API download path within Nexus's API quotas and rules. Signing in to a Premium account in the browser does not change the account of a key already stored in EPLAY; generate a new key under that Premium account and replace/validate it in the wizard. |
| **AI translation key (a separate optional key)** | Sends only the current mod description to the OpenAI-compatible endpoint you configure (DeepSeek is the default example; endpoint and model are editable). | **Nothing to do with Nexus Mods.** It does not affect downloading, grant membership or get sent anywhere except the configured AI provider. The provider charges for AI requests. |

**Key safety and details:**

- An API key is an account credential. **Never share it or post it in a screenshot.** EPLAY encrypts it with Windows DPAPI at `%LOCALAPPDATA%\EPLAY` on the local PC and never puts it in this repository or a sharing package.
- On Nexus's API page, copy only the whole **Personal API Key**. Do not copy an AppID / Application ID / Client ID / Client Secret or another application's OAuth token.
- With a free-account key, EPLAY reports the real account/tier of that key and free keys cannot use API direct downloads, even if a Premium account is signed in in the browser.
- API availability and quotas are controlled by Nexus Mods and may change. If the API route is unavailable, clear the key and use the official web login/download flow. To switch back: Settings → Network & Keys (or Interface Settings) → clear the Nexus API key → Save.
- CAPTCHAs, region restrictions and login prompts can affect embedded web pages. If the built-in page fails, download with your normal browser and import the archive from Mod Workshop with “Import Mod archive…”.

### Data, updates and notes

- Settings, keys, mod repository and caches live in `%LOCALAPPDATA%\EPLAY`. Deleting that folder removes local keys, themes and repository records; removing EPLAY does not undeploy mods already placed in game folders.
- Updates replace only the EPLAY executable; mods, settings, keys, game files and trainers are kept. Wait for active mod downloads to finish before updating.
- Only releases explicitly uploaded by the maintainer become available through the in-app updater; local development builds are not published automatically.
- The full guide is currently in Chinese: [`使用说明.md`](使用说明.md). It covers setup, per-game mod rules, troubleshooting and safety notes.

---

<sub>This repository hosts release downloads and online-update metadata only. Source code is not published here.</sub>
