# 主题基因：Paper & Ink（纸与墨）

- **来源灵感**：[@SANROKstudio — dark and light mode alternative → ink and paper](https://x.com/SANROKstudio/status/2129238868545146917)（2026-12-05，详见 [intake/2026-12-06-sanrok-ink-paper.md](../../intake/2026-12-06-sanrok-ink-paper.md)）
- **适用场景**：阅读器、文档站、个人工作台、桌面轻量工具、Changelog / 作品集、内容优先型 Web 与 macOS 应用。
- **核心理念**：抛弃非黑即白的“刺眼亮白 / 冰冷暗黑”，改用印刷品的 **「宣纸（Paper）」与「松烟墨（Ink）」** 隐喻——靠 1px 铅笔细线与出版物网格建立秩序，几乎不依赖厚重圆角阴影卡片。

---

## 1. 色彩 Token（CSS 变量基准）

```css
:root,
:root[data-theme="paper"] {
  color-scheme: light;
  --surface-canvas: #ECEAE4;       /* 宣纸主底色：低饱和温润纸白 */
  --surface-subtle: #E4E1D9;       /* 侧栏选中态 / 轻凹槽 */
  --surface-elevated: #F3F1EC;     /* 浮层 / 输入框微提亮 */
  --ink-primary: #1E2726;          /* 主文字：带极微松烟韵的深墨 */
  --ink-secondary: #5E6663;        /* 次级正文与说明 */
  --ink-muted: #8E948F;            /* 元数据、时间戳、占位 */
  --rule-hairline: rgba(30, 39, 38, 0.11); /* 1px 铅笔分割线 */
  --rule-strong: rgba(30, 39, 38, 0.22);
  --action-bg: #1E2B2A;            /* 主按钮：深松烟墨绿黑 */
  --action-fg: #F3F1EC;            /* 主按钮文字：宣纸白 */
}

:root[data-theme="ink"] {
  color-scheme: dark;
  --surface-canvas: #1C2524;       /* 松烟墨主底色：克制深松绿墨韵，绝非死黑 */
  --surface-subtle: #242F2E;       /* 选中态 / 轻浮起 */
  --surface-elevated: #2A3635;     /* 浮层 / 边框内填 */
  --ink-primary: #EAE8E1;          /* 主文字：温润纸白 */
  --ink-secondary: #A1ABA8;        /* 次级正文 */
  --ink-muted: #6C7774;            /* 元数据与时间戳 */
  --rule-hairline: rgba(234, 232, 225, 0.11);
  --rule-strong: rgba(234, 232, 225, 0.22);
  --action-bg: #ECEAE4;            /* 墨底主按钮反转成宣纸块 */
  --action-fg: #1C2524;
}
```

---

## 2. 招牌原语：`Ink-Fade Illustration Mask`（墨底插画羽化遮罩）

**痛点**：在深色模式下，强行对浅底插画/点阵图做 `filter: invert(1)` 会破坏明暗关系，直接白框硬贴又像贴了块膏药。

**解法**：保留插画原本的宣纸底色，在 `Ink` 模式下仅在插画底部叠加一道平滑的羽化渐变，让纸面像被台灯柔和照亮一样自然溶入深墨正文区。

### Web CSS 实现
```css
.ink-figure {
  position: relative;
  overflow: hidden;
  background: #ECEAE4; /* 始终保留原纸底，保护点阵/线稿插画 */
}

.ink-figure::after {
  content: "";
  position: absolute;
  inset: 0;
  pointer-events: none;
  opacity: 0;
  background: linear-gradient(
    to bottom,
    transparent 42%,
    rgba(28, 37, 36, 0.58) 78%,
    var(--surface-canvas) 100%
  );
  transition: opacity 220ms cubic-bezier(0.22, 1, 0.36, 1);
}

:root[data-theme="ink"] .ink-figure::after {
  opacity: 1;
}
```

### SwiftUI 实现要点
```swift
ZStack(alignment: .bottom) {
    Color(red: 0xEC/255, green: 0xEA/255, blue: 0xE4/255)
    illustration
    if colorScheme == .dark {
        LinearGradient(
            stops: [
                .init(color: .clear, location: 0.42),
                .init(color: inkCanvas.opacity(0.6), location: 0.78),
                .init(color: inkCanvas, location: 1.0)
            ],
            startPoint: .top,
            endPoint: .bottom
        )
        .allowsHitTesting(false)
    }
}
```

---

## 3. 配套排版与结构纪律

- **边界靠线不靠阴影**：用 `1px solid var(--rule-hairline)` 划出左导航、主文区、右时间线/元数据栏，避免到处套圆角白卡。
- **元数据水平横栏**：日期、类型、版本、平台用等宽细竖线横向排开，信息密度高却极清爽。
- **主次动作鲜明**：主 CTA 用实心松烟墨块（墨模式下反转宣纸块），次动作仅用 1px 细边框描边，绝不堆满彩色按钮。
- **高阶配图风格**：单色点阵抖动（Dithering）插画或极简线稿与本主题契合度极高。
