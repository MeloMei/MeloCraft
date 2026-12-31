# 组件原语与交互范式：AI Agent 界面（9 条核心模式）

- **来源提炼**：从 `uistacks.dev`（`nazmijavier/uistacks`）两组 Agent 交互录屏 + MIT 免费组件 `approval-request` 抽离交互结构（只吸收交互范式，不照搬其暗色灰卡片皮肤，详见 [intake/2026-12-08-uistacks-agent-ui.md](../intake/2026-12-08-uistacks-agent-ui.md) 与 [intake/2026-12-08-uistacks-cost-context.md](../intake/2026-12-08-uistacks-cost-context.md)），叠加 `@Kubai087` 流式文字入场节律（[intake/2026-12-14-kubai-streaming-text.md](../intake/2026-12-14-kubai-streaming-text.md)）与 `@MiaoMint_` 语义加载环（[intake/2026-12-31-miaomint-semantic-loading-ring.md](../intake/2026-12-31-miaomint-semantic-loading-ring.md)），同时落地 **Trust Calibration（信任校准）**、**Adjustable Autonomy（可调节自主性）** 与 **Mixed-Initiative（混合主动性）**。
- **适用场景**：AI Chat、多 Agent 编排面板、MCP/工具配置页、任务执行进度与审批流、运行链路 Trace 面板。

---

## 九条核心交互模式（设计 AI 界面必对照）

| 模式 | 核心痛点 | 正确交互结构 |
| :--- | :--- | :--- |
| **1. 执行前亮账单（Plan-Before-Run）** | Agent 一上来就盲跑黑盒，用户不知道要干多久、花多少、改不了计划 | 先流式列出编号步骤 + 来源数 + 底部预估耗时/消耗（如 `~10 min · 30 credits`）+ `Edit plan`；启动后主按钮**原位切换为 `Stop`**，运行中高亮当前步、已完成步收成绿勾 |
| **2. 拓扑按需点亮（Focus-Path Topology）** | 多 Agent + 多工具连线一多直接变成意大利面，看不清谁卡住了 | 全图默认低噪中性灰；点中任一 Agent **只点亮其上下游调用路径**，底部抽屉原位切出该 Agent 的状态、实时频率与卡点（如琥珀灯 `Needs you` + 就地处理按钮） |
| **3. 共享时间轴瀑布（Live Trace Waterfall）** | 文本日志看不出并发关系，也不知道慢在哪一步、钱烧在哪 | 顶部 `Duration / Cost / Tokens / Tool calls` 用 `tabular-nums` 实时跳动；下方用**同一时间轴 + 推进竖线**实时拉长各 Agent 与子工具耗时条 |
| **4. 诚实连接态控件（Honest Action-State）** | 工具/MCP 没登录或报错时仍显示假开关或死转圈 | **状态直接决定控件形态**：已连给开关；未登录把开关位换成 `Sign in`；超时明确写原因（如 `Timed out after 10 s`）并换成 `Retry`；展开后按单工具粒度标 `Read only` 与写权限分开勾选 |
| **5. 高危动作原位审批（In-Place Approval）** | 全屏大弹窗打断心流，且只写“确定吗”不交代风险后果 | 卡片内写清风险等级、不可逆红字警告与过期倒计时，给 `Allow once / Deny`；决策后**原位平滑收敛成结果态**，留在时间线里可回溯 |
| **6. 切模型实时算账与超额拦截（Cost Guard）** | 跑一半余额不足才报错，或用户根本不知道换个强模型要贵几倍 | 切换模型分段（如轻模型 vs 旗舰模型）时，Tokens、预估费用与耗时联动刷新，按钮直接报出预估价（`Run for ~$0.42`）；**超出余额时进度条切琥珀告警、原位给 `Top up` 并拦截启动** |
| **7. 折叠上下文仪表与人话翻译（Context Meter）** | 永远摊开大块 Token 统计占地方，或只给 `183k/200k` 让人算不清还能聊几轮 | 平时收成极简小圆环（如 `42%`），点击才展开 `System / Tools / Files / Chat` 四段构成条，并将剩余额度**直接翻译成剩余对话轮次（如 `17k left, about 5 more turns`）**，高水位切琥珀提示 |
| **8. 流式文字入场节律（Streaming Cadence）** | 模型硬蹦字刺眼、慢吐字卡顿，或总结吐到一半造成断章误解 | **按场景与吐字速度选粒度**：日常对话用**逐词**（边出边读最高效），长文/总结/正式短回复用**逐句**（一句到齐再现），吐字快放大粒度、慢切**逐字**补流畅；默认视觉用安静的 `Blur in`（原地 `~1.5px` 轻对焦 `400ms`）、`Soft edge`（前沿柔光渐隐）或短回复 `Rise`（`2px` 轻上浮 `500ms`），正文不用花哨的乱码解码或像素碎粒 |
| **9. 语义加载环（Semantic Activity Ring）** | 后台多 Agent/多线程列表里只放通用转圈看不出在干嘛，多塞一行灰色状态字又把侧栏撑吵 | **零额外占位，把加载环圆心变成实时工具图标窗**：纯思考留细旋空环；调工具时外环保持连续旋转，圆心原位切出当前粗粒度工具/语言的**真实图标**（如终端 `>_`、Python/构建/浏览/外部 MCP 真 Logo，外径 `18–22px`、外环 `1–1.5px`、内芯占 `55%–60%` 留呼吸缝）；切换用极轻 `opacity + scale` 或微模糊过渡，并设 **`600–800ms` 最小驻留防抖**避免高频连调工具时频闪 |

---

## 免费开源参考原件（可选复用）

- 若 React 19 + Tailwind v4 项目需要即用型原位审批卡，可直接引入 MIT 免费单件（**切勿安装商业库的全量推销 Skill / MCP**）：
  ```bash
  npx shadcn add https://uistacks.dev/r/approval-request
  ```
- 非 React 或其他自定义主题直接按上表 9 条结构自绘，不受暗色皮肤束缚。
