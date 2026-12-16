# 灵感消化卡：Kubai Icons 分层微动效与可调线宽图标体系（@Kubai087）

- **来源**：
  - [@Kubai087](https://x.com/Kubai087/status/2133034533486567518)（2026-12-16，Typora 2.0 beta 设置侧栏正式采用 `kubai-icons-react` 分层微动效版）
  - 官网与仓库：[https://icons.kubai.design](https://icons.kubai.design) ｜ [github.com/kubai087/kubai-icons](https://github.com/kubai087/kubai-icons)（5,300+ 图标，MIT 开源包涵盖 React / Vue / Svelte / Solid / Web Component / Static SVG / 原生 SwiftUI `KubaiIcons`）
- **收录日期**：2026-12-16（与 `SF Symbols`、`Keyline Icons` 实拍横向对比后，由 Melo 拍板收录并同步淘汰 `Keyline Icons` 与 `Kubai · Duotone`）

## 为什么值得收
1. **两套风格各司其职、手感极佳**：
   - **`Line`（24 网格圆角线性，1,450+ 图标）**：圆润干净、接近 `SF Symbols` 几何气质，且**线宽支持 `0.5–3` 连续匹配文字字重**，同份绘制自带线性与实心面性切换，彻底补齐非 Apple 平台的常规图标主力。
   - **`Layered`（前后分层微质感 + 拟真悬停动效，1,025+ 底图及角标变体）**：单主色自动推导描边与光影，悬停时呈现物体本身的物理动作（文件夹掀开、信封拆口、锁舌弹开、齿轮转动），在 Typora 2.0 设置侧栏这类低频分类导航位上辨识度极高。
2. **MIT 工程包极干净、按需零负担**：全部 5,300+ 图标与 7 个官方包（含 SwiftUI Swift Package）均为纯 MIT 许可、零依赖、单图标 Tree-shaking，支持 `trigger="parent"` / `"auto"` 与父按钮联动播放。
3. **支持按需同画风补画**：遇到通用图标库没有的专属业务概念时，可按需临时调用仓库自带的 Agent Skill（source-available，产出图标版权完全归用户）让 Opus 按同套几何规范补画并做小尺寸自检。

## 已沉淀到正库
- **图标选型新基准（`Kubai Icons` `Line` + `Layered` 与 Apple 原生 `SF Symbols`）** → [taste/manifesto.md](../taste/manifesto.md)（图标工艺条款，同时全线清退 `Keyline Icons`）

## 刻意不学 / 明确淘汰的部分
1. **明确淘汰 `Kubai · Duotone`（16px 实心双色）**：经 Melo 实拍对比后否决，不在项目中使用。
2. **高频工具栏关闭悬停动效**：密集工具条、列表行和快捷键动作一律只用静态形态，不让鼠标一扫满屏图标晃动；`Layered` 微动效仅留给设置侧栏分类、特性区或空状态等低频焦点位。
3. **Skill 不全局常驻安装**：其自带 `SKILL.md` 触发词宽泛且含多轮截图自检流程，日常直接从现成 5,300+ MIT 库取用；仅在确实需要为项目定制画专属缺口图标时按需调用，避免日常前端开发误触发。
