---
name: css-coding-standard
description: CSS/SCSS 编码与 CR 阶段强制遵循的编码规范。在编写或审查 CSS/SCSS 代码时必须逐条检查本规则。适用于编码阶段（写代码）和 CR 阶段（代码评审）。
metadata:
  type: coding-standard
  language: css
---

# CSS 编码与 CR 规范

> 编码和 CR 阶段**必须**逐条遵守以下规则。适用 CSS3 / SCSS / PostCSS / 现代浏览器。

---

## 触发时机

- 编写 / 修改 CSS/SCSS 代码时
- 对 CSS/SCSS 代码进行 Code Review 时
- 在 spec-driven-delivery 流水线的 ④ 编码 和 ⑤ CR 阶段涉及样式代码时

---

## 一、命名规约（强制检查）

- [ ] CSS 类名使用 `kebab-case`（`user-profile`、`nav-item`、`btn-primary`）
- [ ] CSS 变量使用 `--` 前缀 + `kebab-case`（`--color-primary`、`--font-size-lg`）
- [ ] ID 选择器仅用于 JS 钩子（`#js-user-dropdown`），禁止用于样式
- [ ] 不使用拼音与英文混合命名
- [ ] BEM 命名方法论：Block（`.card`）、Element（`.card__header`）、Modifier（`.card--highlighted`）
- [ ] 工具类使用语义化命名（`.text-center`、`.mt-4`，非 `.red-text`）

## 二、选择器规范（强制检查）

- [ ] **禁止 `!important`**（覆盖第三方库除外，需注释说明）
- [ ] **选择器嵌套不超过 3 层**（SCSS/Less）
- [ ] 禁止通配符选择器 `*` 设置样式（CSS Reset 除外）
- [ ] 禁止标签选择器定义组件样式（`.btn` 而非 `button`）
- [ ] 避免后代选择器（`.parent .child`），优先独立类名
- [ ] 优先类选择器，选择器越短越好

## 三、代码格式（强制检查）

- [ ] 使用 `Prettier` + `Stylelint` 格式化，CI 中格式检查
- [ ] 2 空格缩进
- [ ] 每个属性声明独占一行
- [ ] 选择器和 `{` 之间有空格
- [ ] 属性声明以分号 `;` 结尾
- [ ] 逗号后、冒号后有空格
- [ ] 多个选择器共享规则时每个独占一行
- [ ] 颜色值小写十六进制，优先缩写（`#fff`，非 `#FFFFFF`）
- [ ] 零值不加单位（`margin: 0`，非 `margin: 0px`）
- [ ] 小数前加前导零（`opacity: 0.5`，非 `opacity: .5`）
- [ ] 多行注释 `/* */`，`/*` 和 `*/` 各独占一行
- [ ] 属性按逻辑分组排列：定位 → 盒模型 → 排版 → 视觉 → 其他
- [ ] 每个规则块间保留空行

## 四、布局与响应式（强制检查 — CSS 核心）

- [ ] **布局使用 Flexbox 或 CSS Grid**，禁止 `float` 布局
- [ ] **使用 CSS 变量定义设计令牌**（颜色、字体、间距、圆角、阴影）
- [ ] 媒体查询断点统一定义，禁止随意断点值
- [ ] **Mobile First 策略**：默认移动端样式，`min-width` 扩展大屏
- [ ] **禁止固定 `px` 字体大小**（根元素除外），使用 `rem` 或相对单位
- [ ] 使用 Container Queries（`@container`）进行组件级响应式
- [ ] 使用 `clamp()` 实现流式排版
- [ ] CSS Grid 的 `auto-fit` + `minmax()` 实现自适应网格

## 五、组件化与架构（强制检查）

- [ ] CSS 文件按职责分类组织（`base/`、`components/`、`layout/`、`pages/`、`utils/`、`variables/`）
- [ ] **组件样式必须隔离**（Vue scoped / CSS Modules / BEM / Shadow DOM）
- [ ] 禁止组件中使用全局类名选择器
- [ ] 动画定义明确 `duration` 和 `timing-function`
- [ ] 使用 `@layer` 组织样式优先级层（Cascade Layers）
- [ ] 主题切换使用 CSS 变量 + `data-theme` 或 `prefers-color-scheme`

## 六、性能优化（强制检查）

- [ ] 避免 `@import` 导入多个外部 CSS（阻塞渲染）
- [ ] **动画优先 `transform` 和 `opacity`**，禁止动画 `width`/`height`/`top`/`left`
- [ ] 动画元素使用 `will-change` 提示，动画结束后移除
- [ ] 长页面使用 `content-visibility: auto`
- [ ] 减少 `box-shadow`、`filter`、`backdrop-filter` 高开销属性
- [ ] 关键 CSS 内联 HTML，非关键 CSS 异步加载
- [ ] `font-display: swap` 避免字体加载阻塞

## 七、SCSS 专项（强制检查）

- [ ] 变量优先 CSS 自定义属性（`--var`），仅编译时用 SCSS 变量（`$var`）
- [ ] `@mixin` 命名 `kebab-case`
- [ ] **`@extend` 仅用于占位符选择器（`%placeholder`）**，禁止 extend 实际类名
- [ ] 嵌套层级不超过 3 层

## 八、无障碍 A11y（强制检查）

- [ ] **可交互元素必须有焦点样式**（`:focus-visible`）
- [ ] **禁止 `outline: none` 不提供替代焦点样式**
- [ ] 文字/背景对比度满足 WCAG 2.1 AA（正文 4.5:1，大文字 3:1）
- [ ] 不能仅用颜色传达信息（需配合图标/文字）
- [ ] 使用 `prefers-reduced-motion` 减少动画敏感用户体验
- [ ] 屏幕阅读器隐藏装饰内容用 `.sr-only` 类

## 九、注释规约（强制检查）

- [ ] 每个 CSS 文件/SCSS 模块头部注释（功能、作者）
- [ ] 主要样式区块使用分隔注释标识
- [ ] hack 技巧或浏览器兼容处理必须注释说明原因
- [ ] 代码修改时注释同步修改
- [ ] `TODO`/`FIXME` 注明标记人与时间

## 十、安全规约（强制检查）

- [ ] 禁止 `url()` 加载不可信来源资源
- [ ] 禁止 `expression()`（IE）或 `behavior`（IE）
- [ ] 用户生成的样式信息必须服务端校验和白名单过滤
- [ ] CSP 限制 `style-src` 来源

## 十一、测试（强制检查）

- [ ] 使用 `Stylelint` 进行代码质量检查，集成 CI
- [ ] 视觉回归测试（`Chromatic`/`Percy`/`Playwright` 截图对比）
- [ ] 跨浏览器兼容性覆盖 Chrome/Firefox/Safari/Edge 最新两版本

## 十二、工程结构（强制检查）

- [ ] 7-1 架构：`abstracts/`、`base/`、`components/`、`layout/`、`pages/`、`themes/`、`vendors/`、`main.scss`
- [ ] 使用 `PostCSS` + `autoprefixer` 自动添加浏览器前缀
- [ ] 使用 `Stylelint` + `stylelint-config-standard-scss`
- [ ] 使用 `PurgeCSS` 移除未使用 CSS
- [ ] `browserslist` 配置明确支持的浏览器范围

## CR 检查清单（评审时逐项确认）

| # | 类别 | 检查项 | 通过? |
|---|---|---|---|
| 1 | 命名 | kebab-case 类名；CSS 变量 `--` 前缀；无 ID 选择器用于样式 | |
| 2 | 选择器 | 无 !important（合理除外）；嵌套 ≤3 层；无通配符/标签选择器 | |
| 3 | 布局 | Flexbox/Grid；Mobile First；CSS 变量设计令牌；rem 字体 | |
| 4 | 隔离 | scoped/Modules/BEM；无全局类名污染 | |
| 5 | 性能 | 动画 transform/opacity；无 @import 阻塞；will-change 合理使用 | |
| 6 | 无障碍 | 焦点样式；对比度；prefers-reduced-motion；不依赖纯色传达 | |
| 7 | 响应式 | 统一断点；min-width 策略；clamp() 流式排版 | |
| 8 | 格式 | Stylelint+Prettier 通过；2 空格；属性分组排列 | |
| 9 | 兼容 | browserslist 配置；autoprefixer；font-display: swap | |
| 10 | 安全 | 无可信外 url()；无 expression/behavior；CSP 合规 | |
