# Trae Themes（暗色 / 深蓝 / 亮色）

Trae CN 编辑器内置三套主题的完整移植，可直接在 Cursor / VS Code 使用：

| 主题 label | 对应 Trae 名称 | 类型 | 编辑器底色 |
| --- | --- | --- | --- |
| `Trae Dark` | Trae 暗色 | dark | `#1A1B1D` |
| `Trae Deep Blue` | Trae 深蓝 | dark | `#181D27` |
| `Trae Light` | Trae 亮色 | light | `#FFF` |

## 预览

三张样张按各主题主题文件里的真实色值渲染（编辑器底色、行号、标签栏、状态栏、语法色、侧边栏边框、Git 改动标记都取自 JSON，非手工估色）。

**Trae Dark**

![Trae Dark](preview-dark.png)

**Trae Deep Blue**

![Trae Deep Blue](preview-deep-blue.png)

**Trae Light**

![Trae Light](preview-light.png)

## 来源

从本机安装的 Trae CN 应用包内提取，非目测估值：

```
/Applications/Trae CN.app/Contents/Resources/app/extensions/theme-icube/themes/
├── dark_color.json   # ICube Dark，122 条颜色底
├── dark_vs.json      # include dark_color，128 条颜色 + 52 条 tokenColors
├── dark_plus.json    # include dark_vs，16 条 tokenColors + 4 条语义色
├── dark_blue.json    # include dark_plus，138 条颜色（深蓝的界面调色）
├── light_color.json  # ICube Light，122 条颜色底
├── light_vs.json     # include light_color，28 条颜色 + 51 条 tokenColors
├── light_plus.json   # include light_vs，17 条 tokenColors + 4 条语义色
└── light.json        # include light_plus，117 条颜色（亮色的界面调色）
```

三套在 Trae 里都是 include 链，单独一个文件跑不起来，所以本项目按链路顺序合并成三份独立主题（颜色后层覆盖前层，tokenColors 依次追加，语义色同理）：

| 合并顺序（底 → 顶） | 结果 |
| --- | --- |
| `dark_color` → `dark_vs` → `dark_plus` | 250 colors / 68 tokenColors / 4 semantic |
| `dark_color` → `dark_vs` → `dark_plus` → `dark_blue` | 259 colors / 68 tokenColors / 4 semantic |
| `light_color` → `light_vs` → `light_plus` → `light` | 257 colors / 68 tokenColors / 4 semantic |

深蓝只改界面底色，语法色与暗色同一套（都继承 `dark_plus`）；亮色自带完整的一套浅色语法色。

## 调色板速览

### Trae Dark

| 用途 | 色值 |
| --- | --- |
| 编辑器背景 / 正文 | `#1A1B1D` / `#D1D3DB` |
| 行号 / 当前行行号 | `#979AA4` / `#E0E3EE` |
| 当前行高亮 | `#292c34` |
| 选中背景 | `#3579FF47` |
| 侧边栏 / 活动栏 / 标题栏 | `#1A1B1D` / `#222427` / `#222427` |
| 标签栏背景 / 标签顶部线 | `#17191A` / `#FFFFFF` |
| 关键字（`keyword`、`storage`） | `#B38CFF` |
| 控制流（`if` `return`） | `#B38CFF` |
| 函数名 | `#F29D79` |
| 类型 / 类名 | `#81CFE0` |
| 变量 / 参数 | `#DED47E` |
| 常量 / 枚举成员 | `#80BBFF` |
| 对象键 / 属性名 | `#E0E3EE` |
| 字符串 | `#82D99F` |
| 数字 | `#F48CCA` |
| 注释 | `#737780` |
| 运算符 / 括号定义 | `#D5D8E0` |
| 标签名（HTML/JSX） | `#F2858C` |
| 错误 / 无效 | `#CC4B53` |

### Trae Deep Blue

| 用途 | 色值 |
| --- | --- |
| 编辑器背景 / 侧边栏 | `#181D27` |
| 活动栏 / 标题栏 | `#232A35` |
| 正文 | `#D1D3DB` |
| 行号 | `#979AA4` |
| 当前行高亮 | `#282B3A` |
| 标签栏背景 / 活动标签底 | `#17191A` / `#B0C0F40F` |
| 进度条 | `#387BFF` |
| 语法色 | 与 `Trae Dark` 一致 |

### Trae Light

| 用途 | 色值 |
| --- | --- |
| 编辑器背景 / 侧边栏 | `#FFF` |
| 活动栏 / 标题栏 | `#EDEFF2` |
| 正文 / 行号 | `#31353A` / `#72767B` |
| 函数名 | `#4078F2` |
| 类型 / 类名 | `#B15EF2` |
| 控制流 | `#5F36B2` |
| 变量 | `#C99100` |
| 常量 / 数字字面量 | `#986801` |
| 字符串 | `#008880` |
| 数字 | `#E54595` |
| 注释 | `#8393A3` |
| 标签名 | `#E24864` |

## 与 Trae 原版的差异

三套完全一致的处理方式：

- **终端 16 色**：Trae 主题文件里没有定义 `terminal.ansi*`，运行时用的是编辑器内置默认值。这里同样不写死，交给宿主默认，保持行为一致。
- **状态栏背景**：原值为 `#0000`（全透明），靠 Trae 自绘。移植后由 Cursor 按透明处理，视觉上贴合标题栏。
- **`icube.*` 私有色键**：Trae 自定义的 20 余个键（如 `icube.colorBg1`）原样保留，Cursor 不认识会自动忽略。
- **色值零改动**：三套的 colors / tokenColors / 语义色全部原样搬运，未做任何亮度或透明度调整；`editorUnnecessaryCode.opacity` 保持原值 `#00000080`。
- **新增侧边栏右边框**：Trae 原主题没有定义 `sideBar.border`，而侧边栏与编辑器同底色（暗色都是 `#1A1B1D`），视觉上糊成一片。本版补了一条竖线，色值取自各套自身已有的分隔色系：暗色 `#E0E2F22E`（在 `#1A1B1D` 上呈 `#3E3F43`）、深蓝 `#B0C0F42E`（呈 `#333A4C`）、亮色 `#4D6B992e`（在 `#FFF` 上呈 `#DFE4ED`）。
- **亮色底栏文字**：Trae 亮色把 `statusBar.background` 设成 `#0000`（透明，靠 Trae 自绘），却没定义 `statusBar.foreground`，Cursor 里透明底露出浅灰工作区、文字却沿用 VS Code 的白色默认值，底栏等于看不见。本版为亮色补 `statusBar.foreground` / `statusBar.noFolderForeground` 为 `#31353A`（同编辑器正文色），在浅灰底上对比度约 10:1。

- **Git 改动文件统一蓝色**：Trae 原主题没定义 `gitDecoration.*`，Cursor 里走 VS Code 默认的黄（已修改 `#E2C08D`）和绿（新增/未跟踪 `#73C991`），与这套配色不搭。本版把 `modified` / `added` / `untracked` / `renamed` / `deleted` / `stageModified` / `stageDeleted` 七个状态统一成各套自己的蓝色：暗色与深蓝用 `#80BBFF`（原主题常量色），亮色用 `#2F6AE5`（沿用 `#4078F2` 函数蓝色相压深一档，白底对比度 4.9:1）。`ignored` 保持灰色、`conflicting` 保持红色，避免忽略文件和冲突告警失去提示。

以上三条是本版相对 Trae 原版仅有的主动改动，其余色值一律未动。
- 原文件里有一处笔误 `"button.separator": "#ODOEOF2E"`（含字母 O），属无效色值，一并保留未改。

## 安装

已通过 VSIX 安装到：`~/.cursor/extensions/local.trae-dark-1.1.4`

1. `⌘⇧P` → `Developer: Reload Window`
2. `⌘K ⌘T` → 选择 `Trae Dark` / `Trae Deep Blue` / `Trae Light`

## 目录结构

```
Trae Dark/
├── package.json
├── README.md
├── preview-dark.png          # 预览样张（2880×1800）
├── preview-deep-blue.png
├── preview-light.png
└── themes/
    ├── trae-dark-color-theme.json
    ├── trae-deep-blue-color-theme.json
    └── trae-light-color-theme.json
```