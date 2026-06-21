---
name: vue-coding-standard
description: Vue 编码与 CR 阶段强制遵循的编码规范。在编写或审查 Vue 3 代码时必须逐条检查本规则。适用于编码阶段（写代码）和 CR 阶段（代码评审）。
metadata:
  type: coding-standard
  language: vue
---

# Vue 编码与 CR 规范

> 编码和 CR 阶段**必须**逐条遵守以下规则。适用 Vue 3.x + Vite + Pinia + TypeScript。

---

## 触发时机

- 编写 / 修改 Vue 组件代码时
- 对 Vue 代码进行 Code Review 时
- 在 spec-driven-delivery 流水线的 ④ 编码 和 ⑤ CR 阶段涉及 Vue 代码时

---

## 一、命名规约（强制检查）

- [ ] 组件名 `PascalCase`，由两个及以上单词组成（`UserProfile`、`TodoItem`）
- [ ] SFC 文件名 `PascalCase`（`UserProfile.vue`）
- [ ] 组合式函数 `use` 开头 `camelCase`（`useUserList`、`useAuth`）
- [ ] props/emits/data/computed 属性 `camelCase`
- [ ] 常量全大写下划线分隔（`MAX_RETRY_COUNT`）
- [ ] 不使用拼音与英文混合命名
- [ ] 基础组件 `Base`/`App`/`V` 前缀（`BaseButton`）
- [ ] 单例组件 `The` 前缀（`TheHeader`）
- [ ] 紧密耦合组件使用父组件名前缀（`TodoListItem`）

## 二、组件设计（强制检查）

- [ ] 单一职责，模板超过 200 行考虑拆分
- [ ] **props 必须定义类型和默认值**（`withDefaults`）
- [ ] **emits 必须显式声明**，禁止隐式事件
- [ ] **禁止在子组件中直接修改 props**（单向数据流）
- [ ] **禁止在模板中编写复杂表达式**，抽取为 `computed` 或方法
- [ ] 统一使用 `<script setup>` + Composition API，禁止混用 Options API
- [ ] 组件必须添加 `name` 属性（`defineOptions` 或文件名）
- [ ] 状态使用 `ref`（基本类型）或 `reactive`（对象），优先 `ref`
- [ ] `provide`/`inject` 仅用于深层组件树状态共享

## 三、代码格式（强制检查）

- [ ] 使用 `ESLint` + `Prettier` 格式化，CI 中格式检查
- [ ] 2 空格缩进
- [ ] 单行不超过 100 字符
- [ ] SFC 块顺序：`<script setup>` → `<template>` → `<style>`（或团队统一约定）
- [ ] 属性超过 3 个时每个属性独占一行
- [ ] 自闭合无内容组件 `<MyComponent />`
- [ ] **`v-for` 必须配合 `:key`**，且 key 值唯一稳定（禁止 index）
- [ ] **禁止同一元素同时 `v-if` + `v-for`**，使用 `<template>` 包裹
- [ ] `//` 与注释间有且仅一个空格
- [ ] 单个组件 `<script>` 不超过 200 行

## 四、响应式与状态管理（强制检查 — Vue 核心）

- [ ] **禁止直接解构 `reactive`**，使用 `toRefs`/`toRef`
- [ ] `ref()` 访问值必须用 `.value`（模板中自动解包）
- [ ] `watchEffect`/`watch` 副作用必须在清理函数中取消
- [ ] 跨组件状态使用 **Pinia**（新项目禁止 Vuex）
- [ ] Pinia store 命名 `use` 开头 `camelCase`（`useUserStore`）
- [ ] Pinia store 优先 Setup Store 语法（函数式）
- [ ] 大型对象/第三方实例使用 `shallowRef`/`shallowReactive`
- [ ] `computed` 保持纯函数，不执行副作用

## 五、路由与导航（强制检查）

- [ ] 路由路径 `kebab-case`（`/user-profile`）
- [ ] 路由 `name` 使用 `PascalCase`（`UserProfile`）
- [ ] 导航使用命名路由 `router.push({ name: '...' })`，禁止硬编码路径
- [ ] 权限校验放在路由守卫中，不在组件内处理
- [ ] 路由懒加载 `() => import('@/views/xxx.vue')`

## 六、模板与控制语句（强制检查）

- [ ] `v-for` 和 `v-if` 禁止同元素（见格式第 8 条）
- [ ] `v-bind` 缩写 `:`，`v-on` 缩写 `@`，团队统一
- [ ] 模板中禁止 `==`，使用 `===`
- [ ] 大列表（>1000 项）使用虚拟滚动
- [ ] props 必须类型验证和默认值

## 七、注释规约（强制检查）

- [ ] 组件在 `<script setup>` 顶部添加 JSDoc 注释（功能、使用场景）
- [ ] 复杂 props 添加注释说明用途和取值范围
- [ ] 方法内单行注释在被注释语句上方另起一行
- [ ] 代码修改时注释同步修改
- [ ] `TODO`/`FIXME` 注明标记人与时间

## 八、错误处理（强制检查）

- [ ] 所有异步操作必须错误处理（`try-catch` 或 `.catch()`）
- [ ] 全局错误处理 `app.config.errorHandler`
- [ ] API 层统一封装错误处理（网络/业务/权限分类）
- [ ] 禁止吞没异常（catch 后什么都不做）
- [ ] 异步组件 `defineAsyncComponent` 配合 error/loading 组件

## 九、日志规约（强制检查）

- [ ] **生产环境禁止 `console.log`**，使用统一日志服务
- [ ] 错误日志包含：错误信息、组件名、参数、堆栈
- [ ] 日志使用模板字符串，禁止 `+` 拼接

## 十、安全规约（强制检查）

- [ ] **禁止 `v-html` 渲染未过滤的用户输入**（防 XSS，需先 DOMPurify）
- [ ] 敏感数据必须脱敏展示
- [ ] API 请求携带认证 Token（Axios 拦截器统一处理）
- [ ] 表单提交 CSRF 验证
- [ ] 用户输入参数必须有效性验证（前端 + 后端双重）
- [ ] 路由守卫权限校验
- [ ] 敏感信息（API Key）不出现在前端代码中

## 十一、单元测试（强制检查）

- [ ] 遵守 AIR 原则
- [ ] 使用 `Vitest` + `@vue/test-utils`（推荐）
- [ ] 测试文件在 `__tests__/` 或同级 `*.test.ts`/`*.spec.ts`
- [ ] 禁止 `console.log` 验证，使用 `expect` 断言
- [ ] 核心组件覆盖率 80% 以上
- [ ] 测试关注行为（渲染输出、交互），非实现细节

## 十二、工程结构（强制检查）

- [ ] 目录结构：`api/`、`components/`（base/common）、`composables/`、`layouts/`、`router/`、`stores/`、`styles/`、`types/`、`utils/`、`views/`
- [ ] 页面组件按功能模块组织子目录
- [ ] 生产环境禁止预发布版本依赖
- [ ] `package-lock.json`/`pnpm-lock.yaml` 提交到版本控制
- [ ] 使用 Vite 构建
- [ ] CI 集成：`eslint`、`prettier --check`、`vitest run`、`vue-tsc --noEmit`

## CR 检查清单（评审时逐项确认）

| # | 类别 | 检查项 | 通过? |
|---|---|---|---|
| 1 | 编译 | `vue-tsc --noEmit` 无类型错误 | |
| 2 | 组件 | props/emits 声明完整；单向数据流；无复杂模板表达式 | |
| 3 | 响应式 | 无 reactive 解构；ref 正确使用 .value；computed 纯函数 | |
| 4 | 安全 | 无未过滤 v-html；CSRF；敏感信息不暴露 | |
| 5 | 路由 | 命名路由；懒加载；守卫权限 | |
| 6 | 错误处理 | 异步有 catch；全局 errorHandler；不吞异常 | |
| 7 | 模板 | v-for 有 key；无 v-if+v-for 同元素；=== 比较 | |
| 8 | 性能 | 大列表虚拟滚动；shallowRef 大对象；路由懒加载 | |
| 9 | 测试 | Vitest；expect 断言；行为测试；覆盖率 80%+ | |
| 10 | 格式 | ESLint+Prettier 通过；2 空格；属性多时换行 | |
