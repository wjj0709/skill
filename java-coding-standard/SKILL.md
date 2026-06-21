---
name: java-coding-standard
description: Java 编码与 CR 阶段强制遵循的编码规范。基于《阿里巴巴Java开发手册（华山版）》，在编写或审查 Java 代码时必须逐条检查本规则。适用于编码阶段（写代码）和 CR 阶段（代码评审）。
metadata:
  type: coding-standard
  language: java
---

# Java 编码与 CR 规范

> 基于《阿里巴巴Java开发手册（华山版）》，编码和 CR 阶段**必须**逐条遵守以下规则。

---

## 触发时机

- 编写 / 修改 Java 代码时
- 对 Java 代码进行 Code Review 时
- 在 spec-driven-delivery 流水线的 ④ 编码 和 ⑤ CR 阶段涉及 Java 代码时

---

## 一、命名规约（强制检查）

- [ ] 命名不以 `_` 或 `$` 开头或结尾
- [ ] 不使用拼音与英文混合命名，不使用中文命名
- [ ] 类名 `UpperCamelCase`（例外：DO/BO/DTO/VO/AO/PO/UID）
- [ ] 方法名、参数名、成员变量、局部变量 `lowerCamelCase`
- [ ] 常量全大写，下划线分隔，语义完整（如 `MAX_STOCK_COUNT`）
- [ ] 抽象类 `Abstract`/`Base` 开头；异常类 `Exception` 结尾；测试类 `Test` 结尾
- [ ] 数组类型与中括号紧挨：`int[] arrayDemo`，非 `String args[]`
- [ ] **POJO 布尔变量不加 `is` 前缀**（防止序列化错误）
- [ ] 包名全小写，点分隔符间仅一个单词，单数形式
- [ ] 子父类成员变量、不同代码块局部变量不重名
- [ ] 杜绝不规范缩写（`AbsClass`、`condi` 等）
- [ ] Service/DAO 实现类以 `Impl` 后缀命名
- [ ] 枚举类名带 `Enum` 后缀，成员全大写下划线分隔

## 二、常量规约（强制检查）

- [ ] 不允许魔法值直接出现在代码中
- [ ] `long`/`Long` 赋值使用大写 `L`，禁止小写 `l`
- [ ] 常量按功能归类，不使用一个大类维护所有常量
- [ ] 固定范围值使用 `enum` 定义

## 三、代码格式（强制检查）

- [ ] 大括号格式：空 `{}`；非空时左括号不换行、后换行、右括号前换行
- [ ] 小括号与字符间无空格；大括号前有空格
- [ ] `if/for/while/switch/do` 与括号间有空格
- [ ] 运算符左右有空格
- [ ] 4 空格缩进，禁止 tab
- [ ] `//` 与注释内容间有且仅一个空格
- [ ] 强制类型转换右括号与值之间无空格
- [ ] 单行不超过 120 字符，换行时点号与下文一起换行
- [ ] 方法参数逗号后有空格
- [ ] 文件编码 UTF-8，换行符 Unix（LF）
- [ ] 单个方法不超过 80 行

## 四、OOP 规约（强制检查）

- [ ] 不用对象引用访问静态成员，直接用类名
- [ ] 覆写方法必须加 `@Override`
- [ ] 可变参数类型相同且含义相同，放在参数列表最后
- [ ] 外部依赖接口不允许修改方法签名，过时接口加 `@Deprecated`
- [ ] 不使用过时类或方法
- [ ] **`equals` 调用者不为 null**：`"test".equals(obj)` 或使用 `Objects.equals()`
- [ ] **Integer 比较全部使用 `equals`**（`-128~127` 之外的 `==` 会出错）
- [ ] **浮点数不能用 `==` 或 `equals` 比较**，使用误差范围或 `BigDecimal`
- [ ] DO 属性类型与数据库字段类型匹配（`bigint` → `Long`）
- [ ] **禁止 `BigDecimal(double)` 构造**，使用 `BigDecimal("0.1")` 或 `BigDecimal.valueOf()`
- [ ] POJO 属性必须使用包装类型；RPC 参数/返回值必须使用包装类型
- [ ] POJO 不设定属性默认值
- [ ] 序列化类新增属性不修改 `serialVersionUID`
- [ ] 构造方法禁止加入业务逻辑
- [ ] POJO 必须写 `toString`
- [ ] 禁止同时存在 `isXxx()` 和 `getXxx()`
- [ ] 循环体内字符串连接使用 `StringBuilder.append()`
- [ ] 类成员方法访问控制从严（`private` 优先）

## 五、集合规约（强制检查）

- [ ] 覆写 `equals` 必须覆写 `hashCode`
- [ ] `ArrayList.subList()` 不可强转 `ArrayList`
- [ ] `keySet()`/`values()`/`entrySet()` 返回集合不可添加元素
- [ ] `Collections.emptyList()` 等不可变集合不可修改
- [ ] `subList` 场景下原集合增删会导致 `ConcurrentModificationException`
- [ ] `toArray()` 传入 `new T[0]`
- [ ] `addAll()` 对输入集合做 NPE 判断
- [ ] `Arrays.asList()` 结果不可修改
- [ ] `<? extends T>` 不能 `add`；`<? super T>` 不能 `get`
- [ ] **禁止在 foreach 循环中 remove/add**，使用 `Iterator.remove()`
- [ ] `Comparator` 满足三条件：反对称、传递性、相等一致
- [ ] `HashMap` 初始化指定容量：`(元素数 / 0.75) + 1`
- [ ] 遍历 Map 使用 `entrySet`（JDK8 用 `forEach`）
- [ ] 注意 `ConcurrentHashMap` 不允许 null key/value

## 六、并发规约（强制检查）

- [ ] 单例对象保证线程安全
- [ ] 线程/线程池指定有意义的名称
- [ ] 线程通过线程池提供，不自行创建
- [ ] **禁止 `Executors` 创建线程池**，使用 `ThreadPoolExecutor`（防止 OOM）
- [ ] `SimpleDateFormat` 线程不安全，使用 `ThreadLocal` 或 JDK8 时间类
- [ ] **自定义 ThreadLocal 必须 `remove()`**（尤其线程池场景）
- [ ] 加锁代码块尽量小，避免锁内调用 RPC
- [ ] 多资源加锁保持一致顺序（防死锁）
- [ ] `lock()` 在 `try` 块之外，`lock()` 与 `try` 之间无异常方法调用
- [ ] `tryLock()` 先判断是否持有锁再进入业务
- [ ] 并发修改同一记录必须加锁（乐观锁/悲观锁）
- [ ] 定时任务使用 `ScheduledExecutorService`，不用 `Timer`
- [ ] 资金相关使用悲观锁

## 七、控制语句（强制检查）

- [ ] `switch` 每个 `case` 有 `break/return/continue`，必须包含 `default`
- [ ] `switch` 变量为 String 外部参数时先判 null
- [ ] `if/else/for/while/do` 必须使用大括号
- [ ] 高并发避免用"等于"判断中断，使用区间判断
- [ ] `if-else` 不超过 3 层，超过用卫语句/策略模式/状态模式
- [ ] 不在条件判断中执行复杂语句，赋值给布尔变量
- [ ] 不在表达式中插入赋值语句

## 八、注释规约（强制检查）

- [ ] 类、属性、方法注释使用 Javadoc `/** */`
- [ ] 抽象方法必须有 Javadoc（说明做什么、参数、返回值、异常）
- [ ] 类必须有创建者和创建日期
- [ ] 方法内单行注释 `//` 在被注释语句上方另起一行
- [ ] 枚举成员必须有注释

## 九、异常处理（强制检查）

- [ ] 可预检查的 `RuntimeException` 不用 `catch`（如 NPE、IndexOutOfBounds）
- [ ] 异常不用做流程控制
- [ ] `catch` 区分稳定/非稳定代码，非稳定代码区分异常类型
- [ ] **捕获异常必须处理**，不能空 `catch`
- [ ] `try` 在事务中，`catch` 后必须手动回滚
- [ ] `finally` 必须关闭资源/流（JDK7+ 用 try-with-resources）
- [ ] **禁止 `finally` 中 `return`**
- [ ] 调用 RPC/二方包/反射方法，用 `Throwable` 捕获
- [ ] 防止 NPE 是程序员基本修养（6 种 NPE 场景必须处理）

## 十、日志规约（强制检查）

- [ ] 使用 SLF4J API（`Logger`/`LoggerFactory`），不直接用 Log4j/Logback
- [ ] 日志文件至少保存 15 天，安全日志不少于 6 个月
- [ ] 日志字符串拼接使用占位符 `{}`
- [ ] `trace/debug/info` 级别输出前判断日志级别开关
- [ ] `additivity=false` 避免重复打印
- [ ] 异常日志包含案发现场信息和堆栈信息
- [ ] 生产环境禁止 `debug` 日志

## 十一、安全规约（强制检查）

- [ ] 用户页面/功能必须权限校验（水平权限）
- [ ] 敏感数据必须脱敏展示
- [ ] **SQL 参数使用参数绑定，禁止字符串拼接 SQL**
- [ ] 用户传入参数必须有效性验证（防 page size 过大、SQL 注入、XSS、反序列化、ReDoS）
- [ ] 输出 HTML 的用户数据必须安全过滤/转义
- [ ] 表单/AJAX 必须 CSRF 验证
- [ ] 短信/邮件/电话/下单/支付必须防重放（数量限制/疲劳度/验证码）

## 十二、MySQL 规约（强制检查）

- [ ] 是否字段 `is_xxx`，`unsigned tinyint`（1 是 0 否）
- [ ] 表名、字段名小写字母或数字
- [ ] 表名单数，不用复数
- [ ] 禁用保留字
- [ ] 索引命名：`pk_`、`uk_`、`idx_`
- [ ] 小数类型用 `decimal`，禁止 `float`/`double`
- [ ] 等长字符串用 `char`；变长用 `varchar`（≤5000）
- [ ] 表必备 `id`、`create_time`、`update_time`
- [ ] 业务唯一字段必须建唯一索引
- [ ] 超过三表禁止 join
- [ ] varchar 索引必须指定长度
- [ ] 页面搜索禁止左模糊/全模糊
- [ ] `count(*)` 而非 `count(列名)` / `count(常量)`
- [ ] `sum()` 注意 NPE：`IFNULL(SUM(col), 0)`
- [ ] 使用 `ISNULL()` 判断 NULL
- [ ] 分页 count=0 直接返回
- [ ] 禁止外键与级联
- [ ] 禁止存储过程
- [ ] 数据订正先 `select` 确认
- [ ] `in` 集合元素控制在 1000 以内
- [ ] 查询不使用 `SELECT *`
- [ ] sql.xml 参数用 `#{}`，禁止 `${}`
- [ ] 更新记录同时更新 `gmt_modified`

## 十三、单元测试（强制检查）

- [ ] 遵守 AIR 原则（自动化、独立性、可重复）
- [ ] 全自动执行，禁止 `System.out` 验证，使用 `assert`
- [ ] 测试用例间不互相调用、不依赖顺序
- [ ] 不受外界环境影响（用 Mock/DI）
- [ ] 测试粒度至多类级别，一般方法级别
- [ ] 测试代码在 `src/test/java`
- [ ] 目标：语句覆盖率 70%；核心模块 100%

## CR 检查清单（评审时逐项确认）

| # | 类别 | 检查项 | 通过? |
|---|---|---|---|
| 1 | 编译 | 无编译异常、构建通过 | |
| 2 | NPE | 所有可能为空的引用已防护 | |
| 3 | 内存/资源 | 无内存溢出；资源已释放；集合有界 | |
| 4 | 安全 | SQL 注入/XSS/CSRF/参数校验已防护 | |
| 5 | 并发 | 共享状态有保护，无死锁/data race | |
| 6 | 异常处理 | 异常正确捕获处理，不静默吞掉 | |
| 7 | 命名 | 符合命名规约 | |
| 8 | 集合 | foreach 无 remove/add；Comparator 正确；初始容量合理 | |
| 9 | 日志 | SLF4J；占位符；级别判断；异常信息完整 | |
| 10 | 逻辑 | 边界条件、空集合、异常分支覆盖 | |
