<p align="center">
  <img src="assets/logo.svg" width="96" alt="Gemini Autumn Logo" />
</p>

<h1 align="center">Gemini Autumn</h1>

<p align="center">
  A paired <strong>Dark &amp; Light</strong> UI theme plugin for <strong>Google Antigravity</strong>, inspired by an autumn ginkgo &amp; chibi Gemini motif.<br />
  一套为 <strong>Google Antigravity</strong> 定制的深浅双模式主题插件，灵感源自秋日银杏与 Q 版 Gemini 形象。
</p>

<p align="center">
  <a href="#english">English</a> · <a href="#简体中文">简体中文</a> · <a href="#-ai-agent-one-click-install">AI Agent Install</a> · <a href="#-ai-agent-一键自动安装">AI Agent 一键安装</a>
</p>

<p align="center">
  <img src="docs/preview.png" alt="Gemini Autumn Theme Preview" width="100%" />
</p>

---

## English

### Highlights

- **Paired Dark & Light modes** sharing the preset label `Gemini Autumn`:
  - **Dark (`暮夜银杏`)** — Twilight-plum base (`#191426`), velvety lavender-plum sidebar (`#221938`), periwinkle-violet primary (`#9e8df8`), and warm ginkgo gold accents (`#f5cb61` / `#fac532`).
  - **Light (`晴空银杏`)** — Sunlit cream base (`#fbf7f2`), soft lilac sidebar (`#ece4f8`), indigo-violet primary (`#6248c7`), and honey-amber accents (`#9e6200`).
- **Accessible contrast** — All body copy, primary controls, status tokens, and 18 Prism syntax-highlighting tokens pass WCAG AA (Dark body `14.06:1–15.50:1`, Light body `14.80:1–15.54:1`, primary buttons `6.42:1–6.72:1`).
- **Layered wallpapers**:
  - `home` — Crisp 16:9 (`1344×756`) day & twilight autumn ginkgo illustrations aligned with the Home vertical fade mask.
  - `chat` — Lightweight animated SVGs (`~58 KiB`) with swaying golden ginkgo branches, drifting leaves, twinkling four-point stars, a soft constellation strip visible through translucent right-side panels, and an embedded high-resolution transparent chibi cutout in the bottom-right corner. Respects `prefers-reduced-motion`.
  - `chatColumn` — Stretch-safe celestial bookmark rails and corner star brackets that adapt cleanly to any window width without horizontal distortion.
- **Self-contained & safe** — Zero external subresources, zero scripts, zero tracking, zero secrets.

---

### 🤖 AI Agent One-Click Install

Copy and paste the prompt below directly to your AI Agent (Antigravity, Codex, Claude Code, Gemini CLI, etc.):

```text
Please install the Antigravity UI theme plugin from https://github.com/Tommie-P-xl/gemini-autumn automatically:
1. Install it into my global plugins folder as `gemini-autumn`:
   - Windows: `%USERPROFILE%\.gemini\config\plugins\gemini-autumn`
   - macOS / Linux: `~/.gemini/config/plugins/gemini-autumn`
   (Use `git clone --depth 1 https://github.com/Tommie-P-xl/gemini-autumn.git <target>`, or download and extract the GitHub main-branch ZIP if `git` is unavailable. If the folder already exists, pull updates or ask before overwriting.)
2. Verify there is no extra nested directory so `plugin.json`, `themes/gemini-autumn-dark.json`, `themes/gemini-autumn-light.json`, and `assets/` sit directly inside `<target>`.
3. Do NOT edit `~/.gemini/config/config.json` manually or switch my active theme directly.
4. Once done, give me the plugin link `[Gemini Autumn](customization://gemini-autumn)` and remind me to click **Apply** under **Themes** (or select **Gemini Autumn** under **Settings > Appearance > Preset**).
```

---

### Manual Installation

#### Option A: `git clone` (Recommended)

**Windows (PowerShell):**
```powershell
git clone --depth 1 https://github.com/Tommie-P-xl/gemini-autumn.git "$env:USERPROFILE\.gemini\config\plugins\gemini-autumn"
```

**macOS / Linux:**
```bash
git clone --depth 1 https://github.com/Tommie-P-xl/gemini-autumn.git ~/.gemini/config/plugins/gemini-autumn
```

#### Option B: Download ZIP

1. Download the archive from GitHub (**Code → Download ZIP**).
2. Extract it into your global plugins folder and rename the extracted folder from `gemini-autumn-main` to `gemini-autumn`:
   - **Windows:** `%USERPROFILE%\.gemini\config\plugins\gemini-autumn\`
   - **macOS / Linux:** `~/.gemini/config/plugins/gemini-autumn/`
3. Double-check that `plugin.json` is directly inside `gemini-autumn/` (no extra nested folder).

#### Apply the Theme

1. Open Antigravity (refresh or restart if the newly added folder is not listed yet).
2. Open **Plugins / Customizations** → **Gemini Autumn** and ensure it is enabled.
3. Click **Apply** on either the Dark or Light card under **Themes** (or choose **Gemini Autumn** anytime in **Settings > Appearance > Preset**).
4. Open a **New chat** (Home) and any conversation to see all wallpapers.

#### Update / Uninstall

- **Update:** run `git pull` inside the `gemini-autumn` plugin directory.
- **Uninstall:** remove it from the **Gemini Autumn** page in **Customizations**, or delete the `gemini-autumn` folder after switching back to `Default` under **Settings > Appearance > Preset**.

---

### Color Palette

| Token | Dark (`暮夜银杏`) | Light (`晴空银杏`) |
| --- | --- | --- |
| `background` | `#191426` | `#fbf7f2` |
| `sidebar` | `#221938` | `#ece4f8` |
| `card` | `#261e3c` | `#fffdf9` |
| `foreground` | `#f2ecf8` | `#2b1c3a` |
| `primary` / `primaryForeground` | `#9e8df8` / `#161024` | `#6248c7` / `#ffffff` |
| `codeForeground` | `#f5cb61` | `#6b3fa0` |
| `link` | `#9ac6f7` | `#2b6cb0` |
| `success` / `warning` / `error` | `#7dd6b2` / `#f7c84b` / `#f28ba8` | `#1f7a5a` / `#9e6200` / `#b83260` |

### Repository Structure

```text
gemini-autumn/
├── plugin.json                     # Plugin manifest
├── themes/
│   ├── gemini-autumn-dark.json     # Dark theme preset & syntax colors
│   └── gemini-autumn-light.json    # Light theme preset & syntax colors
├── assets/
│   ├── logo.svg                    # Plugin icon
│   ├── home-dark.jpg               # Dark Home wallpaper (1344×756)
│   ├── home-light.jpg              # Light Home wallpaper (1344×756)
│   ├── chat-dark.svg               # Animated Dark Chat wallpaper + chibi cutout
│   ├── chat-light.svg              # Animated Light Chat wallpaper + chibi cutout
│   ├── chat-column-dark.svg        # Stretch-safe Dark reading column overlay
│   └── chat-column-light.svg       # Stretch-safe Light reading column overlay
├── docs/
│   └── preview.png                 # Showcase preview
├── LICENSE
└── README.md
```

### Known Limitations

- The current Antigravity theme plugin spec supports wallpaper slots for `home`, `chat`, and `chatColumn` only — there is no dedicated wallpaper slot for the left or right sidebar. Left sidebar styling is tuned via solid `sidebar` / `sidebarStrong` tokens, while the right-side panel softly reveals the decorated right edge of `chat` wherever the panel background is translucent.

### License & Artwork Notice

- Theme configuration files, color palettes, plugin manifest, docs, and SVG layout/animation code are released under the [MIT License](LICENSE).
- The chibi character motif and generated wallpaper illustrations are fan-art-inspired derivative assets provided for non-commercial personal customization. All rights to the original character/reference design belong to their respective creators. If you are the original artist and would like credit added or any asset removed, please open a GitHub Issue.

---

## 简体中文

### 主题特色

- **深浅双模式成套配色**，在预设列表中统一显示为 `Gemini Autumn`：
  - **深色 · 暮夜银杏（Dark）**：柔雾暮紫底色 `#191426`、提亮暮紫侧边栏 `#221938`、星紫主色 `#9e8df8`、银杏金高亮 `#f5cb61` / `#fac532`。
  - **浅色 · 晴空银杏（Light）**：暖米纸底色 `#fbf7f2`、淡薰衣草侧边栏 `#ece4f8`、靛紫主色 `#6248c7`、蜜琥珀点缀 `#9e6200`。
- **高可读对比度**：正文、按钮、状态色与 18 项 Prism 语法高亮均通过 WCAG AA 校验（深色正文对比度 `14.06:1–15.50:1`，浅色正文 `14.80:1–15.54:1`，主按钮 `6.42:1–6.72:1`）。
- **多层壁纸与动效**：
  - `home`：日夜同构图的 `1344×756` 高清横版银杏插画，已按首页纵向渐变遮罩调校构图。
  - `chat`：约 `58 KiB` 轻量动态 SVG，包含摇曳金色银杏枝蔓、缓落银杏叶、闪烁四芒星、右侧半透明面板可透出的星轨装饰，以及右下角内嵌高清透明 Q 版角色抠图；支持 `prefers-reduced-motion`。
  - `chatColumn`：无拉伸的星轨竖线与四角书签角标，在任意窗口宽度下均不变形。
- **纯本地自包含**：无外链、无脚本、无统计、无敏感信息。

---

### 🤖 AI Agent 一键自动安装

直接把下面这段话复制发送给你的 AI Agent（Antigravity、Codex、Claude Code、Gemini CLI 等），即可自动完成下载和校验：

```text
请帮我从 https://github.com/Tommie-P-xl/gemini-autumn 自动安装 Antigravity 主题插件：
1. 安装到我的全局插件目录 `gemini-autumn`：
   - Windows：`%USERPROFILE%\.gemini\config\plugins\gemini-autumn`
   - macOS / Linux：`~/.gemini/config/plugins/gemini-autumn`
   （优先使用 `git clone --depth 1 https://github.com/Tommie-P-xl/gemini-autumn.git <目标目录>`；如果本机没有 `git`，改为下载仓库 main 分支 ZIP 并解压。如果目标目录已存在，先询问我是否更新或覆盖。）
2. 检查目录层级，确保没有多套一层文件夹：`plugin.json`、`themes/gemini-autumn-dark.json`、`themes/gemini-autumn-light.json` 和 `assets/` 应直接位于 `gemini-autumn/` 下。
3. 不要手动修改 `~/.gemini/config/config.json`，也不要擅自切换我当前正在使用的主题。
4. 安装完成后，给我 `[Gemini Autumn](customization://gemini-autumn)` 插件链接，并提醒我在 **Themes** 下点击 **Apply**（或在 **Settings > Appearance > Preset** 中选择 **Gemini Autumn**）。
```

---

### 手动安装

#### 方式一：`git clone`（推荐）

**Windows（PowerShell）：**
```powershell
git clone --depth 1 https://github.com/Tommie-P-xl/gemini-autumn.git "$env:USERPROFILE\.gemini\config\plugins\gemini-autumn"
```

**macOS / Linux：**
```bash
git clone --depth 1 https://github.com/Tommie-P-xl/gemini-autumn.git ~/.gemini/config/plugins/gemini-autumn
```

#### 方式二：下载 ZIP 压缩包

1. 在 GitHub 页面点击 **Code → Download ZIP** 下载压缩包。
2. 解压到全局插件目录，并将文件夹名从 `gemini-autumn-main` 改为 `gemini-autumn`：
   - **Windows**：`%USERPROFILE%\.gemini\config\plugins\gemini-autumn\`
   - **macOS / Linux**：`~/.gemini/config/plugins/gemini-autumn/`
3. 确认不要多套一层目录，打开 `gemini-autumn/` 后应直接看到 `plugin.json`。

#### 启用方式

1. 打开 Antigravity（若未立刻出现新插件卡片，刷新界面或重启一次客户端）。
2. 打开 **Plugins / Customizations** → **Gemini Autumn**，确认处于启用状态。
3. 在 **Themes** 下点击 Dark 或 Light 卡片上的 **Apply**；也可随时在 **Settings > Appearance > Preset** 中切换深浅模式或切回 `Default`。
4. 打开 **New chat**（Home）或任意对话即可预览全部壁纸与动态效果。

#### 更新与卸载

- **更新**：在 `gemini-autumn` 插件目录下执行 `git pull`。
- **卸载**：先在 **Settings > Appearance > Preset** 中切回 `Default`，再在 **Customizations** 里的 **Gemini Autumn** 页面卸载或直接删除 `gemini-autumn` 文件夹。

---

### 配色一览

| Token | 深色（暮夜银杏） | 浅色（晴空银杏） |
| --- | --- | --- |
| `background` | `#191426` | `#fbf7f2` |
| `sidebar` | `#221938` | `#ece4f8` |
| `card` | `#261e3c` | `#fffdf9` |
| `foreground` | `#f2ecf8` | `#2b1c3a` |
| `primary` / `primaryForeground` | `#9e8df8` / `#161024` | `#6248c7` / `#ffffff` |
| `codeForeground` | `#f5cb61` | `#6b3fa0` |
| `link` | `#9ac6f7` | `#2b6cb0` |
| `success` / `warning` / `error` | `#7dd6b2` / `#f7c84b` / `#f28ba8` | `#1f7a5a` / `#9e6200` / `#b83260` |

### 已知限制

- 当前 Antigravity 主题插件规范仅开放 `home`、`chat`、`chatColumn` 三个壁纸槽位，暂不支持为左侧边栏或右侧面板单独指定壁纸文件。左侧边栏通过 `sidebar` / `sidebarStrong` 调色融合；右侧面板由于背景半透明，会自动柔和透出 `chat` 壁纸右侧边缘的银杏枝蔓、星轨与角色立绘装饰。

### 开源协议与素材说明

- 本仓库的主题配置文件、配色方案、插件清单、文档及 SVG 结构/动画代码采用 [MIT License](LICENSE) 开源。
- 角色形象创意与衍生插画素材仅供非商业个人界面美化交流使用，原角色/参考作品相关权利归原作者所有。如原作者希望补充署名或移除相关素材，欢迎随时提交 GitHub Issue。
