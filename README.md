# MySkills

个人沉淀的可复用技能（DSH / Claude Skills 格式）。每个技能是一个独立目录，
里面有一份 `SKILL.md`（带 YAML front matter），需要时再附带 `references/`（长文档）
和 `scripts/`（可直接运行的实现与测试）。

这些不是"提示词"，而是**带断言的工作约定**：每份 `SKILL.md` 末尾都有自检清单，
能用脚本量出来的就不靠眼睛看。

## 技能列表

| 目录 | 名称 | 一句话 |
|---|---|---|
| [`design-golden-ui/`](design-golden-ui/) | DesignGoldenUI | 窗口第一次出现时多大、出现在哪，按屏幕算，别拍脑袋写 `800×600` |
| [`game-menu-design/`](game-menu-design/) | GameMenuDesign | 游戏菜单是一块居中的内容流，没有卡片框；主题可换，结构不变 |

---

## design-golden-ui —— 窗口几何

```
width  = round_half_up(屏幕宽 × 0.82)
height = round_half_up((屏幕高 − 任务栏) × 0.87)
x / y  = 分别在整屏宽 / 可用高度内居中
```

固定宽高比的游戏再在这个"黄金框"里等比收缩（shrink，无黑边）或 letterbox/pillarbox。

- 适用于：桌面软件窗口、游戏窗口、`project.godot` 视口、`BrowserWindow`、`.xaml`、Figma Frame
- **不适用**：独占全屏（用显示器原生分辨率）、窗口内部的 HUD / 血条 / 响应式排版
- 附带 `scripts/golden_geometry.py`（Python）、`.mjs`（Node）、`.cjs`，
  以及 `test_golden_geometry.py` / `.mjs` 两套自测

```bash
py -3 design-golden-ui/scripts/golden_geometry.py --screen 1920x1080 --taskbar 40
py -3 design-golden-ui/scripts/test_golden_geometry.py
```

## game-menu-design —— 游戏菜单

一块居中的内容流，没有卡片框。第一行是 logo + 游戏名，下面是菜单项，返回也是一项，
背景是一层会动的主题画面。**换游戏只换配色 / logo / 背景三样东西。**

七条铁律里最容易违反的两条：

1. **不加卡片框** —— 框会把菜单从背景里"抠出来"，破坏沉浸
2. **居中要用实际最小尺寸** —— 用"期望宽度"算位置会整体偏右 48~141px

附带完整的设置页规范（语言 / 窗口模式 / 音量）与 9 类真实踩过的坑。

---

## 安装到 DSH

复制目录到用户技能目录即可，DSH 会自动发现：

```bash
cp -r design-golden-ui game-menu-design ~/.dsh/skills/
```

Windows 下路径是 `C:\Users\<你>\.dsh\skills\`。

DSH 支持三种放置位置（同名时项目级优先）：

| 位置 | 作用范围 |
|---|---|
| `<项目>/.dsh/skills/` | 只在该项目里可用 |
| `~/.dsh/skills/` | 当前用户全局可用 |
| `~/.agents/skills/` | 同上（跨工具通用约定） |

## 目录约定

```
<skill-name>/
├── SKILL.md          # 必需：YAML front matter + 正文
├── README.md         # 可选：给人读的概述
├── references/       # 可选：按需加载的长文档
└── scripts/          # 可选：可直接运行的实现 + 测试
```

`SKILL.md` 的 front matter：

```yaml
---
name: kebab-case-name      # 必须与目录名一致
description: 什么时候该加载它、什么时候不该（这段会被模型看到，决定触发时机）
whenToUse: 用户可能说出的原话触发词
---
```

`description` 里**写清"不用于什么"** 比写"用于什么"更值钱——它决定了技能不会被误触发。

## 一条共同的教训

两个技能的自检部分都强调同一件事：

> **用探针断言，不要靠眼睛看截图。**

菜单"偏右"那个 bug 前后改了四轮，每轮都是"看着偏了就去改代码"，
而控件坐标一直显示居中（偏差 0px）。直到写了像素扫描脚本，
量出"5 行文字统一偏 48.5px"，才定位到真正原因是**行内标签的右对齐**。

视觉判断不可靠，数字可靠。
