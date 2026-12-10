# 组件原语参考：Liquid Glass（液态折射玻璃控件）

- **参考开源实现**：[bilalgursen/liquid-glass](https://github.com/bilalgursen/liquid-glass)（MIT，文档：[liquidglass.onemorethink.dev](https://liquidglass.onemorethink.dev)）
- **适用场景**：Web 端高质感轻量工具栏、播放器/编辑器的浮动控制条、开关/滑块/分段切换等**高频交互控件**（不用于长阅读正文与重信息大屏）。
- **核心交互心智**：**静止收敛，交互瞬间才亮出液态光学质感**——平时像干净克制的普通控件，按下、拖拽、切换的瞬间才膨胀折射、拉出液态连接并迅速回稳。

---

## 1. Web（React 19 + Tailwind v4）直接复用原则

**绝不让 AI 手写山寨版简化 shader。** 液态玻璃的观感高度依赖精确的折射常量、边缘曲线与弹簧参数；React 19 + Tailwind v4 项目需要时，直接通过 shadcn registry 引入原件，只通过 Props / `className` / `--glass-tint` 定制：

```bash
npx shadcn@latest add https://liquidglass.onemorethink.dev/r/liquid-glass.json
```

### 常用控件按动词选型（避免重叠混用）

| 交互意图 | 对应组件 | 标志性手感 |
| :--- | :--- | :--- |
| 点按主操作 | `GlassButton` | 指针悬停微胀，按下折射背后内容 |
| 异步执行并收敛状态 | `GlassActionButton` | 箭头为独立水滴，按下后融进主按钮不再分离 |
| 分段切换 | `GlassTabs` | 选中项化作折射透镜滑过并微放大途经文字 |
| 谨慎确认（防误触） | `GlassSlideToConfirm` | 拖玻璃滑块到底确认，中途松手弹簧回位 |
| 数值调节 / 开关 | `RangeSlider` / `Switch` | 静止纯白收敛，拖动/切换途中膨胀成透明透镜 |
| 关联动作组 | `GlassButtonGroup` | 多个图标按钮共享一整块玻璃体 |
| 浮层展开 | `GlassSelect` / `GlassDropdownMenu` / `GlassPopover` | 菜单从触发控件本体液态拉出，关闭原路收回 |

> 依赖提示：`RangeSlider`、`Switch`、`Checkbox`（位于 `controls/`）额外依赖 `three` 与第二个 WebGL2 上下文；若页面只需基础按钮/Tab/浮层，无需引入 `three`。

---

## 2. 五条防滥用红线（美学审阅必卡）

1. **面板归普通元素，玻璃只给控件**：侧边栏、检视器、整页容器一律用干净的普通面板（如 1px 细线 + 实体底），严禁到处套 `GlassCard` 糊成一片。
2. **纯色底不硬套透明玻璃**：单一纯色背景上放透明玻璃看不出折射且显得脏灰，必须改用 `material="tinted"` 配明确底色，或确保玻璃下方有真实网格/内容可折射。
3. **独立玻璃按钮间距 `>= 8px`**：两个玻璃按钮小于 `6px` 会在视觉/融合计算上粘成一团；相关联的操作应合并进同一个 `GlassButtonGroup`，而非贴身并排。
4. **单行统一高度 + 工具操作用图标**：同一工具栏内的所有玻璃控件锁死同一高度阶梯（如统一 `40px` 或 `48px`），传输/编辑动作（播放、撤销、分割）优先用带 `aria-label` 的图标，不在玻璃条里堆长文字或把整句话塞进 `GlassBadge`（`GlassBadge` 仅限一个短词，如 `New`/`Beta`）。
5. **静止必须停帧 + 必须有纯 CSS 降级**：共享单一渲染上下文，无动画时渲染循环彻底停止（零空闲 GPU 占用）；无 WebGL2 或开启 `prefers-reduced-motion` 时直接回退干净的纯 CSS 样式，绝不白框或掉帧。

> **液态晃动手感技巧（仅限液态/趣味物理控件，高频工具仍守零超调）**：悬停或轻触时故意让 X / Y 轴弹簧频率错拍（如 X 轴 `ω=17, ζ=0.42`、Y 轴 `ω=12, ζ=0.34`），横纵不同步回弹才像液体在晃，而非整块僵硬橡皮弹跳。

---

## 3. macOS 26+ 原生 SwiftUI 液态玻璃工程红线（非 Web 路径）

- **参考开源规范**：[Duoasa/Liquid-Glass-Design-Spec](https://github.com/Duoasa/Liquid-Glass-Design-Spec)（MIT，从 QuotaView 实战抽离，详见 [intake/2026-12-10-duoasa-macos-liquid-glass.md](../intake/2026-12-10-duoasa-macos-liquid-glass.md)）
- **核心架构**：遵循原生 SwiftUI `.glassEffect` + AppKit 透明窗路径，绝不搬 WebGL2 进原生 App；严格分清**前景交互玻璃层**与**背景承托层**（`Layer 4 交互玻璃控件` → `Layer 3 哑光暗色内嵌阅读卡 + 0.5pt 发丝线` → `Layer 2 折射底源` → `Layer 1 窗体磨砂底座`）。

### 五条原生避坑铁律
1. **WindowServer 解析 SDF 规则（杜绝底角过曝亮点与锯齿毛边）**：传入 `.glassEffect(_, in: shape)` 的 `shape` **必须是 SwiftUI 原生解析形状**（`RoundedRectangle(cornerRadius: r, style: .continuous)` / `Capsule(style: .continuous)` / `Circle()`），**绝不传自定义 `Path`**；带刘海/耳廓的异形壳体必须拆分为“原生连续圆角玻璃主体 + 独立纯黑矢量耳廓”。
2. **禁止玻璃叠玻璃（No Glass-on-Glass）**：长文本与阅读内容容器必须用单层哑光暗色内嵌卡 + `0.5pt` 发丝线，绝不在玻璃里再套一层玻璃或亮灰边框；并排 2 个及以上玻璃按钮必包 `GlassEffectContainer(spacing: 8–10)`。
3. **macOS 27 深色染色防发浑（分离合成）**：极暗色卡片先 `.background { outline.fill(tint) }` 铺纯底色，再在外层叠 `.glassEffect(.clear, in: outline)`，避免直接 `.regular.tint(nearBlack)` 发灰发浑。
4. **顶置面板黑边羽化梯度**：紧贴屏幕顶边或刘海的 `.clear` 清透玻璃面板，上方叠自上而下的平滑深色羽化渐变（起始黑度、锚定长度、过渡曲线可调，底部留 `~0.18` 轻底染保亮壁纸文字可读），消除顶部硬折线。
5. **四态降级必须齐全（严禁只写 macOS 26 分支）**：
   - `macOS 26+` 正常态：原生 `.glassEffect(.clear / .regular)`（高对比模式下补 `0.5pt` 描边）；
   - `macOS 14–15` 回退：清透面用 `.ultraThinMaterial`，常规面用 `.regularMaterial` + `0.5pt` 轻描边；
   - `reduceTransparency` / 关闭玻璃：实心底填充 + `0.5pt` 描边；
   - `reduceMotion`：材质不变，hover/press 缩放锁死 `1.0`、过渡传 `nil`。

> 独立 `NSWindow` / `NSHostingController` 根视图需显式传递 `colorScheme` 与玻璃激活环境键，防止非激活窗口玻璃熄灭；直接漂浮在清透玻璃上的文字/图标叠极轻阴影（暗底 `black 0.32, radius 2, y 0.5`）保可读。
