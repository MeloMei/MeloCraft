# 主题基因：Obsidian Signal（黑曜信号 / 工业仪器风）

- **来源灵感**：[@desdivj — Animated Micro Widgets](https://x.com/desdivj/status/2129192233660563638)（2026-12-05，详见 [intake/2026-12-08-desdivj-obsidian-signal.md](../../intake/2026-12-08-desdivj-obsidian-signal.md)）
- **适用场景**：硬件伴侣 App、专注计时器、桌面小组件、状态监控与遥控器、开发者精密仪表盘、高信号密度移动端卡片。
- **与 Paper & Ink 的分工**：[Paper & Ink](ink-paper.md) 主打温润印刷出版物与长阅读；**Obsidian Signal** 主打精密工业仪器感（类似 Teenage Engineering / Nothing 审美）——深炭灰底 + 极锐利纯白主读数 + **唯一高纯度信号朱红/橙（`#FF4D1C`）**点亮关键焦点 + 点阵/柱状微图形，彻底告别蓝紫赛博发光。

---

## 1. 色彩 Token（CSS 变量基准）

```css
:root[data-theme="obsidian-signal"] {
  color-scheme: dark;
  --surface-canvas: #121213;       /* 深炭基座：克制亚光炭黑，绝非纯黑 #000000 */
  --surface-card: #1C1C1E;         /* 仪器卡片主表面 */
  --surface-recessed: #161617;     /* 轨道槽 / 仪表盘内凹区 */
  --surface-elevated: #27272A;     /* 次级按钮 / 胶囊底 */
  --ink-primary: #F5F5F4;          /* 主读数与大标题：高反差暖白 */
  --ink-secondary: #A1A1AA;        /* 副标签与单位 */
  --ink-muted: #63636B;            /* 刻度底线、非激活点阵 */
  --rule-hairline: rgba(255, 255, 255, 0.08);
  --signal: #FF4D1C;               /* 唯一主信号色：高纯度工业朱红/橙 */
  --signal-soft: rgba(255, 77, 28, 0.16); /* 信号微光底（禁大面积外发光） */
  --signal-fg: #FFFFFF;
}
```

---

## 2. 四条核心视觉与结构纪律

1. **一卡一事，零多余装饰**：每张仪表卡片只回答用户当下最关心的一件事（如 `171 BPM`、`2,824 m`、`0:01`、`Fem is thirsty.`），把大号主数字或短句推到视觉中心，副信息退居浅灰小字。
2. **唯一信号色守恒**：整张界面 90% 以上保持无彩色（深炭灰 + 白/灰字），**`--signal`（`#FF4D1C`）只留给唯一当前焦点**（当前心率区间柱、激活态滑块、主行动按钮或预警状态点），严禁再混入紫、青、绿多巴胺霓虹色。
3. **精密微图形代替大段文字**：
   - 用**竖条进度刻度**（密集等距小竖条，激活段亮信号橙、未达段暗灰）替代默认粗进度条；
   - 用**点阵圆环 / 极简雷达点**表达语音聆听、距离方向、太阳落山或倒计时进度；
   - 数值一律开 `font-variant-numeric: tabular-nums`，大字号数值配单位（`BPM`、`m`、`days`）严格**基线对齐**。
4. **物理按钮与同心圆角**：卡片外圆角偏饱满（如 `22–26px`），内部按钮、药丸与槽位严格按 **`内圆角 = 外圆角 - padding`** 计算，保持精密注塑/CNC 般的一体感；主要操作用实心信号橙胶囊或高对比白胶囊，次操作用深灰实体胶囊（不加厚重阴影）。
