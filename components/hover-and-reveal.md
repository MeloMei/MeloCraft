# 组件原语：Hover Card（悬浮预览卡）与 Click-to-Reveal（隐私点击揭露）

- **实战模板来源**：[pingdotgg/t3code](https://github.com/pingdotgg/t3code) 桌面端源码（`preview-card.tsx`、`shared-tooltip.tsx`、`closing-positioner.tsx`、`RedactedSensitiveText.tsx`）+ Radix / Base UI / Floating UI 行业标准（详见 [intake/2026-12-12-hover-card-and-redaction.md](../intake/2026-12-12-hover-card-and-redaction.md)）。
- **适用场景**：列表项/链接/头像/PR 的轻量化对象预览；设置页与状态栏里的邮箱、账号、API Key、Token 等防肩窥敏感信息展示。

---

## 1. Hover Card / Preview Card（悬浮详情预览卡）

**术语分工**：`Tooltip` 仅装一行纯文本且鼠标不可进入；`Popover` 需点击触发、承载表单交互；**`Hover Card` / `Preview Card`** 悬停弹出对象详情，且允许鼠标滑入卡片继续阅读或点击次级链接。

### 先定弹给谁、放什么（Melo 2026-12-13 定，做之前先跟 Melo 对一遍）

1. **可移入、可点击**：鼠标能滑进卡片，卡里的条目和动作都能直接点（如点某个板块直达、点某个错题点跳到该题、`重刷` / `继续` / `退出`）。只能看不能点的，降级成 `Tooltip` 或干脆不做。
2. **只给真有内容的对象弹卡**：先列出候选对象和每个对象卡里放什么，跟 Melo 对齐后再做。没有值得补充的信息就不弹，宁可不弹也不弹空壳，免得鼠标划过列表到处乱飘。
3. **微缩情报卡，不是表单**：不堆“标签：值”。只放一两个关键大数字（如 `87%`、`16:42`）、一条迷你状态（如红绿对错点阵、迷你进度条或原图缩略图）和一两个动作；卡里同样不写操作提示（见 [manifesto](../taste/manifesto.md) 黑名单“防御性过度解释”）。
4. **能收纳零碎入口**：账号这类对象的次级动作（改密、备份、退出）可以收进它的 Hover Card，让侧栏底部保持干净。

### 两种工程架构选型（照 T3 Code 模板拆分）

1. **独立富预览卡（如 PR / Issue / 链接卡片）**：使用 **`@base-ui/react/preview-card`**（或 `@radix-ui/react-hover-card` / `@floating-ui/react` `useHover` + `safePolygon`），通过 Portal 挂载到顶层防止父容器 `overflow: hidden` 裁切。
2. **高频长列表悬浮卡（如侧栏几十上百条线程、消息内文件芯片）**：**全页面只挂载 1 个共享浮层实例（Shared Provider）**，不给每一行单独挂 Popup，彻底消灭长列表 DOM 膨胀。

### 六条质感红线（照 T3 Code 实测参数）

| 细节点 | 硬性做法 |
| :--- | :--- |
| **三段时序节奏** | 初次悬停设开场延迟（独立预览卡 `200–300ms`，高密列表如 T3 侧栏 `600ms` 防扫过乱闪）；刚关掉一个再移到相邻项在 `400ms` 续开窗口内**零延迟切换**；移出留 `100–300ms` 宽容期 |
| **Safe Polygon 安全通道** | 鼠标从触发词斜移向悬浮卡跨过空隙时，动态计算多边形安全区保住卡片不中途闪关 |
| **同类滑行，异类瞬切** | 同方位同类型触发器（如工具栏、同列列表项）切换时平滑跟进；不同方位/类型（如列表行切到行内小按钮）直接瞬移，防止浮层横扫鼠标下方抢走 hover 焦点 |
| **克制微缩放与锚点** | `transform-origin` 绑定触发方向，入场/退场仅动 `scale(0.98) ↔ 1` 与 `opacity`（比普通弹窗更稳不晃），点击触发器立刻关闭 |
| **退场坐标冻结 + 滚出隐身** | 退场动画期间冻结锚点矩形（防止原节点卸载或列表刷新时浮层瞬移飞向 `(0,0)`）；原触发器滚出可视区时自动隐身（`data-anchor-hidden`） |
| **绝不隐藏唯一主操作** | 触屏无悬停态：Hover Card 仅放补充预览信息，移动端降级为点击展开或直达详情 |

---

## 2. Click-to-Reveal Redaction / Spoiler Mask（敏感字段点击揭露）

**标准术语**：账号与安全语境叫 **`Click-to-Reveal Redaction` / `Privacy Mask`**；带粒子雾化或马赛克动效时叫 **`Spoiler Mask` / `Spoiler Reveal`**（类似 Telegram 剧透粒子 / iMessage 隐形墨水）。

### 方案 A：零依赖桌面工具首选（T3 Code `RedactedSensitiveText` 模板）

最精致也最安全的做法**不是只给真文本套 CSS blur**，而是**「结构保形伪字符占位 + 三态防闪字状态机」**：

1. **未揭露时真值不进 DOM**：用确定性哈希把原文本映射成等长伪字符，**同时保留 `@`、`.`、`-`、`_` 等结构符号**（如 `user@domain.com` 映射为等宽伪串 `k7p4@q5r2t9.w8f`），叠 `blur-xs` 与 `select-none`。
   - 既防肩窥和录屏截明文（连 DevTools 与反模糊都还原不出原串），又因长度与分隔符一致，**点击揭露瞬间宽度几乎零抖动**。
2. **三态切换防闪字（`hidden` → `revealed` → `hiding` → `hidden`）**：
   - 点开：`hidden → revealed`，直接切真值并去掉模糊；
   - 再点盖回：**先切 `hiding`（保留真值、加回模糊），监听模糊过渡 `finished` 结束后再切回 `hidden` 替换成伪字符**——彻底避免在模糊盖实前闪出一帧乱码。
3. **配套交互礼仪**：
   - 用原生 `<button type="button">` 承接点击，`aria-label` 随状态切换（显示 / 隐藏）；**屏幕上不出现任何“点击显示”类提示文字或悬浮提示**，被遮住这件事靠雾本身说明；
   - 高频复制场景（如 API Key）在遮罩旁提供独立“复制”键，**不揭开明文也能安全复制**；离开页面自动重新盖回。

### 外观：T3 式雾面 + 悬停一道扫光（Melo 2026-12-13 放行的刷题工具实现）

- **只有雾，没有块**：文字本身 `filter: blur(5.5px)` + `user-select: none`；不画格子马赛克、不加灰底块、不加边框。按钮用 `padding: 2px 5px` 配等量负 `margin`，点击热区变大但不挤动布局。
- **悬停扫光（Melo 点名夸“挺帅”）**：仅在未揭露时，悬停触发一次斜向高光扫过：伪元素宽 `58%`，`linear-gradient(100deg, transparent, rgba(255,255,255,.9) 46%, 强调色 14% 透明度 58%, transparent)`，`skewX(-12deg)`，从 `translateX(-130%)` 到 `260%`，`720ms`，`cubic-bezier(0.2, 0.8, 0.2, 1)`，只动 `transform`。
- **点击对焦**：`filter` 在 `220ms` 内从 `5.5px` 过渡到 `0`；揭露后旁边的复制键从 `opacity 0 / scale(0.8)` 延迟 `60ms`、`160ms` 内浮现；再点重新起雾。
- **降级**：`prefers-reduced-motion: reduce` 时去掉扫光，只保留雾和对焦过渡。
- 高敏感字段（密码、密钥）仍按上面的保形伪字符方案让真值不进 DOM，外观照此处理。

### 方案 B：需要 Telegram 动态粒子/马赛克雾化感（可选开源复用）

若需要更偏趣味/社交感的流动粒子马赛克，直接复用成熟开源件（不手写高耗 Canvas 粒子循环）：
- React：[`molefrog/spoiled`](https://github.com/molefrog/spoiled)（`npm i spoiled`，CSS Houdini + Canvas 回退）
- 跨框架 Web Component：[`shajidhasan/spoilerjs`](https://github.com/shajidhasan/spoilerjs)（零依赖 `<spoiler-span>`）
- 必须响应 `prefers-reduced-motion: reduce`：关闭粒子飘动，降级为静态细噪点/模糊遮罩 + `opacity` 淡出。
