---
name: typescript-coding-standard
description: TypeScript 编码与 CR 阶段强制遵循的编码规范。在编写或审查 TypeScript/JavaScript 代码时必须逐条检查本规则。适用于编码阶段（写代码）和 CR 阶段（代码评审）。
metadata:
  type: coding-standard
  language: typescript
---

# TypeScript 编码与 CR 规范

> 编码和 CR 阶段**必须**逐条遵守以下规则。适用 TypeScript 5.x + Node.js / Browser。

---

## 触发时机

- 编写 / 修改 TypeScript/JavaScript 代码时
- 对 TypeScript 代码进行 Code Review 时
- 在 spec-driven-delivery 流水线的 ④ 编码 和 ⑤ CR 阶段涉及 TypeScript 代码时

---

## 一、命名规约（强制检查）

- [ ] 类名、接口名、类型别名、枚举名 `PascalCase`
- [ ] 函数名、方法名、变量名、参数名 `camelCase`
- [ ] 常量全大写，下划线分隔（`MAX_RETRY_COUNT`、`API_BASE_URL`）
- [ ] 泛型参数单个大写字母或有意义的 `PascalCase`（`T`、`TResult`）
- [ ] 不使用拼音与英文混合命名
- [ ] 文件名 `kebab-case` 或 `camelCase`，团队内统一
- [ ] 布尔变量使用 `is`/`has`/`can`/`should` 前缀
- [ ] 接口名不使用 `I` 前缀（TS 社区惯例）
- [ ] 设计模式体现在命名中（`OrderFactory`、`LoginProxy`）

## 二、类型系统（强制检查 — TypeScript 核心）

- [ ] **禁止使用 `any` 类型**，用 `unknown` + 类型收窄替代
- [ ] **禁止 `@ts-ignore`**，使用 `@ts-expect-error` + 注释说明
- [ ] **公开 API 函数参数和返回值必须显式声明类型**
- [ ] 优先 `interface` 定义对象结构，`type` 用于联合/交叉/映射类型
- [ ] 使用 `enum` 或 `as const` 定义常量集合，禁止魔法值
- [ ] 使用可辨识联合类型（Discriminated Unions）表达多态
- [ ] 可选属性用 `?`，非 `| undefined`
- [ ] 合理使用 `Partial`、`Required`、`Pick`、`Omit`、`Record` 等工具类型
- [ ] `tsconfig.json` 必须 `strict: true`，禁止降低严格性
- [ ] 不可变属性使用 `readonly`；不可变数组使用 `readonly T[]`

## 三、常量规约（强制检查）

- [ ] 不允许魔法值直接出现在代码中
- [ ] 常量命名语义完整（`DEFAULT_REQUEST_TIMEOUT_MS`，非 `TIMEOUT`）
- [ ] 常量按功能归类（`constants/cache.ts`、`constants/config.ts`）
- [ ] 固定范围值使用 `enum` 或 `as const`

## 四、代码格式（强制检查）

- [ ] 使用 `ESLint` + `Prettier` 格式化，CI 中格式检查
- [ ] 2 空格缩进
- [ ] 单行不超过 100 字符
- [ ] 左大括号不换行，右大括号独占一行
- [ ] 运算符左右有空格
- [ ] **使用 `===` 和 `!==`**，禁止 `==` 和 `!=`
- [ ] 语句末尾统一（加分号或不加分号），团队内保持一致
- [ ] 字符串统一单引号（JSX 属性除外），团队内保持一致
- [ ] `//` 与注释间有且仅一个空格
- [ ] 源文件 UTF-8 编码，Unix 换行符
- [ ] 单个函数不超过 80 行
- [ ] 不同逻辑间插入空行分隔
- [ ] **优先 `async/await` 替代 `.then()` 链**

## 五、OOP 与函数式（强制检查）

- [ ] 外部接口不允许修改签名，过时接口加 `@deprecated`
- [ ] **禁止 `arguments`**，使用剩余参数 `...args`
- [ ] 构造方法禁止复杂业务逻辑，放 `init()` 方法
- [ ] 访问控制从严：默认 `private`，仅暴露必要的 `public`
- [ ] 优先纯函数（pure function），相同输入相同输出
- [ ] 使用依赖注入（DI）管理依赖（`tsyringe`/`inversify`）
- [ ] 循环体内字符串连接用数组 `push` + `join` 或模板字符串
- [ ] 慎用 `class` 继承，优先组合和函数式

## 六、集合与数据处理（强制检查）

- [ ] 键非字符串时使用 `Map` 替代对象
- [ ] 去重使用 `Set`
- [ ] **不修改函数参数对象**，使用展开运算符创建副本
- [ ] 优先高阶方法（`map`/`filter`/`reduce`/`find`）替代 `for` 循环
- [ ] 初始化集合指定初始大小

## 七、异步与并发（强制检查 — TypeScript 核心）

- [ ] **异步函数必须处理错误**，`try-catch` 包裹 `await`
- [ ] **多个独立异步操作用 `Promise.all()` 并行**，不串行等待
- [ ] 需要所有结果（含失败）使用 `Promise.allSettled()`
- [ ] **禁止在循环中使用 `await`**，用 `Promise.all()` + `map()` 并行
- [ ] 大量并发请求使用 `p-limit` 限制并发数
- [ ] 使用 `AbortController` 实现请求取消和超时

## 八、控制语句（强制检查）

- [ ] `switch` 每个 `case` 有 `break`/`return`/`throw`，必须含 `default`
- [ ] `if/else if/else` 不超过 3 层，超过用提前返回/策略模式
- [ ] 高并发避免用"等于"判断中断，使用区间判断
- [ ] 不在条件表达式中执行复杂语句，赋值给布尔变量
- [ ] 避免取反逻辑运算符

## 九、注释规约（强制检查）

- [ ] 类、接口、公开方法使用 JSDoc `/** */`
- [ ] JSDoc 包含：功能、`@param`、`@returns`、`@throws`
- [ ] 方法内单行注释在被注释语句上方另起一行
- [ ] 枚举成员必须有注释
- [ ] 代码修改时注释同步修改
- [ ] `TODO`/`FIXME` 注明标记人与时间

## 十、错误处理（强制检查）

- [ ] 可预检查的异常不用 `catch`（如空指针、越界）
- [ ] 异常不用做流程控制
- [ ] 捕获异常必须处理，不空 `catch`
- [ ] `finally` 必须关闭资源
- [ ] **禁止 `finally` 中 `return`**
- [ ] 自定义错误类继承 `Error`，含 `name` 和 `message`
- [ ] 对外 API 使用错误码；内部用异常；跨服务用 Result 模式

## 十一、日志规约（强制检查）

- [ ] 使用 `winston`/`pino`，禁止 `console.log` 输出生产日志
- [ ] 日志文件至少保存 15 天，安全日志不少于 6 个月
- [ ] 变量使用模板字符串，禁止 `+` 拼接
- [ ] `debug`/`trace` 级别判断日志级别开关
- [ ] 错误日志包含案发现场信息和堆栈
- [ ] 生产环境禁止 `debug` 日志

## 十二、安全规约（强制检查）

- [ ] SQL 参数使用参数绑定，禁止字符串拼接
- [ ] **用户输入参数必须有效性验证**（`zod`/`joi`/`class-validator`）
- [ ] 禁止向 HTML 输出未过滤的用户数据（防 XSS）
- [ ] 表单/AJAX 必须 CSRF 验证
- [ ] 敏感信息不硬编码，使用环境变量
- [ ] **禁止 `eval()`、`new Function()`、`setTimeout/setInterval(string)`**
- [ ] 使用 `helmet` 设置安全 HTTP 头

## 十三、数据库规约（强制检查）

- [ ] 使用 `Prisma`/`TypeORM`/`Drizzle`，避免原始 SQL 字符串
- [ ] 使用参数化查询
- [ ] 不使用 `SELECT *`
- [ ] 更新记录同时更新 `updatedAt`
- [ ] 连接池管理，设置合理最大连接数

## 十四、工程结构（强制检查）

- [ ] 后端分层：`config/`、`controllers/`、`services/`、`repositories/`、`models/`、`dtos/`、`middlewares/`、`utils/`
- [ ] 前端按功能模块组织：`features/`、`shared/`、`app/`
- [ ] 生产环境禁止预发布版本依赖
- [ ] 锁定依赖版本文件提交到版本控制
- [ ] CI 集成：`eslint`、`prettier --check`、`tsc --noEmit`、`vitest run`

## CR 检查清单（评审时逐项确认）

| # | 类别 | 检查项 | 通过? |
|---|---|---|---|
| 1 | 编译 | `tsc --noEmit` 无类型错误 | |
| 2 | 类型 | 无 any；无 @ts-ignore；strict 模式 | |
| 3 | 异步 | try-catch 包裹 await；Promise.all 并行；循环无 await | |
| 4 | 安全 | SQL 参数化；输入校验（zod）；无 eval；无硬编码密钥 | |
| 5 | 错误处理 | 不空 catch；finally 释放资源；自定义错误类 | |
| 6 | 命名 | PascalCase 类型；camelCase 变量；全大写常量 | |
| 7 | 集合 | 不修改参数；展开运算符；高阶方法 | |
| 8 | 日志 | winston/pino；模板字符串；生产无 debug | |
| 9 | 测试 | Vitest；expect 断言；覆盖率 70%+ | |
| 10 | 格式 | ESLint+Prettier 通过；2 空格；=== 比较 | |
