# 灵感消化卡：7 个反 AI Slop Skill 甄别与精华吸收（@stopslopai）

- **来源**：[https://x.com/stopslopai/status/2129187893633597660](https://x.com/stopslopai/status/2129187893633597660)（配 29 秒 Widget/Specs/Motion 演示视频，已抽帧并逐一核查 7 个源仓库/站点）
- **核心吸收源**：
  - [emilkowalski/skills](https://github.com/emilkowalski/skills)（MIT，Sonner/Vaul 作者）
  - [jakubkrehel/make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better)（MIT）
- **发布日期**：2026-12-05 ｜ **收录日期**：2026-12-06

## 为什么不往本机叠装这 7 个外部 Skill
同时装载多套全量设计 Skill 会导致严重上下文膨胀、审美互相打架，破坏 `MeloCraft` 单一真源原则。逐一甄别后，只把其中含金量最高的两座 MIT 开源矿里**正库正缺的 8 条硬核像素/动效法则**吸收进正库：

## 7 个项目的甄别结论
- **吸收精华（2 个）**：
  1. `emilkowalski/skills`：补齐“按日频决定要不要动画（Raycast 原则）”与按压/弹窗缩放原点直觉；
  2. `jakubkrehel/make-interfaces-feel-better`：补齐同心圆角公式、图文按钮光学内边距、图标线宽匹配字重、防孤字换行。
- **刻意不收（5 个）**：
  - `pbakaus/impeccable`、`Leonxlnx/taste-skill`：与 `MeloCraft` 同生态位的大而全框架，叠装会冲淡自定义审美并撑爆上下文；
  - `vercel-labs/web-interface-guidelines`：偏基础 Web 可访问性/表单工程检查表；
  - `affectui.com`（Pro $249）、`uizze.com`（付费订阅）：商业产品引流，直接跳过。

## 已沉淀到正库
- **视觉与图标工艺（4 条）** → [taste/manifesto.md](../taste/manifesto.md)（同心圆角、图文按钮光学内边距、图标线宽与线性/面性切换、防孤字 `text-wrap`）
- **高频动效决策与触发克制（4 条）** → [motion/principles.md](../motion/principles.md)（高频/键盘动作零动画、禁 `scale(0)`、`:active` `scale(0.97)`、Popover 锚定触发点 `transform-origin`）
