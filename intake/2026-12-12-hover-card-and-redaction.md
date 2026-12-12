# 灵感消化卡：Hover Card 与隐私点击揭露原语（以 T3 Code 桌面端为模板）

- **需求来源**：Melo 2026-12-12 明确提出希望沉淀两类高频高质感交互，并指定以 T3 Code 桌面端实现为模板
- **源码实测参考**：
  - [pingdotgg/t3code](https://github.com/pingdotgg/t3code)（`apps/web/src/components/ui/preview-card.tsx`、`shared-tooltip.tsx`、`closing-positioner.tsx`、`ThreadHoverCard.tsx`、`settings/RedactedSensitiveText.tsx`）
  - 行业开源参考：`@base-ui/react/preview-card`、`@radix-ui/react-hover-card`、`@floating-ui/react`（`safePolygon`）、[`molefrog/spoiled`](https://github.com/molefrog/spoiled)、[`shajidhasan/spoilerjs`](https://github.com/shajidhasan/spoilerjs)
- **收录日期**：2026-12-12

## 为什么值得收
实读 T3 Code 源码后发现，它把这两项交互做到“精致跟手”的关键全藏在普通 AI 不会主动写的工程细节里：
1. **Hover Card**：区分独立 `PreviewCard` 与长列表**单例共享浮层**（零 DOM 膨胀），配三段延迟（600ms 开 / 400ms 续开 / 100ms + Safe Polygon）、同类滑行/异类瞬切、`scale(0.98) ↔ 1` 微缩放、以及退场坐标冻结防卸载飞跳；
2. **隐私点击揭露（`RedactedSensitiveText`）**：未揭露时真值不落 DOM，用确定性哈希生成**保留 `@`/`-`/`.` 的等长伪串**叠轻模糊锁死宽度；再点隐藏时走 `hidden / hiding / revealed` 三态，等模糊过渡播完再切回伪串，彻底杜绝闪乱码。

## 已沉淀到正库
- **完整组件原语与参数基线** → [components/hover-and-reveal.md](../components/hover-and-reveal.md)
- **按需索引** → [SKILL.md](../SKILL.md)

## 适用边界（刻意不滥用）
- Hover Card 严禁承载唯一必点操作（移动端无悬停态）；
- 隐私遮罩不用于大段长文，仅用于账号、邮箱、密钥、金额等高敏感短字段。
