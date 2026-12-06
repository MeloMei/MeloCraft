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

---

## 3. 非 React / 原生平台（macOS / iOS）心智迁移

原生平台不强搬 WebGL2 实现，而是遵循平台原生材质（SwiftUI `.glassEffect` / `.ultraThinMaterial`）并迁移上述两条核心交互法则：
- **动静分离**：静止态保持高可读性与干净边界，只在按压、拖拽或选中态移动过程中短暂触发放大、透镜提亮或形态融合；
- **边界诚实**：玻璃只留在浮起的操作层，内容底板始终稳重清晰。
