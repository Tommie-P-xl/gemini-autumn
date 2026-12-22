<p align="center">
  <img src="assets/logo.svg" width="96" alt="Gemini Autumn Logo" />
</p>

<h1 align="center">Gemini Autumn</h1>

<p align="center">
  A paired <strong>Dark &amp; Light</strong> UI theme plugin for <strong>Google Antigravity</strong>, inspired by an autumn ginkgo &amp; chibi Gemini motif.
</p>

<p align="center">
  <a href="README.md"><img src="docs/btn-en-active.svg" alt="English" height="30" /></a>
  &nbsp;
  <a href="README.zh-CN.md"><img src="docs/btn-zh.svg" alt="简体中文" height="30" /></a>
</p>

<p align="center">
  <a href="#highlights">Highlights</a> · <a href="#-ai-agent-one-click-install">AI Agent Install</a> · <a href="#manual-installation">Manual Install</a> · <a href="#color-palette">Palette</a> · <a href="#license--artwork-notice">License</a>
</p>

<p align="center">
  <img src="docs/preview.png" alt="Gemini Autumn Theme Preview" width="100%" />
</p>

---

## Highlights

- **Paired Dark & Light modes** sharing the preset label `Gemini Autumn`:
  - **Dark (`Midnight Ginkgo / 暮夜银杏`)** — Twilight-plum base (`#191426`), velvety lavender-plum sidebar (`#221938`), periwinkle-violet primary (`#9e8df8`), and warm ginkgo gold accents (`#f5cb61` / `#fac532`).
  - **Light (`Sunlit Ginkgo / 晴空银杏`)** — Sunlit cream base (`#fbf7f2`), soft lilac sidebar (`#ece4f8`), indigo-violet primary (`#6248c7`), and honey-amber accents (`#9e6200`).
- **Accessible contrast** — All body copy, primary controls, status tokens, and 18 Prism syntax-highlighting tokens pass WCAG AA (Dark body `14.06:1–15.50:1`, Light body `14.80:1–15.54:1`, primary buttons `6.42:1–6.72:1`).
- **Layered wallpapers**:
  - `home` — Crisp 16:9 (`1344×756`) day & twilight autumn ginkgo illustrations aligned with the Home vertical fade mask.
  - `chat` — Lightweight animated SVGs (`~58 KiB`) with swaying golden ginkgo branches, drifting leaves, twinkling four-point stars, a soft constellation strip visible through translucent right-side panels, and an embedded high-resolution transparent chibi cutout in the bottom-right corner. Respects `prefers-reduced-motion`.
  - `chatColumn` — Stretch-safe celestial bookmark rails and corner star brackets that adapt cleanly to any window width without horizontal distortion.
- **Self-contained & safe** — Zero external subresources, zero scripts, zero tracking, zero secrets.

---

## 🤖 AI Agent One-Click Install

Copy and paste the prompt below directly to your AI Agent (Antigravity, Codex, Claude Code, Gemini CLI, etc.):

```text
Please install the Antigravity UI theme plugin from https://github.com/Tommie-P-xl/gemini-autumn automatically:
1. Install it into my global plugins folder as `gemini-autumn`:
   - Windows: `%USERPROFILE%\.gemini\config\plugins\gemini-autumn`
   - macOS / Linux: `~/.gemini/config/plugins/gemini-autumn`
   (Use `git clone --depth 1 https://github.com/Tommie-P-xl/gemini-autumn.git <target>`, or download and extract the GitHub main-branch ZIP if `git` is unavailable. If the folder already exists, ask before updating or overwriting.)
2. Verify there is no extra nested directory so `plugin.json`, `themes/gemini-autumn-dark.json`, `themes/gemini-autumn-light.json`, and `assets/` sit directly inside `<target>`.
3. Do NOT edit `~/.gemini/config/config.json` manually or switch my active theme directly.
4. Once done, give me the plugin link `[Gemini Autumn](customization://gemini-autumn)` and remind me to click **Apply** under **Themes** (or select **Gemini Autumn** under **Settings > Appearance > Preset**).
```

---

## Manual Installation

### Option A: `git clone` (Recommended)

**Windows (PowerShell):**
```powershell
git clone --depth 1 https://github.com/Tommie-P-xl/gemini-autumn.git "$env:USERPROFILE\.gemini\config\plugins\gemini-autumn"
```

**macOS / Linux:**
```bash
git clone --depth 1 https://github.com/Tommie-P-xl/gemini-autumn.git ~/.gemini/config/plugins/gemini-autumn
```

### Option B: Download ZIP

1. Download the archive from GitHub (**Code → Download ZIP**).
2. Extract it into your global plugins folder and rename the extracted folder from `gemini-autumn-main` to `gemini-autumn`:
   - **Windows:** `%USERPROFILE%\.gemini\config\plugins\gemini-autumn\`
   - **macOS / Linux:** `~/.gemini/config/plugins/gemini-autumn/`
3. Double-check that `plugin.json` is directly inside `gemini-autumn/` (no extra nested folder).

### Apply the Theme

1. Open Antigravity (refresh or restart if the newly added folder is not listed yet).
2. Open **Plugins / Customizations** → **Gemini Autumn** and ensure it is enabled.
3. Click **Apply** on either the Dark or Light card under **Themes** (or choose **Gemini Autumn** anytime in **Settings > Appearance > Preset**).
4. Open a **New chat** (Home) and any conversation to see all wallpapers.

### Update / Uninstall

- **Update:** run `git pull` inside the `gemini-autumn` plugin directory.
- **Uninstall:** switch back to `Default` under **Settings > Appearance > Preset**, then uninstall from the **Gemini Autumn** page in **Customizations** or delete the `gemini-autumn` folder.

---

## Color Palette

| Token | Dark (`Midnight Ginkgo`) | Light (`Sunlit Ginkgo`) |
| --- | --- | --- |
| `background` | `#191426` | `#fbf7f2` |
| `sidebar` | `#221938` | `#ece4f8` |
| `card` | `#261e3c` | `#fffdf9` |
| `foreground` | `#f2ecf8` | `#2b1c3a` |
| `primary` / `primaryForeground` | `#9e8df8` / `#161024` | `#6248c7` / `#ffffff` |
| `codeForeground` | `#f5cb61` | `#6b3fa0` |
| `link` | `#9ac6f7` | `#2b6cb0` |
| `success` / `warning` / `error` | `#7dd6b2` / `#f7c84b` / `#f28ba8` | `#1f7a5a` / `#9e6200` / `#b83260` |

## Repository Structure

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
│   ├── preview.png                 # Showcase preview
│   └── btn-*.svg                   # Language switcher pill buttons
├── LICENSE
├── README.md                       # English documentation (default)
└── README.zh-CN.md                 # Simplified Chinese documentation
```

## Known Limitations

- The current Antigravity theme plugin spec supports wallpaper slots for `home`, `chat`, and `chatColumn` only — there is no dedicated wallpaper slot for the left or right sidebar. Left sidebar styling is tuned via solid `sidebar` / `sidebarStrong` tokens, while the right-side panel softly reveals the decorated right edge of `chat` wherever the panel background is translucent.

## License & Artwork Notice

- Theme configuration files, color palettes, plugin manifest, docs, and SVG layout/animation code are released under the [MIT License](LICENSE).
- The chibi character motif and generated wallpaper illustrations are fan-art-inspired derivative assets provided for non-commercial personal customization. All rights to the original character/reference design belong to their respective creators. If you are the original artist and would like credit added or any asset removed, please open a GitHub Issue.
