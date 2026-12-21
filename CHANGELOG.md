# Changelog

All changes to WispCSS including new features, updates, and removals are documented here.

## [v1.0.14] - 2026-12-20

#### Added
- Added the `--input-row-height-offset` variable to align the height of the `input` and `shell` components. 增加`--input-row-height-offset`变量，以对齐`input`和`shell`组件的高度。
- Added the `--breakpoint`, `--pointer-type`, and `--hoverability` variables to `:root` for JS to determine the current media query breakpoint and device type, ensuring consistent breakpoint detection between CSS and JS. 对`:root`新增了`--breakpoint`、`--pointer-type`和`--hoverability`变量，以用于js判断当前媒体查询断点和设备类型，确保css和js的断点判断一致。
- Added multiple `@custom-variant` shortcuts, including: `hoverable`, `no-hoverable`, `touch`, `mouse`, `hybrid`, and `no-pointer`. 新增多个`@custom-variant`快捷查询，包括：`hoverable`、`no-hoverable`、`touch`、`mouse`、`hybrid`、`no-pointer`。
- Added the `fade.css` file to implement a container fade-out effect. 增加`fade.css` 文件，用于实现容器渐隐的效果。
- Added `bg-spinner`, `bg-spinner-light`, and `bg-spinner-dark` to implement loading background animations. 增加`bg-spinner`、`bg-spinner-light`和`bg-spinner-dark`，用来实现加载背景动画。
- Added the `--default-color-overlay` global variable. 增加`--default-color-overlay`全局变量。
- Added `hidden-position`. 增加`hidden-position`。


## [v1.0.13] - 2026-12-17

#### Changed
- Rename `popover-title`, `dialog-title`, and `drawer-title` to `popover-heading`, `dialog-heading`, and `drawer-heading`, respectively. 将`popover-title`、`dialog-title`、`drawer-title`分别改为`popover-heading`、`dialog-heading`和`drawer-heading`。
- Change all `data-role=title` attributes to `data-role=heading`. 将所有的`data-role=title`属性改成`data-role=heading`。
- Add `data-role=content` and `data-role=description` attributes to the `callout` component, and add `data-role=loading` and `data-role=close` nodes. 对`callout`组件新增`data-role=content`和`data-role=description`属性，并增加`data-role=loading`和`data-role=close`节点。
- Use `--ease-out` instead of `--default-transition-timing-function`. 使用`--ease-out`代替`--default-transition-timing-function`。


## [v1.0.12] - 2026-12-11

#### Changed
- Rename `shadow-bubble` to `shadow-overlay`. 将`shadow-bubble`改名为`shadow-overlay`。
- Changed the `bubble`-related components to `popover`. 将`bubble`相关的组件改成了`popover`。



## [v1.0.11] - 2026-12-10
#### Added
- Added the `masony` component. 新增`masony`组件。
- Added `dialog-top` / `dialog-bottom` / `dialog-start` / `dialog-end` shortcut classes, aliases of `dialog-top-center` / `dialog-bottom-center` / `dialog-center-start` / `dialog-center-end`. 新增对话框位置快捷类 `dialog-top` / `dialog-bottom` / `dialog-start` / `dialog-end`，分别是 `dialog-top-center` / `dialog-bottom-center` / `dialog-center-start` / `dialog-center-end` 的别名。
- Added the `popover` component (renamed from the former `bubble`): pure-CSS overlay surface with a host-relative arrow, the `popover` → `popover-wrapper` → `popover-body` structure, shared `--overlay-*` variables, and no backdrop. 新增 `popover` 组件（由原 `bubble` 改名）：带宿主相对方向箭头的纯 CSS 浮层，结构为 `popover` → `popover-wrapper` → `popover-body`，使用共享的 `--overlay-*` 变量，且没有 backdrop 遮罩。
- Added the `fade.css` edge-fade masks via `mask-image`: physical edges (`fade-left/right/top/bottom`), logical edges (`fade-start/end`, RTL-aware), two-sided masks (`fade-x/fade-y`), diagonal corner masks (`fade-top/bottom` × `left/right/start/end`) and `fade-*-*` custom distances (px / percentage / length). 新增 `fade.css` 边缘/角落渐隐工具：支持物理边、逻辑边（自动适配 RTL）、双向渐隐、对角角落渐隐及自定义渐隐距离，见 `examples/demo-fade.html`。

#### Fixed
- The label node of the `tree` component now supports appending `ellipisis-*` to achieve multi-line ellipsis. `tree`组件的label节点支持追加`ellipisis-*`实现多行省略。



## [v1.0.10] - 2026-12-08

#### Added
- Added `tree-lamp` and `tree-lines` styles. 新增`tree-lamp`和`tree-lines`风格。
- Added `textarea-*` utilities to control the height of a textarea, where `textarea-10` ≈ `rows=10`. 新增`textarea-*`，用来控制textarea的高度，`textarea-10`≈`row=10`。
- Add `collapsible`: pure-CSS disclosure/accordion panel (checkbox / radio, default-open, nested). 新增`collapsible`组件：纯 CSS 展开/折叠面板，支持 checkbox 独立面板、radio 互斥手风琴、`checked` 默认展开与嵌套，见`examples/demo-collapsible.html`。
- Added `grid-collapsible` / `grid-collapsible-*` / `grid-collapsible-on` / `grid-collapsible-off` utilities: grid row-height collapse container with a theme default duration, custom durations (integer ms or arbitrary time value) and on/off state classes. 新增 `grid-collapsible` / `grid-collapsible-*` / `grid-collapsible-on` / `grid-collapsible-off` 工具类：基于 grid 行高的折叠动画容器，默认使用主题慢速时长，`grid-collapsible-*` 支持整数毫秒或任意时长。
- Added `masonry` / `masonry-<cols>/<row>` / `masonry-cols-*` / `masonry-row-*` / `masonry-gap-*`: pure-CSS waterfall layout on a fine-grained grid row track, with per-child `--masonry-span`. 新增 `masonry` 瀑布流布局工具类：基于细粒度 grid 轨道，支持列数/轨道/间隙配置与子节点 `--masonry-span` 跨度，见 `examples/demo-masonry.html`。


## [v1.0.9] - 2026-11-30

#### Changed
- **Breaking**: bubble direction classes now describe the placement side relative to the host (button/trigger). `bubble-top` puts the bubble above the host (arrow at the bottom), `bubble-bottom` puts it below (arrow at the top), `bubble-start` / `bubble-end` put it at the host inline-start / inline-end. Anchor suffixes (`-start` / `-end` for vertical sides, `-top` / `-bottom` for horizontal sides) are unchanged. **破坏性变更**：气泡方向类名改为表示气泡相对宿主（按钮/触发器）的位置。`bubble-top` 表示气泡在宿主上方（箭头在底部），`bubble-bottom` 表示在下方（箭头在顶部），`bubble-start` / `bubble-end` 表示在宿主的行起始/行结束侧；锚点后缀语义不变。
- Rebuilt `dist` and synced `src-prefix/bubble.css`. 重新生成 `dist`，同步 `src-prefix/bubble.css`。
- Bubble base class now applies `display` / `width` / `height` from its variables, so `bubble-scale*` / `bubble-full` / `bubble-fullscreen` can actually resize the box. 气泡基础类现在应用 `display` / `width` / `height` 变量，使 `bubble-scale*` / `bubble-full` / `bubble-fullscreen` 能真正改变盒模型尺寸。

#### Added
- Add the `--default-full-gap` variable and the `size-safe-full`, `size-safe-viewport`, `size-safe-dynamic` utilities. 新增`--default-full-gap`变量，并新增`size-safe-full`、`size-safe-viewport`、`size-safe-dynamic`工具。
- Add bubble size utilities: `bubble-scale` (1x default input width), `bubble-scale-*` (N倍), `bubble-full` (safe full width) and `bubble-fullscreen` (safe full width + height). `bubble-*` now also accepts numeric spacing / arbitrary length for width. 新增气泡尺寸工具类：`bubble-scale`（1 倍默认输入宽度）、`bubble-scale-*`（N 倍）、`bubble-full`（安全全宽）、`bubble-fullscreen`（安全全宽 + 全高）；`bubble-*` 同时支持数字间距/任意长度设置宽度。
- Add explicit center anchor aliases `bubble-top-center` / `bubble-bottom-center` / `bubble-start-center` / `bubble-end-center`, equivalent to the bare direction classes (`bubble-top` / `bubble-bottom` / `bubble-start` / `bubble-end`) for neat anchor alignment. 新增显式居中对齐别名 `bubble-top-center` / `bubble-bottom-center` / `bubble-start-center` / `bubble-end-center`，与裸方向类（`bubble-top` / `bubble-bottom` / `bubble-start` / `bubble-end`）等价，仅用于锚点命名的工整对齐。
- Add the `bubble-detached` behavior utility (hides the indicator arrow and hover bridge); `bubble-center` and `bubble-fullscreen` now reuse it internally (visual result unchanged). 新增 `bubble-detached` 行为工具类（隐藏指示箭头与悬浮桥接层）；`bubble-center` 与 `bubble-fullscreen` 改为内部复用该类，视觉结果不变。


## [v1.0.8] - 2026-11-28

#### Fixed
- Remove the `-mark` suffix from icon names. 对图标的名称取消`-mark`后缀。
- Rename `background-cover` to `bg-image-cover` and add `bg-image-contain`. 将`background-cover`改名为`bg-image-cover`，并新增`bg-image-contain`。
- Resolve the conflict between `btn-icon` and `btn-pill` to ensure that `btn-icon` maintains a 1:1 aspect ratio. 解决`btn-icon`和`btn-pill`的冲突，确保btn-icon的宽高比例是1:1。
- Remove the default background color from pagination items in the `pagination-plain` style and adjust the spacing between pagination items.. 删除`pagination-plain`风格中分页的默认背景色，并调整分页之间的间距。

#### Added
- Extend Tailwind breakpoints with 3xl, 4xl, 5xl, and 6xl. 扩展tailwind的3xl/4xl/5xl/6xl断点。
- Add the `--text-md` variable, equivalent to `--text-base`. 新增`--text-md`变量，等同于`--text-base`。
- Add the `theme-block` utility to quickly apply themed styles to text blocks. 增加`theme-block`这个utility，以快速应用主题风格的文本块。
- Add the `object-contain` utility.新增`object-contain`这个utility。
- Add the `btns-*` extension to allow customization of button group theme colors. 增加`btns-*`扩展，允许自定义按钮组的主题颜色。


## [v1.0.7] - 2026-11-25

#### Fixed
- Updated the icon library and revised the icon naming convention to follow Lucide's naming conventions. 更新图标库，修改图标命名方式，改用lucide图标库的命名规范。


## [v1.0.6] - 2026-11-14

#### Added
- Added a `gtable` component that uses `grid` to simulate a `table` layout. 新增`gtable组件`，使用`grid`模拟`table`布局。


## [v1.0.5] - 2026-11-02

#### Fixed
- Fix some known errors and redundant code.

## [v1.0.4] - 2026-10-28

### Changes

#### Added
- Added handling for `menu` nodes.
- Added the `src-prefix` package for projects using the `tailwind` prefix.
- Added the `script-prefix.js` script; running `npm run prefix` generates prefixed `src` files.

#### Fixed
- Fixed the background color issue for `meter` nodes.
- Changed the `var(--spancing)*n` syntax to `--spacing(n)`;
- Used the `--theme` system approach to ensure variables work correctly in prefix mode.

#### Edited
- Changed the static `.light` and `.dark` classes to utility classes.

#### Removed
- Removed `normalize.css` and fully switched to Tailwind's Preflight.

## [v1.0.3] - 2026-08-03

### Changes

#### Added
- Added the `tree` component. / 新增`tree`组件。
- Added the `--default-size-check` variable to globally control the default size of radio and checkbox elements. / 新增`--default-size-check`变量，全局控制radio和checkbox的默认尺寸。

#### Fixed
- Fixed an issue where the `font-mono` font displayed incorrectly when rendering Chinese/Japanese text. / 修复`font-mono`字体在现实中文/日文时的问题。

#### Edited
- Changed the `disabled` color semantics to `placeholder`. / 将`disabled`颜色语义改成了`placeholder`。


## [v1.0.2] - 2026-07-30

### Changes

#### Added
- Added `pre.css` file and new utilities related to `pre` elements.  / 新增`pre.css`文件，并新增了与pre相关的utilities。

#### Fixed
- Modified the `segment` component to add a border to the `selected` item.  / 修改`segment`组件，对`selected`项添加边框。
- Modified the `blockquote-quote` utility to remove the `::after` pseudo-element.  / 修改了`blockquote-quote`这个utility，删除`::after`伪元素。
- Changed the default color of the `code` element to `currentColor`.  / 修改了`code`节点的默认颜色为`currentColor`。
- Updated the default background color of the `skeleton` component.  / 修改了`skeleton`组件的默认背景色。

## [v1.0.1] - 2026-07-14

### Distribution Files
- **Compiled CSS**: `dist/wispcss.css` — compiled production file
- **Examples**: `examples/index.html` directory with HTML demo files for all components

> Note: The `src/` directory contains commercial source CSS files and is **not** included in the published npm package. It is available for purchase separately.

### Changes

#### Added
- Initial release of WispCSS — a pure CSS component and utility library built on the Tailwind CSS v4 compiler.
- **Components**: 40+ UI components including buttons, badges, tags, breadcrumbs, pagination, steps, dividers, inputs, forms, switches, checkboxes, avatars, blockquotes, code blocks, kbd, links, emphasis, underline, ellipsis, gilt, spinner, progress, stats, rank, buoy, flag, segment, swatch, poster, blob, bubble, callout, alarm, aura, sketch, shadow, comment, tools, spacer, lamp, bookmark, dropmenu, droppanel, table, heading, dialog, deform, shimmer, shell, field, and more.
- **Utilities**: Supplemental utility classes not included in Tailwind CSS by default (`inline-flex-center`, `flex-center`, `disabled`, `inactive`, `text-3xs`, `text-2xs`, `hidden-appearance`, `bg-image-cover`, `rotate-*`).
- **Animation**: `transition` utilities and `animate-*` keyframe animation classes.
- **Color System**: Complete design token system based on the OKLCH color space with automatic dark/light mode adaptation.
- **Dark Mode**: Support via `.dark` class or `prefers-color-scheme: dark`.
- **RTL Support**: Direction-aware components using CSS logical properties and `:dir()` selector.
- **Tree-shaking**: All components written as Tailwind v4 `@utility` blocks for automatic dead code elimination.
- **Documentation**: Bilingual README (English and Chinese) with AI-friendly design notes.
- **Examples**: Comprehensive demo HTML files for every component with visual references.