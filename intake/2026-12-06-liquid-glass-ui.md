# 灵感消化卡：Liquid Glass UI 液态玻璃组件库与克制纪律（@localhost_4173 / @bilalgursen）

- **来源**：[https://x.com/localhost_4173/status/2129391419328782603](https://x.com/localhost_4173/status/2129391419328782603)（19 秒实机录屏，已抽帧分析）
- **项目与源码**：[https://liquidglass.onemorethink.dev](https://liquidglass.onemorethink.dev) ｜ [github.com/bilalgursen/liquid-glass](https://github.com/bilalgursen/liquid-glass)（MIT，shadcn copy-paste registry）
- **发布日期**：2026-12-06 ｜ **收录日期**：2026-12-06

## 为什么值得收
市面上绝大多数 Web “毛玻璃”只是给块色板盖一层 `backdrop-filter: blur()`，既糊又呆板。这套实现真正高明的地方有三点：
1. **真物理折射 + 静止零开销**：用单个共享 WebGL2 上下文折射玻璃背后真实的 DOM（边缘弯曲 + 菲涅尔高光），而且**静止时渲染循环完全停转（Free at rest）**，只在弹簧运动时绘制；无 WebGL2 或开启 `prefers-reduced-motion` 自动无痛回退纯 CSS，绝不出现空白框。
2. **平时克制、交互瞬间才显“液态光学”**：Slider 拖柄静止时是小白药丸，拖动时才膨胀成拉长的透明折射透镜；Switch 划过途中膨胀成透明玻璃、落位回纯白；Select 下拉列表与按钮之间像液滴一样拉出颈部再断开，收回逆向播放；Action Button 的箭头是独立小水滴，按下后融进主按钮。
3. **极其严格的“防滥用”布局规矩（`layout.md`）**：明确要求“面板归普通元素，玻璃只给高频控件”、纯色底不硬套透明玻璃（改用 `tinted`）、独立玻璃按钮间距 `>= 8px` 防误融。

## 已沉淀到正库
- **组件原语参考与 5 条防滥用红线** → [components/liquid-glass.md](../components/liquid-glass.md)

## 刻意不照搬的部分
1. **不做全屏表演型翻页**：`sweepPage`（整页彩带波浪翻页）视觉表演性过强，不进日常工具与高频生产力产品。
2. **不在非 React 平台硬搬技术栈**：该库绑定 React 19 + Tailwind v4（且 Slider/Switch/Checkbox 依赖 `three` 与第二个 WebGL2 上下文）；原生 macOS/iOS 优先用系统原生材质与交互，只迁移“平时收敛、按住膨胀折射”的心智和“面板朴素、控件用玻璃”的纪律。
3. **禁止用玻璃包裹整块侧栏或正文区**：违背信息层级，也直接触发反模式黑名单。
