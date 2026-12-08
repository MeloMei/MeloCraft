# 表面材质配方：Glass & Metal（轻量纯 CSS 玻璃与金属）

- **来源灵感**：[@volkanakielle — clean glass materials for your next product](https://x.com/volkanakielle/status/2129989682586849655)（2026-12-07，详见 [intake/2026-12-08-volkan-glass-materials.md](../../intake/2026-12-08-volkan-glass-materials.md)）
- **适用场景**：需要零 WebGL 依赖、轻量级半透明浮层、工具条、徽章或工业金属按钮表面的 Web 界面。
- **使用红线**：
  1. **不拿纯 CSS 冒充物理折射**：需要真实边缘弯曲与色散时，请走 [components/liquid-glass.md](../../components/liquid-glass.md) 的 WebGL2 开源原件；本页配方仅用于轻量表面质感。
  2. **仍遵守面板克制原则**：玻璃只给浮层与高频控件，严禁把整页侧栏和正文容器全糊上毛玻璃；动态/复杂底图上的文字必须保证可读对比度。
  3. **高反差条带校准法**：调任何半透明表面时，把它压在“网格 + 饱和色带 + 深炭带”三条交界处实测通透度、饱和度与边缘高光，不靠纯色背景空口瞎调。

---

## 1. 八种玻璃材质（Glass）

```css
/* 01 Clear — 极轻玻璃罩：保留背后清晰纹理，靠 1px 顶部高光立边界 */
.mat-clear {
  background: #FFFFFF0A;
  backdrop-filter: blur(2px);
  border: 1px solid #FFFFFFB3;
  box-shadow: inset 0 1px 0 #FFF;
}

/* 02 Frosted — 标准磨砂浮层：浅色界面通用，拉高 saturate(140%) 防发灰 */
.mat-frosted {
  background: #FFFFFF59;
  backdrop-filter: blur(24px) saturate(140%);
  border: 1px solid #FFFFFF8C;
}

/* 03 Liquid (CSS 近似光晕版) — 仅用于轻量模拟，非真物理边缘折射 */
.mat-liquid-css {
  background: #FFFFFF0F;
  backdrop-filter: blur(4px) saturate(180%);
  box-shadow:
    inset 0 2px 1px #FFFFFFE6,
    inset 0 -2px 1px #FFFFFF59,
    inset 0 0 28px #FFFFFF59;
}

/* 04 Satin — 柔和宣纸雾面：高模糊 + 暖白底，适合文字承载较多的浅浮层 */
.mat-satin {
  background: #FAF9F68C;
  backdrop-filter: blur(48px);
  border: 1px solid #FFFFFF66;
}

/* 05 Smoked — 烟熏深灰玻璃：暗色界面通用，压住背后杂色保白字清晰 */
.mat-smoked {
  background: #14141373;
  backdrop-filter: blur(16px) saturate(120%);
  border: 1px solid #FFFFFF24;
}

/* 06 Amber — 琥珀染底玻璃：暖色/警示焦点小面积点缀，禁止大面积滥用 */
.mat-amber {
  background: #E5522838;
  backdrop-filter: blur(18px) saturate(160%);
  border: 1px solid #FFFFFF59;
}

/* 07 Pearl — 珍珠柔光玻璃：微弱冷暖斜向光泽，适合浅色高级卡片装饰 */
.mat-pearl {
  background: linear-gradient(140deg, #FFFFFFA6, #ECE8F459 45%, #E8F2EE73);
  backdrop-filter: blur(28px);
}

/* 08 Obsidian — 黑曜亮面玻璃：顶部反光斜切 + 深黑半透底，适合深色精密控件 */
.mat-obsidian {
  background: linear-gradient(165deg, #FFFFFF29, #0A0A0AB8 40%);
  backdrop-filter: blur(10px);
  box-shadow: inset 0 1px 0 #FFFFFF59;
}
```

---

## 2. 两种工业金属材质（Metal）

```css
/* 09 Chrome — 镀铬五段高反光金属：适合极小面积物理拨片/旋钮/徽章 */
.mat-chrome {
  background: linear-gradient(
    180deg,
    #F7F7F5,
    #9C9B97 36%,
    #EDEDEA 50%,
    #55544F 64%,
    #D4D3CF
  );
  box-shadow: inset 0 1px 0 #FFF;
}

/* 10 Aluminium — 阳极氧化拉丝铝：1px 微拉丝纹理叠中性冷灰，适合硬件工具面板 */
.mat-aluminium {
  background:
    repeating-linear-gradient(90deg, #FFFFFF14 0 1px, transparent 1px 3px),
    linear-gradient(180deg, #D9D9D6, #B7B6B2 55%, #CFCECA);
}
```
