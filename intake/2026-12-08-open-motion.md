# 灵感消化卡：OpenMotion 开源微交互标本库与 3 条动效工程技巧（@itshanrww / yogupro）

- **来源**：[https://x.com/itshanrww/status/2129845366719922655](https://x.com/itshanrww/status/2129845366719922655)
- **源码仓库**：[github.com/yogupro/open-motion](https://github.com/yogupro/open-motion)（MIT 开源，零依赖单文件 HTML + 中文微交互原理速查手册，已含 13+ 案例）
- **发布日期**：2026-12-07 ｜ **收录日期**：2026-12-08

## 为什么值得收
不是商业付费预览站，而是真正 MIT 开源、把高难微交互的图形学与合成器细节写透的中文工程标本库（覆盖液化边缘吸附、Before/After 物理回弹/磁吸、暂停折痕进度线、上滑收据、实体触感按钮、WebGL 语音光粒等）。拆解其核心原理手册后，有 3 条极具通用价值的动效工程手法正好补齐正库：
1. **`clip-path` 拉窗帘式零重排裁剪**（替代动态改 `width`）；
2. **WebGL `mix-blend-mode: luminosity` 明度层与 CSS 品牌色解耦 + 高频胶片噪点消色带**；
3. **无限循环流光用负 `animation-delay` 做到首帧满轨零冷启动**。

## 已沉淀到正库
- **3 条高阶动效工程手法 + MIT 标本库参考索引** → [motion/principles.md](../motion/principles.md)

## 刻意不照搬的部分
1. **不把 13 个 demo 源码搬进 MeloCraft**：保持资产库轻量，遇到具体复杂微交互（如磁吸分割对比、折痕进度线）时按需去 `yogupro/open-motion` 查原件即可。
2. **不滥用炫技特效**：彩虹像素声波与 3D 棱镜翻页偏消费级展示，高频生产力工具不照搬。
