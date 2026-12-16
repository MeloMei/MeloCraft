---
name: melo-craft
description: Melo's high-bar aesthetic constitution, named theme tokens, motion & interaction-feel principles, and reusable UI primitives shared across Codex, Claude Code, Antigravity, and Pi. Load whenever designing, implementing, or aesthetically reviewing frontend UI, animations, themes, or interaction details.
---

# MeloCraft — 跨 Runtime 审美与交互资产库

本仓库是 Melo 的私有设计、审美、动效与交互资产单一真源，供 T3 Code 内所有 Agent Runtime（Claude Code、Codex、Antigravity、Pi）在前端/UI/动效/美学审阅任务中按需读取。

## 何时加载 & 按场景读哪一份（省上下文，不要全量读）

| 任务场景 | 必读文件 |
| :--- | :--- |
| 任何 UI 设计、前端实现、美学审阅 | [taste/manifesto.md](taste/manifesto.md)（先看总纲、光学排版底线与黑名单） |
| 涉及动画、弹窗、展开、手势、滑块、状态切换、加载体验 | [motion/principles.md](motion/principles.md)（5 条动效红线 + 体感词典 + 微观手势精度） |
| 交付设计稿、做美学审阅或动态验收 | [motion/delivery.md](motion/delivery.md)（L0/L1/L2 分级 + 审阅红线 + 动态验收） |
| 需要「黑曜信号」深色工业仪器/硬件/仪表盘/Widget 美学 | [taste/themes/obsidian-signal.md](taste/themes/obsidian-signal.md)（深炭灰 + 唯一朱红信号 + 点阵微图形） |
| 需要「纯白无框极简」消费级 iOS/轻盈 AI 对话浅色美学 | [taste/themes/pure-minimal.md](taste/themes/pure-minimal.md)（纯白画布 + 无框浅灰块 + 字号灰阶分层） |
| 需要轻量纯 CSS 玻璃/拉丝金属表面材质配方 | [taste/materials/glass-metal.md](taste/materials/glass-metal.md)（8 玻璃 + 2 金属精准 CSS Token） |
| 需要液态玻璃/折射控件（工具栏、滑块、开关、浮层） | [components/liquid-glass.md](components/liquid-glass.md)（开源原件复用原则 + 5 条防滥用红线） |
| 设计 AI Chat、多 Agent 编排、MCP/工具配置、Trace 或审批流 | [components/agent-ui-patterns.md](components/agent-ui-patterns.md)（8 条 AI Agent 核心交互模式） |
| 设计悬浮详情预览卡（Hover Card）或敏感账号点击揭露遮罩 | [components/hover-and-reveal.md](components/hover-and-reveal.md)（T3 模板：共享浮层/安全区 + 三态隐私脱敏） |
| 查阅某条灵感的原始出处与取舍理由 | `intake/` 目录下对应卡片 |

## 铁律速览（不读细则也绝不能破）

1. **宁缺毋滥**：只有真正惊艳、经 Melo 明确认可的审美与原语才能收录进正库；“做得还行”的日常产出不充数。
2. **绝不交付廉价 AI 模板味**：禁止纯黑 `#000000`、禁止蓝黑青红赛博渐变、禁止框套框套娃、禁止在界面里塞“演示/模拟/Mock/Demo”文案；**界面不言自明**：不写操作提示、字段解释和免责式说明（细则见 [taste/manifesto.md](taste/manifesto.md) 黑名单“防御性过度解释”）。
3. **静态稿不算完稿**：凡涉及状态切换、展开、弹窗、跳转，必须写清共享元素与进出逆路径。
4. **动效 5 红线**：防重影（旧前 30% 退、新过半再进）、防跳变（首尾帧零像素重合）、防掉帧（仅动 `transform`/`opacity`）、防锁死（随时可中途打断）、桌面克制（resize 无动画、不缩整窗、悬停不移布局）+ 支持 `Reduce Motion`。
5. **交互体感优先**：优先用 `Optimistic UI`（先亮后兜底）、`Coyote Time`（操作宽容窗）、`Hitstop`（关键达成瞬间的轻顿/震动）、`Progressive Disclosure`（首屏克制，复杂项按需露）和 `Information Scent`（用用户脑子里的词）。
6. **未点名风格先出小样对齐**：新建界面或大改版时，若 Melo 未指定具体主题，先从 `taste/themes/`（可配 1 个新方向）出 2–3 套极轻的同屏静态对比小样让他眼挑，拍板后再写完整代码与动效，严禁闷头盲写。
