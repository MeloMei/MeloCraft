# 灵感消化卡：定稿 Dinggao 动效规范甄别（@VaneAILab）

- **来源**：[https://x.com/VaneAILab/status/2129450720747466978](https://x.com/VaneAILab/status/2129450720747466978)（长文《怎么让 Gemini 4 Neon 做出设计师级别的 UI 动效》+ 配图实测，关联商业站点 `dinggao.design`）
- **发布日期**：2026-12-06 ｜ **收录日期**：2026-12-06

## 为什么只挑 2 条收，不整篇照搬
原文主站是付费买断的 126 件单文件动效组件库（免费看 10 件），其中约 80% 的约束（禁紫蓝渐变/霓虹光、真折射替代假 `backdrop-filter`、等宽数字不跳、阻尼跟随）已与本库 [taste/manifesto.md](../taste/manifesto.md) 及 [components/liquid-glass.md](../components/liquid-glass.md) 重合。只提取两条正库目前空白的视觉工艺法则：

## 已沉淀到正库
- **节奏分层（Rhythmic Hierarchy）与动态背景文字兜底（Scrim / Halo Floor）** → [taste/manifesto.md](../taste/manifesto.md)

## 刻意不照搬的部分
1. **“无人操作时 5 秒无缝循环”**：仅适合展示站录屏吸睛；真实产品界面里控件没人碰却自己循环晃动会严重分散注意力并消耗电量。
2. **“纯黑/近死黑 `#050608` + 单一冰蓝强调色”**：属于特定展示主题风格，而非通用铁律；深色底仍坚持有底韵的非死黑色阶。
