# 灵感消化卡：UI/UX 专业词汇表筛选与补缺（@JaceSpidoodle）

- **来源**：[https://x.com/JaceSpidoodle/status/2129396769113112592](https://x.com/JaceSpidoodle/status/2129396769113112592)（受 `@poteto` 12 词启发扩展的 72 词清单）
- **发布日期**：2026-12-06 ｜ **收录日期**：2026-12-06

## 为什么只“挑精补缺”，不整表照收
按 MeloCraft **Rule #0 宁缺毋滥**：一份好资产库靠精准约束改代码，不靠背词典撑厚度。原文 72 个词里约 80% 刻意不进正库，原因有三类：
1. **与正库已有条款重复**：感知延迟、可中断动画、空间连续性、乐观更新、优雅降级、信息气味、渐进式披露等已在 [motion/principles.md](../motion/principles.md) 写透；
2. **偏学术黑话、缺乏直接像素/代码抓手**：如执行鸿沟、评估鸿沟、信息觅食、认知黏滞性、过早承诺、情境性能力受限，丢进 Prompt 容易膨胀上下文却落不到具体实现；
3. **属于通用后端/工程基础**：幂等性、竞态条件、最终一致性、有限状态机，不混入设计资产库冲淡浓度。

## 已精选沉淀到正库（11 个高杀伤力实操词）
1. **光学与排版工艺底线（4 词）** → [taste/manifesto.md](../taste/manifesto.md)
   - `Optical Alignment`（光学居中/对齐）
   - `Tabular Numerals`（`tabular-nums` 等宽数字）
   - `Baseline Alignment`（基线对齐）
   - `Perceptual Uniformity`（OKLCH 感知均匀色彩）
2. **手势与控件微观手感（7 词）** → [motion/principles.md](../motion/principles.md)
   - `Touch Slop`（触摸容差）
   - `Hysteresis`（滞回缓冲）
   - `Gesture Disambiguation`（手势消歧）
   - `Pointer Capture`（指针捕获）
   - `Hover Intent`（悬停意图 / 安全三角）
   - `Velocity Continuity`（速度连续性）
   - `Scroll Anchoring`（滚动锚定）

## 留档观察（暂不塞进通用前端规范）
文末 3 个 AI 交互设计词——`Mixed-Initiative Interaction`（混合主动性交互）、`Adjustable Autonomy`（可调节自主性）、`Trust Calibration`（信任校准）——概念准确，但偏产品策略层，先留在消化卡备查，后续若专门沉淀 Agent/AI 界面范式时再正式提炼。
