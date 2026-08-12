> **[【📖 English README doc】](README.md)**
> **[【📖 简体中文 README 文档】](README.zh-cn.md)**

# 🎤 适用于 Codex Pets 的 MikuStage

MikuStage 是一款根据所提供的初音未来角色参考形象制作的同人像素风 Codex 宠物喵。它保留了她的青绿色长双马尾、耳机、经典舞台服、分离式袖套、长靴以及清晰可见的 `01` 肩部标记喵。

![MikuStage 标准角色预览](docs/assets/mikustage-canonical.png)

> 这是一个非官方个人项目喵。初音未来及相关角色的权利归各自权利持有人所有喵。预览图中的品红色背景是制作时使用的色键，打包后的精灵图集背景为透明喵。

![MikuStage Codex Pets 精灵图集](pets/mikustage/spritesheet.webp)

## ✨ 功能特性

- Codex Pets v2 精灵格式喵
- 8 列 11 行，每个单元格为 `192x208` 喵
- 包含待机、向右/向左移动、挥手、跳跃、失败、等待、工作和审查动画喵
- 包含 16 个顺时针观察方向喵
- 提供确定性图集、透明度、方向盲测、连续性和视觉 QA 产物喵

## 📦 安装

### 💻 PowerShell

请在仓库根目录运行以下命令喵：

```powershell
$target = Join-Path $env:USERPROFILE '.codex\pets\mikustage'
New-Item -ItemType Directory -Force -Path $target | Out-Null
Copy-Item -Force 'pets\mikustage\pet.json', 'pets\mikustage\spritesheet.webp' -Destination $target
```

### 🛠️ 手动安装

将完整的 `pets\mikustage` 目录复制到以下位置喵：

```text
%USERPROFILE%\.codex\pets\mikustage
```

安装目录必须同时包含以下两个文件喵：

```text
%USERPROFILE%\.codex\pets\mikustage\pet.json
%USERPROFILE%\.codex\pets\mikustage\spritesheet.webp
```

打开 **Settings > Pets**，选择 **Refresh**，然后选择 **MikuStage** 喵。如有需要，可使用 `/pet` 或 **Wake Pet** 命令唤醒它喵。自定义宠物存储在本地，不会自动同步到 Web 应用喵。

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
   └─ qa/
      ├─ chroma-despill-extended.json
      ├─ contact-sheet-extended.png
      ├─ direction-blind-pairs.png
      ├─ direction-blind-validation.json
      ├─ direction-blind-verdicts-1.json
      ├─ direction-blind-verdicts-2.json
      ├─ direction-blind-verdicts-3.json
      ├─ direction-blind-verdicts.json
      ├─ direction-semantics.json
      ├─ final-visual-qa.txt
      ├─ look-continuity.json
      ├─ look-directions.png
      ├─ look-mechanics.md
      ├─ previews/
      │  ├─ failed.gif
      │  ├─ idle.gif
      │  ├─ jumping.gif
      │  ├─ review.gif
      │  ├─ running-left.gif
      │  ├─ running-right.gif
      │  ├─ running.gif
      │  ├─ waiting.gif
      │  └─ waving.gif
      ├─ repository-validation.json
      ├─ review.json
      ├─ standard-visual-qa.txt
      └─ validation-extended.json
```

`tmp/` 目录和 `.venv/` 已有意从版本控制中排除喵。请仅将 API 密钥与中转配置保存在 `tmp/private/` 下，切勿提交这些文件喵。

## ✅ 验证

打包后的 WebP 为 RGBA 格式，尺寸严格为 `1536x2288`，并声明了 `spriteVersionNumber: 2` 喵。确定性 v2 验证、色键清理、三次独立方向盲测、带标签的方向语义、连续性指标和最终视觉 QA 均保存在 `docs/qa/` 下喵。
