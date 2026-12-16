# 灵感消化卡：Keyline Icons 免费开源多形态图标系统（@zafarlab / @keylineicons）

- **来源**：[https://x.com/zafarlab/status/2129903189403340857](https://x.com/zafarlab/status/2129903189403340857)（6.5 秒实机演示视频已抽帧分析）
- **项目与源码**：[https://keylineicons.com](https://keylineicons.com) ｜ [github.com/keyline-icons/keyline-icons](https://github.com/keyline-icons/keyline-icons)（MIT 开源免费，2,429 图标 × 4 形态 × 2 拐角 = 19,432 SVG）
- **发布日期**：2026-12-07 ｜ **收录日期**：2026-12-08 ｜ **状态**：已于 2026-12-16 淘汰移除（Melo 横向实拍对比后直接淘汰，按 Rule #0 从正库全线清退，Web 图标改由 [Kubai Icons](2026-12-16-kubai-icons.md) 承接）

## 为什么值得收
100% MIT 免费、无付费墙，且直接补齐我们正库在 Web 端“默认高一致度图标库选型”的空白：
1. **统一 `24×24` 网格 + `2px` 基准线宽**：跨页面挑选的图标天然视觉重心一致；
2. **原生覆盖 `stroke / two-tone / duotone / fill` × `rounded / sharp`**：完美落地我们正库已有的「默认态线性（Outline）↔ 激活态面性（Fill）」铁律，且 `sharp` 锐角天然契合 `Paper & Ink` / `Obsidian Signal`，`rounded` 圆角配柔和界面，彻底摆脱千篇一律默认 Lucide 味；
3. **支持极轻按需拷贝**：`npx @keyline-icons/cli add <name>` 或 `@keyline-icons/react`，兼容 shadcn/ui。

## 处置记录
- 已于 2026-12-16 从 [taste/manifesto.md](../taste/manifesto.md) 彻底移除，仅保留本卡片记录淘汰原因，避免日后重复收录。

## 刻意不照搬的部分
1. **不照搬官网视频里的宣传特效**：点亮图标时的全屏彩色点阵扩散与弹跳水滴仅适合推广视频；真实导航栏保持克制清晰的 `stroke ↔ fill` 切换即可。
2. **原生 Apple 平台不强行替换**：macOS / iOS 仍优先使用系统原生 `SF Symbols`，与系统字重和动态字体天然匹配。
