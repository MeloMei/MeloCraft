# 主题基因：Pure Minimal（纯白无框极简）

- **来源灵感**：[@rakshaa_t — Design DNA & North Star Screen](https://x.com/rakshaa_t/status/2130650764616114340)（2026-12-09，详见 [intake/2026-12-10-rakshaa-ai-ui-methods.md](../../intake/2026-12-10-rakshaa-ai-ui-methods.md)）
- **适用场景**：消费级 iOS / 移动端生活工具、日程与提醒、轻盈 AI 对话卡片、干净白底现代 Web 产品。
- **与 Obsidian Signal 的分工**：[Obsidian Signal](obsidian-signal.md) 负责深色工业仪器与高信号密度仪表；**Pure Minimal** 负责极清透浅色极简——纯白画布 + 无边框浅灰实体块 + 轻字重灰阶层级 + 极严谨对齐网格，绝不靠粗体、分割线和边框线撑层级。

---

## 1. 色彩 Token（CSS 变量基准）

```css
:root[data-theme="pure-minimal"] {
  color-scheme: light;
  --surface-canvas: #FFFFFF;       /* 纯净白画布（绝不用发黄/发脏的米白奶油底） */
  --surface-card: #F4F4F5;         /* 无边框柔和浅灰卡片与输入槽 */
  --surface-pill: #E5E7EB;         /* 次级操作胶囊与轻标签底 */
  --surface-icon: #F3F4F6;         /* 列表前置圆底图标槽 */
  --ink-primary: #111111;          /* 主文本：干净深炭黑 */
  --ink-secondary: #6B7280;        /* 副标题与解释行 */
  --ink-muted: #9CA3AF;            /* 日期后缀、弱时间、轻量提示 */
  --action-bg: #111111;            /* 主行动按钮：纯黑高对比胶囊 */
  --action-fg: #FFFFFF;
}
```

---

## 2. 五条核心视觉纪律

1. **零边框、零分割线（Borderless & Divider-Free）**：不画 `1px` 容器边框，也不在列表项之间堆横向分割线；层级完全靠**留白间距**与**无框浅灰底块（`#F4F4F5`）**自然区隔。
2. **字号与灰阶分层，克制用粗体（Size & Grey Over Bold）**：不靠满屏 `font-weight: 700` 抢眼，标题与正文保持克制轻字重（`400–500`），用清晰字号差和 `#111111` vs `#8E8E93 / #9CA3AF` 灰阶对比拉出主次（如 `Today` 深炭配 `Fri 12 Dec` 浅灰）。
3. **禁止全大写与无谓斜体（No All Caps / No Italics）**：全界面保持自然句首大写（Sentence case），语气像真人助理说话，而不是冷冰冰的表单标签。
4. **北极星对齐网格（North Star Alignment）**：同屏所有列表图标、正文起笔、卡片文字左边缘与右侧时间/按钮对齐在几条严格贯通的垂线上，用极高对齐精度替代装饰元素。
5. **胶囊主次清晰、文案零废话**：主操作用高对比实心黑胶囊（`#111111`），次操作用浅灰无框胶囊（`#E5E7EB`），删光屏幕上一切非必要字句与罐头标签。
