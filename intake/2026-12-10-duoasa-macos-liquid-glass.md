# 灵感消化卡：macOS 26+ 原生 Liquid Glass 工程避坑规范（@double_asa / Duoasa）

- **来源**：[https://x.com/double_asa/status/2130941879516852703](https://x.com/double_asa/status/2130941879516852703)（含引用原推 QuotaView 减法前后实机对比图）
- **源码仓库**：[github.com/Duoasa/Liquid-Glass-Design-Spec](https://github.com/Duoasa/Liquid-Glass-Design-Spec)（MIT 开源）
- **发布日期**：2026-12-10 ｜ **收录日期**：2026-12-10

## 为什么值得收
精准补齐了 [components/liquid-glass.md](../components/liquid-glass.md) 此前只有 Web（React + WebGL2）实操、缺少 macOS 原生 SwiftUI `.glassEffect` 工程细则的最大短板。规范来自真实产品 QuotaView 的减法重构，总结出 5 条极其硬核的原生避坑铁律：WindowServer 解析 SDF 限制（禁自定义 `Path`）、`GlassEffectContainer` 光学编组、macOS 27 深色染色分离合成、顶置黑边羽化梯度，以及完整的四态系统/无障碍降级矩阵。

## 已沉淀到正库
- **macOS 26+ 原生液态玻璃 5 条工程红线与四态降级** → [components/liquid-glass.md](../components/liquid-glass.md) 第 3 节

## 刻意不照搬的部分
1. **不叠装其外部 Skill**：继续保持 `MeloCraft` 为唯一跨 Runtime 设计真源。
2. **不抄 QuotaView 专属业务 Token**：如极光预设、邀请码/激活码弹窗和特定页面布局，只沉淀通用的 macOS 原生液态玻璃工程规则（需要完整数值参考时按链接直查原仓 `tokens.json`）。
