# 灵感消化卡：参数化双栏 Rail 侧栏对齐公式（@Nil_phy_dreamer）

- **来源**：[https://x.com/Nil_phy_dreamer/status/2129907571251139012](https://x.com/Nil_phy_dreamer/status/2129907571251139012)（23 秒几何推演视频已抽帧分析，关联付费站点 `craftui.space`）
- **发布日期**：2026-12-07 ｜ **收录日期**：2026-12-08

## 为什么值得收（只收数学公式，不买组件）
和“同心圆角公式（`内圆角 = 外圆角 - padding`）”一样，直接给出了双栏/Rail 侧栏永远不歪的硬几何解法：
1. **三处顶栏共中线**：左侧 Rail Logo、中间 Panel 标题、右侧主区 Top bar 必须锁定在同一条水平中心线（绝不允许出现 `28px / 26px / 24px` 肉眼微歪）。
2. **轨道宽度由 `h` 和 `P` 推导，绝不拍脑袋硬写**：设定行高 `h` 与内边距 `P`，则 `W_rail = h + 2P`、轨内按钮中线 `W_rail / 2`、面板图标齐线 `W_rail + x_icon`、面板文字齐线 `W_rail + x_text`；改一个 `P`，整条侧栏与顶栏比例自动严丝合缝。

## 已沉淀到正库
- **参数化侧栏对齐底线** → [taste/manifesto.md](../taste/manifesto.md)

## 刻意不照搬的部分
- 不购买也不安装 `craftui.space` 付费代码与推销 Skill；该公式与具体前端框架无关，CSS 变量、SwiftUI 与 Jetpack Compose 均可直接套用。
