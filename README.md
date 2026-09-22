> **[【📖 English README doc】](README.md)**
> **[【📖 简体中文 README 文档】](README.zh-cn.md)**

# 🎤 MikuStage for Codex Pets

MikuStage is a fan-made pixel-art Codex pet based on the supplied Hatsune Miku character references. It preserves her long cyan-teal twin tails, headset, classic stage outfit, detached sleeves, boots, and visible `01` shoulder marking.

![MikuStage canonical character preview](docs/assets/mikustage-canonical.png)

> This is an unofficial personal project. Hatsune Miku and related character rights belong to their respective rights holders. The magenta preview background is a production chroma key; the packaged spritesheet is transparent.

![MikuStage Codex Pets spritesheet](pets/mikustage/spritesheet.webp)

![MikuStage running in Codex](docs/images/preview/preview.png)

## ✨ Features

- Codex Pets sprite format v2
- 8 columns by 11 rows with `192x208` cells
- Idle, right/left movement, waving, jumping, failed, waiting, working, and review animations
- 16 clockwise look directions
- Validated RGBA spritesheet with complete animation and look-direction coverage

## 📦 Install

### Windows (PowerShell)

Run from the repository root:

```powershell
$target = Join-Path $env:USERPROFILE '.codex\pets\mikustage'
New-Item -ItemType Directory -Force -Path $target | Out-Null
Copy-Item -Force 'pets\mikustage\pet.json', 'pets\mikustage\spritesheet.webp' -Destination $target
```

### macOS (Terminal)

Run from the repository root:

```bash
target="$HOME/.codex/pets/mikustage"
mkdir -p "$target"
cp pets/mikustage/pet.json pets/mikustage/spritesheet.webp "$target/"
```

### Linux (Terminal)

Run the same POSIX-shell command from the repository root:

```bash
target="$HOME/.codex/pets/mikustage"
mkdir -p "$target"
cp pets/mikustage/pet.json pets/mikustage/spritesheet.webp "$target/"
```

### Choose MikuStage

On macOS or Windows, open **Settings > Pets**, select **Refresh**, then choose **MikuStage**. Use `/pet` or **Show pet** when needed. On Linux, start an interactive Codex CLI session and run `/pets mikustage`. Terminal pets require Kitty graphics or Sixel support and are unavailable in tmux and Zellij. Custom pets stay local and do not automatically sync to ChatGPT web.

## 🗑️ Uninstall

Close Codex and remove:

```text
%USERPROFILE%\.codex\pets\mikustage
```

## 🗂️ Repository layout

```text
.
├─ .gitattributes
├─ .gitignore
├─ README.md
├─ README.zh-cn.md
├─ pets/
│  └─ mikustage/
│     ├─ pet.json
│     └─ spritesheet.webp
└─ docs/
   ├─ assets/
   │  └─ mikustage-canonical.png
   └─ images/
      └─ preview/
         └─ preview.png
```

The `tmp/` directory and `.venv/` are intentionally excluded from version control. Keep API keys and relay configuration only under `tmp/private/`; never commit them.

## ✅ Validation

The packaged WebP is RGBA, exactly `1536x2288`, and declares `spriteVersionNumber: 2`.
