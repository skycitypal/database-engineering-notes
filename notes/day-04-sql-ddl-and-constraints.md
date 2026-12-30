<!-- review_status: reviewed; reviewer: master-session -->

# SQL 数据定义与完整性约束：标准 DDL、参照动作与三种删除方式辨析

> 本文以同一组选课数据（`Student / Course / SC`）为主线，梳理 SQL 概述与三级模式的对应、常用数据类型选择、标准 `CREATE TABLE` 中列级与表级约束的写法与命名、五类约束与三类完整性的对应边界、`CHECK` 遇到 `NULL` 的放行规则、`ON DELETE` / `ON UPDATE` 参照动作的结果推演、`ALTER TABLE` 与 `DROP TABLE` 的标准与方言差异，以及 `DELETE` / `TRUNCATE` / `DROP` 的本质区别，最后给出连贯的标准 SQL 示例与 MySQL（InnoDB）实践细节。

## 1. SQL 概述与三级模式对应

SQL 的四个核心特点可以各用一句话概括：

1. **一体化**：数据定义（DDL，如 `CREATE TABLE`）、数据操纵（DML，如 `SELECT` / `INSERT` / `UPDATE` / `DELETE`）、数据控制（DCL，如授权 `GRANT`、收回 `REVOKE`）统一在同一套 SQL 语言中完成。
2. **高度非过程化**：只需声明“要什么”（如筛选条件与目标列），不必指定“按哪条存取路径去存储文件里取”；具体执行计划与存取路径由 DBMS 的查询处理器（含查询优化器）按代价选择。
3. **面向集合**：一条 SQL 操作的对象是一个**元组集合**，一次处理并返回整个结果集合，而不是一次只处理一行记录。
4. **语法简洁、功能强**：核心关键字少且贴近自然语言词汇，但组合起来能表达复杂的集合运算与嵌套逻辑。

两种使用方式：**交互式**（直接在客户端输入 SQL 并立即查看执行结果）与**嵌入式**（将 SQL 嵌入 C、Java 等宿主程序中，标准 SQL 中以 `EXEC SQL` 为标志）。面向集合的 SQL 结果要交给习惯“一次处理一条记录”的宿主程序逐条消费时，需要游标（Cursor）机制衔接（属嵌入式 SQL 专题内容）。

SQL 对象与三级模式的对应关系：

| 三级模式 | 数量口径 | SQL 对应对象 | 定位说明 |
| --- | --- | --- | --- |
| 外模式（子模式/用户模式） | 可有多个 | 视图 `VIEW`（`CREATE VIEW`） | 面向不同用户或应用的局部逻辑视图 |
| 模式（概念模式/逻辑模式） | 全库 1 个整体逻辑结构描述（由一组基本表结构体现） | 基本表 `TABLE`（`CREATE TABLE`） | 基本表是模式逻辑结构的载体 |
| 内模式（存储模式） | 全库 1 个整体存储描述 | 存储文件、索引 `INDEX`（`CREATE INDEX`） | 给表增加索引改变的是内模式的存取路径（存取方法），数据与基本表列结构不变，且查询优化器不一定每次选用该索引；内模式按教材口径仍为 1 个整体描述 |

## 2. 数据类型选择与 CREATE TABLE 骨架

### 2.1 常用数据类型速查

| 类型 | 存储语义 | 最小示例与选型直觉 |
| --- | --- | --- |
| `CHAR(n)` | 定长字符串，不足 `n` 个字符补空格 | `'数据库'`（3 个字符）存入 `CHAR(10)` 占满 10 个字符位；适合定长编码如 `CHAR(4)` |
| `VARCHAR(n)` | 变长字符串，按实际字符长度存储（上限 `n`） | `'数据库'` 存入 `VARCHAR(10)` 按 3 个字符内容存储；适合姓名、课程名 |
| `INT` / `INTEGER` | 整数类型 | 整数编号、计数 |
| `NUMERIC(p,s)` / `DECIMAL(p,s)` | 十进制精确小数，`p` 为总有效位数（精度），`s` 为小数位数（标度） | 学分、成绩、金额优先精确小数而非 `FLOAT` 二进制近似浮点，避免累加舍入误差 |
| `DATE` | 日期（年-月-日） | `'2026-12-29'` |

`NUMERIC(p,s)` 的整数部分最多占 **`p - s`** 位（小数点本身不占位数）：`NUMERIC(3,1)` 最大可存 `99.9`（能装下 `10.0`）；`NUMERIC(2,1)` 最大只能存 `9.9`（装不下 `10.0`）。定义精度时必须给整数部分留够位数。

### 2.2 列级约束 vs 表级约束与命名约束

- **列级约束**：写在“列名 数据类型”之后，适合单条列自身规则，如 `NOT NULL`、`UNIQUE`、`DEFAULT 值`、`CHECK (条件)`、单列 `PRIMARY KEY`。
- **表级约束**：写在所有列定义之后、以逗号分隔，适合跨多列的规则或需要显式命名的约束，如联合主键 `PRIMARY KEY (A, B)`、外键 `FOREIGN KEY (...) REFERENCES ...`、多列 `UNIQUE (A, B)` 与表级 `CHECK`。
- **三条硬性边界**：
  1. **联合主键必须写表级**（或只写一个表级 `PRIMARY KEY` 子句）。`PRIMARY KEY (StudentID, CourseID)` 约束的是两列**组合**不重复；若给两列各写一个列级 `PRIMARY KEY`，等于声明了两个 `PRIMARY KEY` 约束，违反“一张表只能有一个 `PRIMARY KEY` 约束”而报错。
  2. **`NOT NULL` 只能写列级**，不能写成表级 `NOT NULL (列)`。主键列由 `PRIMARY KEY` 自动保证非空，可不重复写 `NOT NULL`（写上亦合法）。
  3. **推荐用 `CONSTRAINT 约束名 ...` 给约束显式命名**：后续删除约束靠名字执行 `ALTER TABLE 表名 DROP CONSTRAINT 约束名`；不命名时由系统生成难以记忆的内部名，维护不便。

### 2.3 标准关键字、中文术语与三类完整性对照

| 中文标准名称 | SQL 标准关键字拼写 | 所属关系完整性类别 | 核心语义与边界 |
| --- | --- | --- | --- |
| 实体完整性（主键约束） | `PRIMARY KEY` | **实体完整性** | 主键各列非空且组合唯一；一表 1 个 `PRIMARY KEY` 约束（可含多列） |
| 参照完整性（外键约束） | `FOREIGN KEY (列) REFERENCES 主表(列)`（注意 `REFERENCES` 末尾有 **S**） | **参照完整性** | 非空外键值须在被参照表中存在，或为合法的 `NULL`；被参照列通常是主表主键（标准 SQL 也允许参照有 `UNIQUE` 的候选列） |
| 非空约束 | `NOT NULL`（两词间有空格，不能写 `NOTNULL`） | 非主键列上归**用户定义完整性**；主键列非空归实体完整性 | 只允许写在列后；一表可有多个列声明 `NOT NULL` |
| 唯一约束 | `UNIQUE` | **用户定义完整性** | 非 `NULL` 值不能重复；对 `NULL` 的处理依 DBMS 而异（如 InnoDB 允许同一 `UNIQUE` 列出现多个 `NULL`），故“唯一且必填”应写 `NOT NULL UNIQUE`；一表可有多个 `UNIQUE` |
| 检查约束 | `CHECK (条件表达式)` | **用户定义完整性** | 条件为 `FALSE` 时拒绝；`TRUE` 或 `UNKNOWN` 时放行 |
| 默认值规则 | `DEFAULT 值` | 服务于用户定义的业务列规则 | 仅在插入时未给该列赋值时填入；显式插入 `NULL` 不补默认值；修改已存在列的 `DEFAULT` 不回头修改老行已有值 |

## 3. 约束组合语义：`CHECK` 与 `NULL`、`DEFAULT` 边界

### 3.1 为什么 `CHECK` 需要配合 `NOT NULL`

在 SQL 标准中，`CHECK` 约束**只在条件表达式计算结果为 `FALSE` 时拒绝该行**，结果为 `TRUE` 或 `UNKNOWN` 都视为通过。由于 `NULL` 表示“未知值”，`NULL BETWEEN 0 AND 100` 的结果既不是 `TRUE` 也不是 `FALSE`，而是 **`UNKNOWN`**。因此只写 `CHECK` 时，`NULL` 会被放行；若业务要求“成绩必填且必须在 0～100 之间”，必须写 `Score ... NOT NULL CHECK (Score BETWEEN 0 AND 100)`。

反之，若业务本身允许“成绩暂未录入（可空）、一旦填写则必须在 0～100 之间”，则**恰恰不能加 `NOT NULL`**，只写 `CHECK (Score BETWEEN 0 AND 100)` 即可——约束条件必须严格对齐业务语义，不能机械地给所有 `CHECK` 都套 `NOT NULL`。

自包含小例：假设新建两张表 `T1(TID INT PRIMARY KEY, Score INT CHECK (Score BETWEEN 0 AND 100))` 与 `T2(TID INT PRIMARY KEY, Score INT NOT NULL CHECK (Score BETWEEN 0 AND 100))`，初始均为空表，分别对 `T1` 和 `T2` **各自按顺序连续执行**下列插入（成功行保留，失败行不改动表数据）：

| 顺序与插入 `(TID, Score)` | `T1` 结果 | `T2` 结果 | 原因与约束归属 |
| --- | --- | --- | --- |
| 第 1 句 `(1, NULL)` | 成功 | 失败（`NOT NULL`） | `T1` 中 `UNKNOWN` 被 `CHECK` 放行且主键只约束 `TID`；`T2` 被非空约束（用户定义完整性）拦截 |
| 第 2 句 `(2, -5)` | 失败（`CHECK`） | 失败（`CHECK`） | 条件结果为 `FALSE`，违反用户定义完整性 |
| 第 3 句 `(3, 100)` | 成功 | 成功 | `BETWEEN 0 AND 100` 含上下端点 |
| 第 4 句 `(4, 0)` | 成功 | 成功 | 下端点合法 |

执行完毕后，`T1` 共 3 行：`(1, NULL)`、`(3, 100)`、`(4, 0)`；`T2` 共 2 行：`(3, 100)`、`(4, 0)`。（注：`BETWEEN` 端点与 `NULL` 的完整三值逻辑运算表属查询条件专题，此处只运用“FALSE 才拦、UNKNOWN 放行”规则。）

### 3.2 `DEFAULT` 的三条边界

假设表 `Demo (ID INT PRIMARY KEY, Tag VARCHAR(20) DEFAULT 'N')` 初始为空：

- `INSERT INTO Demo (ID) VALUES (1);`（未给 `Tag` 赋值）→ 插入 `(1, 'N')`，`DEFAULT` 生效。
- `INSERT INTO Demo VALUES (2, NULL);`（显式给了 `NULL`）→ 若 `Tag` 无 `NOT NULL`，插入的是 `(2, NULL)`，`DEFAULT` **不会**把它替换成 `'N'`；若 `Tag` 另有 `NOT NULL`，则这条插入直接报错失败（用户定义完整性拦截）。
- 对**已存在的列**之后执行 `ALTER TABLE ... ALTER COLUMN ...` 修改默认值，只影响后续新插入的行，不会回头改写表里老行已有的值。（注意区分：若是 `ADD COLUMN` **新加一列**并带 `DEFAULT`，老行在这个新加列上原本没有值，会按新列默认值填充。）

## 4. 参照动作 ON DELETE / ON UPDATE 与 DROP TABLE 防混

### 4.1 四种参照动作与硬前提

参照动作声明在外键尾部：`CONSTRAINT 约束名 FOREIGN KEY (外键列) REFERENCES 主表(被参照列) ON DELETE <动作> ON UPDATE <动作>`。不写时默认采用 `NO ACTION`（拒绝破坏引用的操作）。

| 动作 | 主表 `DELETE` 删行时 | 主表 `UPDATE` 改被引用键值时 | 关键约束条件 |
| --- | --- | --- | --- |
| `RESTRICT` / `NO ACTION`（默认） | 若从表仍有行引用，则**拒绝删除** | 若修改后从表引用悬空，则**拒绝修改** | 标准 SQL 中 `RESTRICT` 立即检查、`NO ACTION` 允许语句结束时统一检查；做题统一记“默认拒绝破坏引用”（MySQL InnoDB 中两者均直接拒绝） |
| `CASCADE` | **连带删除**从表引用该行的所有行 | 将**从表外键值同步更新为新值** | 级联威力大，多层引用时误删主表一行可能连带删除多表数据 |
| `SET NULL` | 从表行保留，外键列置为 **`NULL`** | 从表外键列置为 **`NULL`** | **外键列必须允许 `NULL` 且非本表主键成员**（即外键取 NULL 三前提：参照完整性允许 NULL、非主键成员、未声明 `NOT NULL`） |
| `SET DEFAULT` | 外键列置为该列 `DEFAULT` 值 | 外键列置为该列 `DEFAULT` 值 | `DEFAULT` 值本身必须合法（非 NULL 时必须真实存在于被参照列中） |

**两个容易漏掉的细节**：

1. `RESTRICT` / `NO ACTION` 拒绝的是“会让从表外键悬空的删除”。如果待删的主表行**根本没有被任何从表行引用**，`RESTRICT` **照样允许删除**！
2. 若对主键成员列（如 `SC` 联合主键中的 `StudentID`）声明 `ON DELETE SET NULL`，执行删除时系统要把从表外键改成 `NULL`，会撞上主键非空要求（**实体完整性**），整个 `DELETE` 失败回滚，两张表保持原状。这类“明细依附主表”的关系正确做法通常是 `ON DELETE CASCADE`（删行），而不是置空主键。

### 4.2 两表结果推演（初始数据、动作前提写全）

主表 `Department(DeptID VARCHAR(4) PRIMARY KEY, DeptName VARCHAR(20) NOT NULL)`，从表 `Student(StudentID VARCHAR(10) PRIMARY KEY, StudentName VARCHAR(20) NOT NULL, DeptID VARCHAR(4))`，其中 `DeptID` 引用 `Department(DeptID)` 且**允许为 `NULL`、非主键成员、无 `NOT NULL`**。三个独立环境仅外键的 `ON DELETE` 声明不同（A：不写即默认；B：`ON DELETE CASCADE`；C：`ON DELETE SET NULL`），初始数据相同：

- `Department`：`(D01, 研发部)`、`(D02, 测试部)`
- `Student`：`(S01, 张三, D01)`、`(S02, 李四, D01)`、`(S03, 王五, D02)`

三个环境**各自独立执行** `DELETE FROM Department WHERE DeptID = 'D01';`，最终剩余数据如下：

| 环境 | 执行结果 | `Department` 剩余行 | `Student` 剩余行 |
| --- | --- | --- | --- |
| A（默认 `NO ACTION`） | 失败被拦截 | `(D01, 研发部)`、`(D02, 测试部)` | `(S01, 张三, D01)`、`(S02, 李四, D01)`、`(S03, 王五, D02)`（不变） |
| B（`CASCADE`） | 成功 | `(D02, 测试部)` | `(S03, 王五, D02)`（S01、S02 被连带删除） |
| C（`SET NULL`） | 成功 | `(D02, 测试部)` | `(S01, 张三, NULL)`、`(S02, 李四, NULL)`、`(S03, 王五, D02)`（S01、S02 保留置空） |

`ON UPDATE` 的逻辑完全对应。同样在上述初始数据上（把外键的 `ON DELETE` 保持默认，仅分别声明 `ON UPDATE`），各环境**独立执行** `UPDATE Department SET DeptID = 'D09' WHERE DeptID = 'D01';`（`D09` 事先在 `Department` 中不存在）：

- 默认不写 `ON UPDATE`：修改后 S01、S02 的外键 `D01` 将失去目标 → **被拒绝**，两表保持原样。
- `ON UPDATE CASCADE`：成功。`Department` 变为 `(D09, 研发部)`、`(D02, 测试部)`；`Student` 中 S01、S02 的 `DeptID` **同步变为 `D09`**，S03 仍为 `D02`。
- `ON UPDATE SET NULL`：成功（因 `DeptID` 可空非主键）。`Department` 同上；`Student` 中 S01、S02 的 `DeptID` 变为 `NULL`，S03 仍为 `D02`。

```mermaid
flowchart TD
    A["主表执行 DELETE 删除某一行"] --> B{"从表是否有行引用该主键值"}
    B -->|"否 0 行引用"| OK["允许删除 从表无需变动"]
    B -->|"是 存在引用"| C{"外键声明的 ON DELETE 动作"}
    C -->|"默认 NO ACTION 或 RESTRICT"| R["拒绝删除 两表保持原状"]
    C -->|"CASCADE"| D["删除主表该行 并连带删除从表引用行"]
    C -->|"SET NULL"| E{"外键列是否可空且非主键成员"}
    E -->|"满足前提"| N["删除主表该行 从表外键置为 NULL"]
    E -->|"不满足"| F["置 NULL 撞非空约束 整句失败回滚"]
```

### 4.3 自参照外键与跨表断言边界

- 自参照外键（如 `Employee.ManagerID` 引用本表 `Employee.EmpID`）若开启 `ON DELETE CASCADE`，删除某上级行会**顺着汇报链逐层连带删除下级**（标准 SQL 允许；推演时按层级逐层追踪）。复杂循环引用在不同 DBMS 中有限制（详见第 7 节 MySQL 实践），跨多表复杂全局业务约束在标准 SQL 中由断言 `ASSERTION`（`CREATE ASSERTION`）表达，本文不展开其语法。

### 4.4 ALTER TABLE 标准写法与 DROP TABLE 的 CASCADE

`ALTER TABLE` 常用子句对照（答题默认采用标准 SQL 形式）：

| 操作 | 标准 SQL 写法 | MySQL 常用方言写法（注意区别） | 关键边界 |
| --- | --- | --- | --- |
| 新增列 | `ALTER TABLE t ADD COLUMN col 类型 [约束];`（`COLUMN` 常可省） | 同左 | 给已有数据的表加 `NOT NULL` 新列必须同时给 `DEFAULT` 值，否则老行填不出非空值常被拒绝；新列带 `DEFAULT` 时老行在该新列填默认值 |
| 删除列 | `ALTER TABLE t DROP COLUMN col;` | 同左 | 该列数据一并删除；若列是主键成员或被外键引用，可能因约束依赖被拒 |
| 新增约束 | `ALTER TABLE t ADD CONSTRAINT 约束名 UNIQUE (列);`（或 `PRIMARY KEY` / `FOREIGN KEY ...` / `CHECK ...`） | 基本相同（MySQL 删/加外键见右列） | 加 `UNIQUE` / `CHECK` 前表中已有数据必须满足条件；注意 `NOT NULL` 不能用 `ADD CONSTRAINT 名 NOT NULL` 声明，应使用 `SET NOT NULL` |
| 删除约束 | `ALTER TABLE t DROP CONSTRAINT 约束名;` | **删外键**：`ALTER TABLE t DROP FOREIGN KEY 约束名;`（MySQL 中 `DROP CONSTRAINT` 用于删 `CHECK`） | 标准 SQL 统一靠约束名 `DROP CONSTRAINT` |
| 设置/取消非空 | `ALTER TABLE t ALTER COLUMN col SET NOT NULL;`（取消：`DROP NOT NULL`） | `ALTER TABLE t MODIFY COLUMN col 完整类型 NOT NULL;` | 列中若已有 `NULL`，直接加 `NOT NULL` **失败**；必须先把已有 NULL 清洗/更新为合法非空值再执行。MySQL `MODIFY COLUMN` 必须连列类型完整重写 |
| 修改列类型 | `ALTER TABLE t ALTER COLUMN col SET DATA TYPE 新类型;`（部分教材简写 `ALTER COLUMN col 新类型`） | `ALTER TABLE t MODIFY COLUMN col 新类型 [约束];` | 已有值超出新类型长度或精度范围时修改失败 |

**两个 `CASCADE` 的本质区别（核心防混）**：

- `ON DELETE CASCADE` 是**数据行级**参照动作：删主表一行，把从表引用它的**数据行**一起删掉。
- 标准 SQL 的 `DROP TABLE 表名 CASCADE` 是**对象定义级**的级联：`DROP TABLE` 删除目标表的定义（列、约束、索引）与全部数据；`CASCADE` 连带删除的是**依赖它的约束定义（如其他表指向它的外键约束）或视图定义**，**绝不把子表里的数据行一起删除**（子表还在、子表的行也一行不少，只是那条外键约束定义没了）。`DROP TABLE 表名 RESTRICT` 则在存在依赖对象时拒绝删除。

自包含小例：设 `Student(StudentID VARCHAR(10) PRIMARY KEY, StudentName VARCHAR(50) NOT NULL)` 有行 `('S01', '张三')`；`SC` 定义为 `StudentID VARCHAR(10)`、`CourseID VARCHAR(10)`、联合主键 `pk_sc (StudentID, CourseID)`、外键约束 `fk_sc_stu FOREIGN KEY (StudentID) REFERENCES Student(StudentID)`（默认参照动作），`SC` 初始有行 `('S01', 'C01')`。按标准 SQL 执行 `DROP TABLE Student CASCADE;` 后，`Student` 被删除，`SC` 上的外键约束 `fk_sc_stu` 被连带移除，但 `SC` 表仍存在且仍保留 `('S01', 'C01')` 这一行数据。

## 5. DELETE / TRUNCATE / DROP 本质区别

按教材归类与 MySQL（InnoDB）常用口径横向对比：

| 对比维度 | `DELETE` | `TRUNCATE`（`TRUNCATE TABLE t`） | `DROP`（`DROP TABLE t`） |
| --- | --- | --- | --- |
| 语句类别 | **DML（数据操纵）** | **DDL（数据定义类语句）**（SQL 标准与 MySQL 均归入数据定义/表维护类） | **DDL（数据定义）** |
| 能否带 `WHERE` | **能**（唯一支持按条件删部分行的） | **不能** | **不能** |
| 删完表还在吗 | **在**：表结构、列、约束、索引全保留（即便不带 `WHERE` 删光所有行） | **在**：表骨架保留，数据行清空 | **不在**：表定义与全部数据一起消失 |
| 能否 `ROLLBACK` 回滚（教材与 InnoDB 口径） | **可以**（事务内未 `COMMIT` 且无中间 DDL 时，`ROLLBACK` 可撤销恢复） | **不能像普通 DML 那样直接回滚恢复**（MySQL 中触发**隐式提交**） | **不能像普通 DML 那样直接回滚恢复**（MySQL 隐式提交且表定义已删） |
| 自增计数器与触发器 | MySQL 中 `DELETE` 通常**不重置**自增值；按删除操作触发行级 `DELETE` 触发器 | MySQL 中 `TRUNCATE` 将自增值**重置回起始值**；**不逐行触发** `DELETE` 触发器 | 表结构删除后，其自增计数器与依附的触发器定义一并消失 |
| 与外键约束交互 | 删**从表**行合法；删**主表**被引用行在未级联时被**参照完整性拦截**（整句失败回滚） | 目标表若**正被其他表外键引用**，InnoDB **直接报错拦截** | 目标表若**正被其他表外键引用**，InnoDB **直接报错拦截** |

两条根因解释：

1. **回滚差异来自隐式提交**：MySQL 在执行 `TRUNCATE`、`DROP` 等 DDL 前会先隐式提交当前事务并清掉回滚现场，因此后续 `ROLLBACK` 无法恢复被清数据；`DELETE` 是纯事务性 DML，只要尚未提交即可回滚。
2. **外键拦得住 `TRUNCATE` 和 `DROP`**：`TRUNCATE` 快是因为它不做逐行数据删除维护，但外键约束保护在表定义层面依然生效——“只要还有外键约束定义指向这张表”，哪怕子表当前是空表（0 行），InnoDB 也拒绝 `TRUNCATE` 和 `DROP` 这张父表。

自包含对照推演：在 MySQL InnoDB 中，设 `Student(StudentID INT PRIMARY KEY, StudentName VARCHAR(50) NOT NULL)` 初始有 `(101, '张三')`、`(102, '李四')`、`(103, '王五')`；`SC(StudentID INT, CourseID VARCHAR(10), Score NUMERIC(4,1), CONSTRAINT pk_sc PRIMARY KEY (StudentID, CourseID), CONSTRAINT fk_sc_stu FOREIGN KEY (StudentID) REFERENCES Student(StudentID))`（默认参照动作）初始有 `(101, 'C01', 85)`、`(102, 'C01', 78)`。以下 4 个场景各自独立从上述初始状态出发（除场景 1 内部连续执行两条语句）：

| 场景与语句 | 能否成功及最终状态 | 原因 |
| --- | --- | --- |
| 1. 连续执行 `DELETE FROM Student WHERE StudentID = 103;` 后 `ROLLBACK;`（中间无 `COMMIT`、无 DDL） | `Student` 仍含 101、102、103 三行 | `103` 未被 `SC` 引用，`DELETE` 成功；随后 `ROLLBACK` 将其撤销恢复 |
| 2. `DELETE FROM Student;`（忘写 `WHERE`） | 整句失败，`Student` 原样保留 3 行 | 试图删除被引用的 101、102，违反参照完整性，语句原子回滚（不会只删 103） |
| 3. `TRUNCATE TABLE Student;` | 报错失败，`Student` 数据不变 | `Student` 被 `fk_sc_stu` 外键引用，InnoDB 拒绝清空被引用主表 |
| 4. `DROP TABLE Student;` | 报错失败，`Student` 表仍存在 | 外键约束定义 `fk_sc_stu` 仍指向 `Student`；想成功需先删该外键约束再 DROP 父表，或先 DROP 子表 `SC` 再 DROP `Student` |

## 6. 一套连贯的标准 SQL 示例

下面用同一组 `Student / Course / SC` 贯穿建表、加约束、参照动作推演与约束维护。`SC.Score` 的业务语义为“允许暂未录入（可空），若填写必须在 0～100 之间”；`Course.Credit` 为 `NUMERIC(3,1) NOT NULL` 并要求 `0 < Credit <= 10`。

### 6.1 建表（先主表、后从表；初始均为空表）

```sql
CREATE TABLE Student (
    StudentID   VARCHAR(10) PRIMARY KEY,
    StudentName VARCHAR(50) NOT NULL,
    Major       VARCHAR(50) DEFAULT '未填'
);

CREATE TABLE Course (
    CourseID   VARCHAR(10) NOT NULL,
    CourseName VARCHAR(50) NOT NULL,
    Credit     NUMERIC(3,1) NOT NULL DEFAULT 2.0,
    CONSTRAINT pk_course PRIMARY KEY (CourseID),
    CONSTRAINT uk_course_name UNIQUE (CourseName),
    CONSTRAINT chk_course_credit CHECK (Credit > 0 AND Credit <= 10)
);

CREATE TABLE SC (
    StudentID VARCHAR(10) NOT NULL,
    CourseID  VARCHAR(10) NOT NULL,
    Score     NUMERIC(4,1),
    CONSTRAINT pk_sc PRIMARY KEY (StudentID, CourseID),
    CONSTRAINT fk_sc_student FOREIGN KEY (StudentID)
        REFERENCES Student(StudentID) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT fk_sc_course FOREIGN KEY (CourseID)
        REFERENCES Course(CourseID) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT chk_sc_score CHECK (Score BETWEEN 0 AND 100)
);
```

### 6.2 参照动作推演（基于 6.1 建好的三张表）

给上述表装入初始数据（显式给出完整 `INSERT` 序列，在空表基础上**按顺序连续执行**且均合法）：

```sql
INSERT INTO Student VALUES ('S01', '张三', '计算机');
INSERT INTO Student VALUES ('S02', '李四', '软件工程');
INSERT INTO Course VALUES ('C01', '数据库', 3.0);
INSERT INTO Course VALUES ('C02', '操作系统', 4.0);
INSERT INTO SC VALUES ('S01', 'C01', NULL);   -- S01 已选 C01，成绩暂未出，允许 NULL
INSERT INTO SC VALUES ('S01', 'C02', 88);
INSERT INTO SC VALUES ('S02', 'C01', 91);
```

上面 7 条插入语句执行完毕后（每条插入 1 行，共插入 7 行），三张表初始状态为：`Student` 有 2 行（`S01`、`S02`）；`Course` 有 2 行（`C01`、`C02`）；`SC` 有 **3 行**：`('S01', 'C01', NULL)`、`('S01', 'C02', 88)`、`('S02', 'C01', 91)`（其中 1 行 `Score` 为 `NULL`，其余 2 行分数 88、91 均在 0～100 内）。以下两个动作**各自独立回到上述初始状态执行**：

| 操作 | 是否成功 | 执行后各表数据 |
| --- | --- | --- |
| 删除学生：`DELETE FROM Student WHERE StudentID = 'S01';` | 成功（`fk_sc_student` 声明了 `ON DELETE CASCADE`） | `Student` 只剩 `(S02, '李四', '软件工程')`；`SC` 只剩 `('S02', 'C01', 91)`（S01 的 2 行选课被连带删除）；`Course` 不变 |
| 改课程号：`UPDATE Course SET CourseID = 'C09' WHERE CourseID = 'C01';` | 成功（`fk_sc_course` 声明了 `ON UPDATE CASCADE`；`C09` 原本不存在） | `Course` 中 `C01` 行课程号变为 `C09`（现为 `C09`、`C02`）；`SC` 中两行 `CourseID='C01'` 的选课记录同步变为 `'C09'`；`Student` 不变 |

再验证约束写入（同样独立在上述未删改的初始状态上执行）：

| 插入语句 | 结果 | 约束解释 |
| --- | --- | --- |
| `INSERT INTO SC VALUES ('S02', 'C02', NULL);` | **成功**（`Score` 未加 `NOT NULL`，`NULL` 的 `CHECK` 结果为 `UNKNOWN` 放行；主键组合 `('S02', 'C02')` 未出现） | 业务允许成绩未录入 |
| `INSERT INTO SC VALUES ('S02', 'C02', 105);` | **失败**（`CHECK` 条件 `FALSE`，用户定义完整性拦截） | 成绩超过 100 |
| `INSERT INTO Course VALUES ('C03', '数据库', 3.0);` | **失败**（`uk_course_name` 的 `UNIQUE` 约束拦截，用户定义完整性） | `'数据库'` 已在 `Course` 中（若改插新名称但 `Credit = 15` 也会撞 `chk_course_credit`） |

### 6.3 ALTER 维护约束（基于 6.1 空表定义，假设表中已有合法数据）

- 给 `Student` 加邮箱列并加命名唯一约束（标准 SQL；刚执行 `ADD COLUMN` 后老行在该新列上均为 `NULL`，只要不在加 `UNIQUE` 前填入重复非空值，下面两句连续执行即可成功）：

  ```sql
  ALTER TABLE Student ADD COLUMN Email VARCHAR(50);
  ALTER TABLE Student ADD CONSTRAINT uk_student_email UNIQUE (Email);
  ```

- 给 `Student.Major` 收紧非空约束（`Major` 原本可空但带 `DEFAULT '未填'`；若表中已有 `NULL` 需先清洗为非空值再执行）：

  ```sql
  ALTER TABLE Student ALTER COLUMN Major SET NOT NULL;
  ```

- 删除 `SC` 上的成绩检查约束（标准 SQL 按约束名删除）：

  ```sql
  ALTER TABLE SC DROP CONSTRAINT chk_sc_score;
  ```

## 7. MySQL（InnoDB）实践要点（与标准 SQL 的差异核对）

以下细节依据 MySQL 官方参考手册行为整理，上机验证时注意区分“标准 SQL 写法”和“MySQL 方言/限制”：

1. **`CHECK` 的版本分水岭**：MySQL **8.0.16 起**才强制检查 `CHECK` 约束；8.0.16 之前的版本解析 `CHECK` 子句但忽略执行。即使 8.0.16+ 强制 `CHECK`，它依然遵循标准语义——只在表达式为 `FALSE` 时拒绝，`NULL` 导致的 `UNKNOWN` 仍会放行，因此必填列仍需 `NOT NULL` 配合。
2. **列级裸 `REFERENCES` 在 MySQL 8.0 会被忽略（极易踩坑）**：标准 SQL 允许把单列外键简写为 `CourseID VARCHAR(10) REFERENCES Course(CourseID)`，但在 **MySQL 8.0（含 InnoDB）**中，列定义里的内联 `REFERENCES` 会被解析器接受后**直接忽略，不创建外键约束**（写在其后的 `ON DELETE`/`ON UPDATE` 也一并忽略）；MySQL 8.0 必须写成独立的 `FOREIGN KEY (CourseID) REFERENCES Course(CourseID)` 子句才真正建立外键（据 MySQL 官方《What Is New in MySQL 9.0》，自 **MySQL 9.0** 起才改为支持并强制内联外键 `REFERENCES` 声明）。因此无论标准作答还是跨版本上机建表，外键统一写表级 `FOREIGN KEY` 子句最稳妥。
3. **存储引擎与外键基本限制**：只有 **InnoDB** 等支持外键的引擎真正强制外键（MyISAM 解析但忽略外键声明）。InnoDB 要求外键列与被参照列类型兼容（定长数值类型的精度、标度与正负号属性一致；字符串长度可不同但字符集与排序规则须一致），且外键列与被参照列上都需有合适索引以加速检查（从表外键列若没有合适索引会自动创建）。被参照列按标准应为 `PRIMARY KEY` 或 `UNIQUE` 非空候选键（部分 MySQL/InnoDB 版本允许引用非唯一索引属于标准之外的扩展且已被标记弃用，不建议依赖）。
4. **`SET DEFAULT` 不受 InnoDB 支持**：MySQL 解析器识别 `SET DEFAULT` 关键字，但 InnoDB 会**拒绝**创建含 `ON DELETE SET DEFAULT` 或 `ON UPDATE SET DEFAULT` 的外键表定义；上机只需实测默认拒绝、`CASCADE`、`SET NULL` 三种动作。
5. **自参照级联在 MySQL 中的具体规则**：InnoDB **支持**自参照 `ON DELETE CASCADE` 和自参照 `ON DELETE SET NULL`（级联嵌套深度上限 15 层）；但因防无限循环机制，**不支持**自参照 `ON UPDATE CASCADE` 和自参照 `ON UPDATE SET NULL`（递归改回同一张表时按 `RESTRICT` 处理）。
6. **`ALTER TABLE` 与 `DROP` 方言差异**：
   - 删外键在 MySQL 写 `ALTER TABLE 子表 DROP FOREIGN KEY 约束名`（标准 SQL 是 `DROP CONSTRAINT`）；MySQL 的 `DROP CONSTRAINT` 用于删 `CHECK` 约束。
   - 修改列类型/非空在 MySQL 常用 `ALTER TABLE t MODIFY COLUMN col 完整类型 [约束]`，必须重写完整类型；只改非空也可写 `MODIFY COLUMN col 原类型 NOT NULL`。
   - `DROP TABLE t` 后的 `RESTRICT` 或 `CASCADE` 关键字在 MySQL 中**被解析但忽略**，不会像标准 SQL 那样级联删除子表外键定义。InnoDB 只要发现还有外键约束指向 `t`（哪怕子表为空表）就拒绝 DROP；需先执行 `ALTER TABLE 子表 DROP FOREIGN KEY 约束名`（或先 `DROP TABLE 子表`）再删父表。
7. **事务回滚与自增计数器**：`DELETE` 在 InnoDB 事务内可通过 `ROLLBACK` 撤销；`TRUNCATE`、`DROP` 及其他 DDL 会触发**隐式提交**而不能像 DML 那样回滚。`TRUNCATE` 会把 `AUTO_INCREMENT` 重置回列定义的**起始值**（例如自增从 101 开始时重置为 101，而非固定为 1），`DELETE` 通常保持当前自增计数器不重置；`TRUNCATE` 也不逐行触发 `DELETE` 触发器。

## 8. 小结

1. `CREATE TABLE` 中联合主键、外键、跨列规则放表级，`NOT NULL` 只能放列后；用 `CONSTRAINT` 显式命名是日后 `ALTER TABLE ... DROP CONSTRAINT` 维护的前提。中文三类完整性对应牢记：主键归实体完整性、外键归参照完整性、非主键 `NOT NULL`/`UNIQUE`/`CHECK` 归用户定义完整性。
2. `CHECK` 只拦 `FALSE` 而放行 `UNKNOWN`，所以“必填且合法”要 `NOT NULL + CHECK` 双保险，“可空但填了须合法”则只写 `CHECK`；`DEFAULT` 只管未赋值情形，不替换显式 `NULL`。
3. 参照动作中 `CASCADE` 同步处理从表行或外键值，`SET NULL` 要求外键可空且非主键成员；`DROP TABLE ... CASCADE` 删的是依赖约束/视图定义而非子表数据行。`DELETE`（DML、可 `WHERE`、可回滚）、`TRUNCATE`（DDL 类、清行留骨架、不可 `WHERE`、InnoDB 重置自增且不可直接回滚）、`DROP`（DDL、删整表定义）三者都受外键约束保护。
