# Changelog

All changes to WispCSS including new features, updates, and removals are documented here.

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