# 灵感消化卡：AI 费用预估拦截与人话上下文仪表（@nazmijavierl）

- **来源**：[https://x.com/nazmijavierl/status/2129901884182069394](https://x.com/nazmijavierl/status/2129901884182069394)（`uistacks.dev` 续集 4 条视频已全部抽帧分析）
- **发布日期**：2026-12-07 ｜ **收录日期**：2026-12-08

## 为什么挑 2 条补强
4 条视频中前两条把 AI 成本透明与上下文可视化做到了极佳的 `Progressive Disclosure` 与 `Information Scent`：
1. **Cost estimate**：切模型实时联动刷新预估 Tokens、费用与耗时，并在余额不足时原位琥珀条拦截 + 给 `Top up`，避免跑一半中断。
2. **Context meter**：常态收成极小圆环百分比，展开才看 `System / Tools / Files / Chat` 分段占比，并把剩余 Token 翻译成人话（`about 5 more turns`）。

## 已沉淀到正库
- **扩充至 7 条 AI Agent 核心交互模式** → [components/agent-ui-patterns.md](../components/agent-ui-patterns.md)

## 刻意不照搬的部分
1. **淘汰 Slide 3（`Effort heat` 火焰特效）**：推杆标明 `~3s / 1x → ~45s / 8x` 很好，但推到 Max 档按钮冒火焰动画属于典型**玩具化炫技特效**，直接触发 [taste/manifesto.md](../taste/manifesto.md) 反模式黑名单。
2. **不单收 Slide 4（`Action items`）**：常规待办勾选与下拉指派，无高门槛突破。
