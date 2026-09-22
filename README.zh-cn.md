> **[【📖 English README doc】](README.md)**
> **[【📖 简体中文 README 文档】](README.zh-cn.md)**

# 🎤 适用于 Codex Pets 的 MikuStage

MikuStage 是一款根据所提供的初音未来角色参考形象制作的同人像素风 Codex 宠物喵。它保留了她的青绿色长双马尾、耳机、经典舞台服、分离式袖套、长靴以及清晰可见的 `01` 肩部标记喵。

![MikuStage 标准角色预览](docs/assets/mikustage-canonical.png)

> 这是一个非官方个人项目喵。初音未来及相关角色的权利归各自权利持有人所有喵。预览图中的品红色背景是制作时使用的色键，打包后的精灵图集背景为透明喵。

![MikuStage Codex Pets 精灵图集](pets/mikustage/spritesheet.webp)

![MikuStage 在 Codex 中运行](docs/images/preview/preview.png)

## ✨ 功能特性

- Codex Pets v2 精灵格式喵
- 8 列 11 行，每个单元格为 `192x208` 喵
- 包含待机、向右/向左移动、挥手、跳跃、失败、等待、工作和审查动画喵
- 包含 16 个顺时针观察方向喵
- 已验证 RGBA 精灵图集，包含完整动画和观察方向覆盖喵

## 📦 安装

### Windows（PowerShell）

请在仓库根目录运行：

```powershell
$target = Join-Path $env:USERPROFILE '.codex\pets\mikustage'
New-Item -ItemType Directory -Force -Path $target | Out-Null
Copy-Item -Force 'pets\mikustage\pet.json', 'pets\mikustage\spritesheet.webp' -Destination $target
```

### macOS（终端）

请在仓库根目录运行：

```bash
target="$HOME/.codex/pets/mikustage"
mkdir -p "$target"
cp pets/mikustage/pet.json pets/mikustage/spritesheet.webp "$target/"
```

### Linux（终端）

请在仓库根目录运行相同的 POSIX shell 命令：

```bash
target="$HOME/.codex/pets/mikustage"
mkdir -p "$target"
cp pets/mikustage/pet.json pets/mikustage/spritesheet.webp "$target/"
```

### 选择 MikuStage

在 macOS 或 Windows 中，打开 **Settings > Pets**，选择 **Refresh**，再选择 **MikuStage**。需要时使用 `/pet` 或 **Show pet**。在 Linux 中，启动交互式 Codex CLI 会话并运行 `/pets mikustage`。终端宠物需要支持 Kitty 图形协议或 Sixel，且不支持 tmux 和 Zellij。自定义宠物仅保存在本机，不会自动同步到 ChatGPT 网页版。

## 🗑️ 卸载

关闭 Codex，然后删除以下目录喵：

```text
%USERPROFILE%\.codex\pets\mikustage
```

## 🗂️ 仓库结构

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

`tmp/` 目录和 `.venv/` 已有意从版本控制中排除喵。请仅将 API 密钥与中转配置保存在 `tmp/private/` 下，切勿提交这些文件喵。

## ✅ 验证

打包后的 WebP 为 RGBA 格式，尺寸严格为 `1536x2288`，并声明了 `spriteVersionNumber: 2` 喵。
