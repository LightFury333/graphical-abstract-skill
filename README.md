# Graphical Abstract Skill（科研图形摘要技能）

**Graphical Abstract v0.2** · 科研论文图形摘要（Graphical Abstract）生成技能。输入研究论文、数据表格或图稿，生成可编辑 **SVG**、可编辑 **PowerPoint（.pptx）** 与高清 **PNG**，内置 11 套编号配色图册，默认交付 **可编辑 SVG + 1 号 EHJ 配色**。

> **本技能完全由 AI 打造（100% AI-built）。** AI 根据用户确定的学术制图需求与反馈，制作了技能流程、11 套配色图册、可编辑 PPTX 导出与 SVG 换色工具，并完成示例验收。项目采用 [MIT 许可证](LICENSE)开源。

---

## 效果预览：11 套配色图册

每套配色使用同一张三栏底稿，标题渐变、面板浅底和底部色带可以直接对照，编号与名称位于色板外：

[![11 套配色示例总览，按 1–11 排列](graphical-abstract-v0-2/examples/transformer-dapt/palette-atlas/surfaces-overview.png)](graphical-abstract-v0-2/examples/transformer-dapt/palette-atlas/surfaces-overview.png)

[查看原尺寸总览](graphical-abstract-v0-2/examples/transformer-dapt/palette-atlas/surfaces-overview.png) · [大数字配色卡总览](graphical-abstract-v0-2/examples/transformer-dapt/palette-atlas/cards-overview.png) · [极简示意图总览](graphical-abstract-v0-2/examples/transformer-dapt/palette-atlas/schematics-overview.png) · [单张 PNG / SVG 与编号索引](graphical-abstract-v0-2/references/palette-guide.md)

下载仓库后，可用浏览器直接打开[离线图册](graphical-abstract-v0-2/examples/transformer-dapt/palette-atlas/index.html)，默认显示“配色示例”，也可切换至数字色卡或极简示意图。

---

## 从一篇论文到一张图（完整示例）

示例选用 Abdelhameed 等发表在 *npj Digital Medicine* 的 Transformer-DAPT 研究：作者基于 PCI 前的电子病历，预测术后接受双联抗血小板治疗患者的缺血与出血事件，本示例将两种结局在外部测试集六个预测时点的区分度呈现在同一张图中（[论文全文与表 3](https://pmc.ncbi.nlm.nih.gov/articles/PMC13653921/#Tab3)）。

![Transformer-DAPT 示例：研究队列与六个预测时点的外部区分度](graphical-abstract-v0-2/examples/transformer-dapt/figure.png)

| 从哪里开始 | 可以看到什么 |
| :--- | :--- |
| [制图任务单](graphical-abstract-v0-2/examples/transformer-dapt/brief.md) | 原文链接、读者、主问题与成图要求，可直接复用该提问方式 |
| [示例讲解](graphical-abstract-v0-2/examples/transformer-dapt/README.md) | 哪些结果入图、哪些留在原文，以及如何核对单个数据点 |
| [证据记录](graphical-abstract-v0-2/examples/transformer-dapt/evidence.json) | 队列、结局、预测时点、点估计、置信区间与对应原文位置 |
| [可编辑 PowerPoint](graphical-abstract-v0-2/examples/transformer-dapt/figure.pptx) · [可编辑 SVG](graphical-abstract-v0-2/examples/transformer-dapt/figure.svg) · [高清 PNG](graphical-abstract-v0-2/examples/transformer-dapt/figure.png) | 同一张 EHJ 示例的三种交付文件；PowerPoint 可直接编辑文字、点估计与置信区间，PNG 为 3600 × 2200 像素 |

---

## 核心特性与版本对比

每次制图前先确认**输出格式**与**配色方案**：回复“默认”即生成 **可编辑 SVG + 1 号 EHJ**；回复“PPTX 和 PNG，用 6 号”则输出墨蓝—珊瑚配色的 PowerPoint 与高清 PNG。支持用编号、中文名称或英文配色 ID 选色（详见[全部编号与配色指南](graphical-abstract-v0-2/references/palette-guide.md)）。

### v0.2 相比 v0.1 的更新

| 项目 | v0.1 | v0.2（当前） |
| :--- | :--- | :--- |
| 启动方式 | 按默认设置生成 PNG 预览，可指定其他格式和配色 | 每次先询问目标格式与配色，一次可选多种格式 |
| 默认交付 | PNG，EHJ 配色 | **可编辑 SVG，EHJ 配色** |
| 文件导出 | 附 SVG 换色与 PNG 渲染工具，PPTX 按需制作 | 新增可编辑 PowerPoint（`.pptx`）导出，同底稿一键交付 SVG / PPTX / PNG |
| 配色体系 | 四套渐变色板 | 11 套配色统一编号为 1–11（均含三栏示例、数字色卡与三步示意图，1–4 号沿用 v0.1） |
| 完整示例 | 无研究内容的色板与制作说明 | 完整 Transformer-DAPT 任务单、逐项证据、三格式成图与本地离线图册 |

---

## 版本与目录

| 版本 | 技能目录 | 调用名称 | 默认交付 |
| :--- | :--- | :--- | :--- |
| **v0.2（当前）** | [graphical-abstract-v0-2](graphical-abstract-v0-2/)（[Tags / Releases](https://github.com/LightFury333/graphical-abstract-skill/releases/tag/v0.2)） | `$graphical-abstract-v0-2` | 可编辑 SVG，1 号 EHJ 配色 |
| **v0.1** | [graphical-abstract-v0-1](graphical-abstract-v0-1/)（[v0.1 原版说明](README.v0.1.md)） | `$graphical-abstract-v0-1` | 高清 PNG，EHJ 配色 |

两个版本支持并排安装，互不冲突。

---

## 安装与调用

### 安装方式

下载 [v0.2 Release](https://github.com/LightFury333/graphical-abstract-skill/releases/tag/v0.2) 中的 `graphical-abstract-v0.2.zip`（或直接 `git clone` 本仓库），将 `graphical-abstract-v0-2` 文件夹放入你所用 AI 助手的技能目录，确保 `graphical-abstract-v0-2/SKILL.md` 位于其根目录：

| 客户端 | 推荐技能目录 |
| :--- | :--- |
| **Antigravity** | `~/.gemini/config/skills/graphical-abstract-v0-2/` |
| **Codex** | `~/.codex/skills/graphical-abstract-v0-2/`（Windows：`%USERPROFILE%\.codex\skills\graphical-abstract-v0-2\`；若设置了 `CODEX_HOME`，放入其下 `skills/`） |
| **Claude Code** | `~/.claude/skills/graphical-abstract-v0-2/` |

### 调用示例

```text
使用 $graphical-abstract-v0-2，按我提供的原稿和表 2 制作一张英文 graphical abstract。
读者是心血管研究者，重点呈现外部验证结果，请使用 6 号（墨蓝—珊瑚）配色，同时输出可编辑 SVG 和 PPTX。
```

所需运行环境、PPTX 导出与 SVG 换色命令见[工具与导出说明](graphical-abstract-v0-2/references/tools-and-output.md)，证据提取与制图规范见[制作指南](graphical-abstract-v0-2/SKILL.md)。

---

## 来源与许可

项目代码与工作流说明采用 [MIT 许可证](LICENSE)。示例图根据公开论文报告的汇总数值独立绘制，引用位置保存在证据记录中；原论文及原文图表适用作者标注的 [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)，本仓库仅包含原创布局、文字与数据标记。
