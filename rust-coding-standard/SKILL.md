---
name: rust-coding-standard
description: Rust 编码与 CR 阶段强制遵循的编码规范。在编写或审查 Rust 代码时必须逐条检查本规则。适用于编码阶段（写代码）和 CR 阶段（代码评审）。
metadata:
  type: coding-standard
  language: rust
---

# Rust 编码与 CR 规范

> 编码和 CR 阶段**必须**逐条遵守以下规则。

---

## 触发时机

- 编写 / 修改 Rust 代码时
- 对 Rust 代码进行 Code Review 时
- 在 spec-driven-delivery 流水线的 ④ 编码 和 ⑤ CR 阶段涉及 Rust 代码时

---

## 一、命名规约（强制检查）

- [ ] 类型名（struct/enum/trait/type alias）使用 `UpperCamelCase`
- [ ] 函数名、方法名、变量名、模块名使用 `snake_case`
- [ ] 常量（`const`/`static`）全大写，下划线分隔
- [ ] 生命周期参数 `'a`、`'de`、`'src` 等
- [ ] 泛型参数单个大写字母或 `UpperCamelCase`
- [ ] 不使用拼音与英文混合命名
- [ ] crate 名 `snake_case`，简短有意义
- [ ] 枚举变体（variant）使用 `UpperCamelCase`

## 二、常量规约（强制检查）

- [ ] 不允许魔法值，使用 `const` 或 `static` 预定义
- [ ] 常量命名语义完整（`MAX_CACHE_ENTRY_COUNT`，非 `MAX_COUNT`）
- [ ] 常量按功能归类，不使用一个模块维护所有常量
- [ ] 固定范围值使用 `enum` 定义

## 三、代码格式（强制检查）

- [ ] 使用 `rustfmt` 格式化，CI 中 `cargo fmt --check`
- [ ] 4 空格缩进，禁止 tab
- [ ] 单行不超过 100 字符
- [ ] 左大括号不换行，右大括号独占一行
- [ ] 运算符左右有空格
- [ ] `//` 与注释间有且仅一个空格
- [ ] 源文件 UTF-8 编码，Unix 换行符
- [ ] 单个函数不超过 80 行
- [ ] 使用 `clippy` 静态分析，CI 中 `cargo clippy -- -D warnings`

## 四、所有权与类型系统（强制检查 — Rust 核心）

- [ ] **优先借用 `&T`/`&mut T`**，不获取不必要的所有权
- [ ] **避免不必要的 `clone()`**，每次 clone 意味着堆分配
- [ ] 用 `Option<T>` 表示可能缺失，`Result<T, E>` 表示可能失败
- [ ] **使用 `?` 运算符传播错误**，不手写冗长 `match`
- [ ] **生产代码禁止 `unwrap()`/`expect()`**（测试代码除外），使用 `?`、`unwrap_or`、`if let`、`match`
- [ ] `unsafe` 块必须添加 safety 注释，尽量缩小作用范围
- [ ] 自定义类型实现 `Debug` trait（`#[derive(Debug)]`）
- [ ] 优先 `String` 存储所有权字符串，`&str` 传递和比较
- [ ] 使用 `thiserror` 定义错误类型，`anyhow` 应用级错误处理
- [ ] 访问控制从严：默认 `private`，仅暴露必要的 `pub`，使用 `pub(crate)`
- [ ] 使用 newtype 模式增强类型安全（`struct UserId(u64)`）

## 五、集合规约（强制检查）

- [ ] 创建 `Vec`/`HashMap` 时用 `with_capacity()` 预分配空间
- [ ] 使用 `entry` API 操作 `HashMap`，避免先查后插
- [ ] 不在遍历集合时修改集合，使用 `retain`、`drain_filter`
- [ ] 优先使用迭代器链式操作替代手动循环
- [ ] 查找频繁考虑 `HashSet`/`BTreeSet` 替代 `Vec::contains`

## 六、并发规约（强制检查 — Rust 核心）

- [ ] 优先 `async/await` + `tokio`/`async-std`，不手动管理线程
- [ ] 创建线程指定名称（`thread::Builder::new().name(...)`)
- [ ] 跨线程共享用 `Arc<Mutex<T>>`/`Arc<RwLock<T>>`，禁止 `static mut`
- [ ] 异步上下文使用 `tokio::sync::Mutex`，不用 `std::sync::Mutex`
- [ ] 多锁获取保持一致顺序（防死锁），尽量缩小锁范围
- [ ] 高并发使用有界 channel（bounded），防止内存耗尽
- [ ] 数据并行使用 `rayon`
- [ ] 并发场景优先 `DashMap` 替代 `Mutex<HashMap>`

## 七、控制语句（强制检查）

- [ ] `match` 必须覆盖所有模式，禁止 `_ => {}`（空匹配），用 `_ => ()` 加注释
- [ ] `if/else if/else` 不超过 3 层，超过用提前返回/策略模式/状态模式
- [ ] 不在条件表达式中执行复杂语句，赋值给布尔变量
- [ ] 使用 `if let`/`while let` 简化单模式匹配
- [ ] 循环体内对象创建、连接获取等移至循环体外

## 八、注释规约（强制检查）

- [ ] 所有 `pub` 类型/函数/方法/模块使用 `///` 文档注释
- [ ] 文档注释包含：功能描述、参数、返回值、示例（`# Examples`）、Panics、Errors
- [ ] 方法内单行注释 `//` 在被注释语句上方另起一行
- [ ] 枚举变体必须有注释
- [ ] 代码修改时注释同步修改
- [ ] `TODO`/`FIXME` 注明标记人与时间，及时清理

## 九、错误处理（强制检查）

- [ ] 使用 `Result<T, E>` 和 `Option<T>`，禁止用 panic 替代正常错误处理
- [ ] **库代码禁止 `panic!()`**，返回 `Result` 让调用者决定
- [ ] `unwrap()`/`expect()` 仅在测试、初始化阶段、已前置检查的场景使用
- [ ] 自定义错误类型实现 `std::error::Error`，推荐 `thiserror`
- [ ] 错误信息包含上下文：出错的值、操作类型、相关参数
- [ ] 错误传播链用 `anyhow::Context` 添加上下文

## 十、日志规约（强制检查）

- [ ] 使用 `tracing` 或 `log` + `env_logger`/`log4rs`，禁止 `println!` 输出日志
- [ ] 日志文件至少保存 15 天，安全日志不少于 6 个月
- [ ] 变量使用占位符，禁止字符串拼接
- [ ] `trace`/`debug` 级别日志进行级别判断
- [ ] 错误日志包含案发现场信息和错误堆栈
- [ ] 生产环境禁止 `debug`/`trace` 日志
- [ ] 使用结构化日志（`tracing` 的 span/event）

## 十一、安全规约（强制检查）

- [ ] 用户输入必须有效性验证和边界检查
- [ ] SQL 使用参数绑定（`sqlx` 的 `$1` 占位符），禁止拼接
- [ ] 不可信来源数据使用 serde `deserialize` 并设置限制
- [ ] 用户数据输出 HTML 时 XSS 过滤
- [ ] `unsafe` 代码必须有安全理由注释，不引入内存安全漏洞
- [ ] 敏感数据不硬编码，使用环境变量或密钥管理
- [ ] 表单提交 CSRF 验证
- [ ] 使用 `cargo audit` 检查依赖漏洞，集成 CI

## 十二、数据库规约（强制检查）

- [ ] 使用 `sqlx`/`diesel` 操作数据库，避免原始 SQL 字符串
- [ ] 不使用 `SELECT *`，明确指定字段
- [ ] 使用参数化查询
- [ ] 更新记录同时更新 `update_time`
- [ ] 数据库连接使用连接池，设置合理最大连接数
- [ ] 数据库迁移用 `sqlx-migrate`/`diesel migrations` 管理

## 十三、工程结构（强制检查）

- [ ] 分层：`config/`、`domain/`、`service/`、`repository/`、`api/`、`error.rs`、`utils/`
- [ ] 大型项目使用 Cargo workspace
- [ ] 生产环境禁止 `alpha`/`beta`/`rc` 依赖
- [ ] `Cargo.lock` 提交到版本控制（二进制项目）
- [ ] 同一 workspace 不出现同一依赖不同主版本
- [ ] CI 集成：`cargo fmt --check`、`cargo clippy`、`cargo test`、`cargo audit`

## CR 检查清单（评审时逐项确认）

| # | 类别 | 检查项 | 通过? |
|---|---|---|---|
| 1 | 编译 | `cargo build`/`cargo check` 无错误 | |
| 2 | Clippy | `cargo clippy -- -D warnings` 无警告 | |
| 3 | 所有权 | 无不必要的 clone；借用正确；无悬垂引用 | |
| 4 | 错误处理 | 无 unwrap/expect（测试除外）；错误有上下文 | |
| 5 | unsafe | 有 safety 注释；范围最小化 | |
| 6 | 并发 | 无 static mut；锁顺序一致；channel 有界 | |
| 7 | 安全 | SQL 参数化；输入校验；无硬编码密钥 | |
| 8 | 性能 | 集合预分配；迭代器链；无热路径重复计算 | |
| 9 | 测试 | 核心模块覆盖；assert 断言；无 println | |
| 10 | 日志 | tracing/log；结构化；生产无 debug | |
