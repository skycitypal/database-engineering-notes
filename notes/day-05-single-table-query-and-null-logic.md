<!-- review_status: reviewed; reviewer: master-session -->
# SQL 单表查询与 NULL 三值逻辑：从 CHECK 到 WHERE 的条件过滤本质

单表查询的真正难点不在 `select ... from ...` 骨架，而在“条件表达式到底把哪些行判成了真”。一旦表里存在 `NULL`（未知值），SQL 的条件结果就从二值（`TRUE` / `FALSE`）扩展为**三值逻辑**（`TRUE` / `FALSE` / `UNKNOWN`）。理解三值逻辑最关键的一把钥匙，是看清同一个条件放在 `CHECK` 约束里和放在 `WHERE` 子句里时，对 `UNKNOWN` 的处理恰好相反。

## 1. 统一示例环境：表结构、约束与初始数据

下文所有示例 SQL 统一使用小写关键字与首字母大写驼峰标识符。SQL 关键字大小写不敏感，`select` 与 `SELECT` 完全等价；本文所有查询除非特别说明，**均各自独立地在下面这组初始表上执行**，互不改变初始数据。

主线三张表及约束（建表顺序须保证被参照表先建）：

```sql
create table Student (
    StudentID varchar(10) primary key,
    StudentName varchar(50) not null,
    Major varchar(50),
    Age int
);

create table Course (
    CourseID varchar(10) primary key,
    CourseName varchar(50) not null,
    Credit numeric(3,1) not null,
    constraint chk_course_credit check (Credit > 0 and Credit <= 10)
);

create table SC (
    StudentID varchar(10) not null,
    CourseID varchar(10) not null,
    Score int,
    constraint pk_sc primary key (StudentID, CourseID),
    constraint fk_sc_student foreign key (StudentID) references Student(StudentID),
    constraint fk_sc_course foreign key (CourseID) references Course(CourseID)
);
```

各列可空性与键约束：

| 表 | 列与类型 | 可空性 | 约束说明 |
| --- | --- | --- | --- |
| `Student` | `StudentID varchar(10)` | 非空 | 主键 |
| `Student` | `StudentName varchar(50)` | 非空 | — |
| `Student` | `Major varchar(50)` | 可空（初始数据非 NULL） | — |
| `Student` | `Age int` | 可空 | — |
| `Course` | `CourseID varchar(10)` | 非空 | 主键 |
| `Course` | `CourseName varchar(50)` | 非空 | — |
| `Course` | `Credit numeric(3,1)` | 非空 | `check (Credit > 0 and Credit <= 10)` |
| `SC` | `StudentID varchar(10)` | 非空 | 联合主键成员；外键引用 `Student(StudentID)` |
| `SC` | `CourseID varchar(10)` | 非空 | 联合主键成员；外键引用 `Course(CourseID)` |
| `SC` | `Score int` | 可空（`NULL` 表示成绩暂未录入） | 未声明 `Score` 的 `check` 约束，便于演示分数边界 |

完整初始数据（可直接执行以下插入语句复现）：

```sql
insert into Student (StudentID, StudentName, Major, Age) values
('S01', '张', '计算机', 20),
('S02', '张三', '计算机', null),
('S03', '张三丰', '数学', 20),
('S04', '李四', '计算机', 20),
('S05', '王五', '数学', null);

insert into Course (CourseID, CourseName, Credit) values
('C01', '数据库原理', 4.0),
('C02', '高级数据库', 3.0),
('C03', '数据科学导论', 3.0),
('C04', '大数据技术', 5.0);

insert into SC (StudentID, CourseID, Score) values
('S01', 'C01', 60),
('S02', 'C01', 59),
('S03', 'C01', 100),
('S04', 'C01', 101),
('S05', 'C01', null),
('S01', 'C02', null),
('S02', 'C03', 92);
```

初始表 `Student`（5 行）：

| StudentID | StudentName | Major | Age |
| --- | --- | --- | --- |
| S01 | 张 | 计算机 | 20 |
| S02 | 张三 | 计算机 | NULL |
| S03 | 张三丰 | 数学 | 20 |
| S04 | 李四 | 计算机 | 20 |
| S05 | 王五 | 数学 | NULL |

初始表 `Course`（4 行）：

| CourseID | CourseName | Credit |
| --- | --- | --- |
| C01 | 数据库原理 | 4.0 |
| C02 | 高级数据库 | 3.0 |
| C03 | 数据科学导论 | 3.0 |
| C04 | 大数据技术 | 5.0 |

初始表 `SC`（7 行）：

| StudentID | CourseID | Score |
| --- | --- | --- |
| S01 | C01 | 60 |
| S02 | C01 | 59 |
| S03 | C01 | 100 |
| S04 | C01 | 101 |
| S05 | C01 | NULL |
| S01 | C02 | NULL |
| S02 | C03 | 92 |

## 2. DML 微热身：增、改、删三条底线

`insert`、`update`、`delete` 属于 DML（数据操纵语言），改变的是表里的行数据；`create`、`alter`、`drop` 属于 DDL（数据定义语言），改变的是表结构定义。

| 操作 | 标准写法示例 | 必须注意的边界 |
| --- | --- | --- |
| 插入行 | `insert into Student (StudentID, StudentName, Major, Age) values ('S06', '周八', '物理', 20);` | 列清单与值清单按位置一一对应；省略列清单时须按建表顺序给全部列值（如 `insert into Student values ('S06', '周八', '物理', 20);`）；仍受主键唯一、非空、外键与 `check` 约束检查 |
| 更新行 | `update Student set Major = '数据科学', Age = 21 where StudentID = 'S01';` | 多列赋值共用**一个** `set`，赋值表达式之间用**逗号**分隔；**漏写 `where` 会把全表每一行都更新**（包括把原来的 `NULL` 覆盖掉） |
| 删除行 | `delete from SC where StudentID = 'S03' and CourseID = 'C01';` | 只删满足条件的行，表骨架保留；漏写 `where` 删除全部行；在事务内未提交前可用 `rollback` 撤销；主表被从表引用的行受外键与参照动作保护 |

顺带对比三种删除操作：`delete` 删行留表且事务内可回滚；`truncate` 清空表数据并重置自增起始值（如从 101 起自增的列，`truncate` 后重新从 101 开始），在 MySQL 中执行会隐式提交；`drop table` 直接删除表定义、约束定义与数据。以上三句 `insert` / `update` / `delete` 示例若各自独立在初始表执行，`delete` 会删掉 `(S03, C01, 100)` 这一行，使 `SC` 剩 6 行。

## 3. SELECT 骨架：书写顺序、逻辑处理顺序与列别名

单表查询的书写骨架为：

`select [distinct] 选择列或表达式列表 from 表名 [where 行筛选条件] [order by 排序列1 [asc|desc], 排序列2 [asc|desc]];`

这里的方括号 `[ ]` 只是说明“可选部分”的语法记号，实际编写 SQL 时**不要输入方括号**。排序默认升序（`asc` 可省略），降序显式写 `desc`。

理解查询结果要看**逻辑处理顺序**，而不是书写顺序：

| 逻辑阶段（先后顺序） | 处理动作 | 此时可用的名称 |
| --- | --- | --- |
| 1. `from` | 确定数据来源表 | 原表的列名 |
| 2. `where` | 逐行计算筛选条件，只保留结果为 `TRUE` 的行 | 原表列名与表达式；**尚无 `select` 新起的列别名** |
| 3. `select` | 计算选择列表中的表达式、投影列、起列别名、执行 `distinct` 去重 | 定义出新的列别名 |
| 4. `order by` | 对投影后的结果集排序输出 | 可以使用 `select` 中定义的列别名 |

因此在标准 SQL 中，`where` 不能直接引用刚在 `select` 里起的别名：

```sql
-- 错误示范：标准 SQL 不允许，MySQL 也会报 Unknown column 'DoubleScore' in 'where clause'
select StudentID, CourseID, Score * 2 as DoubleScore from SC where DoubleScore > 60;
```

正确写法是在 `where` 中写原表达式，在 `order by` 中使用别名：

```sql
select StudentID, CourseID, Score * 2 as DoubleScore from SC where Score * 2 > 60 order by DoubleScore desc;
```

独立在初始 7 行 `SC` 上执行，返回 5 行（两行 `Score` 为 `NULL` 的记录因 `Score * 2` 得 `NULL`、比较得 `UNKNOWN` 被滤掉）：

| StudentID | CourseID | DoubleScore |
| --- | --- | --- |
| S04 | C01 | 202 |
| S03 | C01 | 200 |
| S02 | C03 | 184 |
| S01 | C01 | 120 |
| S02 | C01 | 118 |

## 4. 单表查询核心子句与边界条件

### 4.1 多列 `order by`：第一排序键优先，同值才看第二键

```sql
select StudentID, CourseID, Score from SC where Score is not null order by CourseID asc, Score desc;
```

先用 `where Score is not null` 排除两行 `NULL` 成绩，再排序。第一排序键 `CourseID` 已经分出先后的行，不会再被第二排序键改变位置：

| 输出顺序 | StudentID | CourseID | Score |
| --- | --- | --- | --- |
| 1 | S04 | C01 | 101 |
| 2 | S03 | C01 | 100 |
| 3 | S01 | C01 | 60 |
| 4 | S02 | C01 | 59 |
| 5 | S02 | C03 | 92 |

第 5 行的 `92` 虽然高于第 4 行的 `59`，但因为 `CourseID` 为 `'C03'`（排在 `'C01'` 之后），只能排在全部 `'C01'` 记录之后。

### 4.2 `distinct`：按选中列的整体组合去重

`distinct` 写在 `select` 后，作用于本次选出的**整组列组合**，而不是只针对第一列。

查询 A（只选专业）：

```sql
select distinct Major from Student;
```

返回 **2 行**：`计算机`、`数学`。

查询 B（选专业与年龄两列组合）：

```sql
select distinct Major, Age from Student;
```

返回 **4 行**：

| Major | Age | 合并来源 |
| --- | --- | --- |
| 计算机 | 20 | 原 `S01` 与 `S04` 两行这两列值完全相同，合并为 1 行 |
| 计算机 | NULL | 原 `S02`（`Age` 不同，不与上面合并） |
| 数学 | 20 | 原 `S03` |
| 数学 | NULL | 原 `S05` |

### 4.3 运算符优先级：`not > and > or` 与圆括号

条件表达式默认优先级从高到低：

| 优先级（高 → 低） | 运算类别 | 包含运算与谓词 |
| --- | --- | --- |
| 1（圆括号之外最高） | 算术运算 | `+`、`-`、`*`、`/` |
| 2 | 比较运算与谓词 | `=`、`<>`、`!=`、`<`、`<=`、`>`、`>=`、`between`、`like`、`in`、`is null` |
| 3 | 逻辑非 | `not` |
| 4 | 逻辑与 | `and` |
| 5（最低） | 逻辑或 | `or` |

圆括号 `( )` 总是优先计算，可用来显式改变分组。比较两条独立执行的查询：

```sql
select StudentID, StudentName, Major, Age from Student where Age = 20 or Age = 22 and Major = '计算机';
```

```sql
select StudentID, StudentName, Major, Age from Student where (Age = 20 or Age = 22) and Major = '计算机';
```

逐行真值对照（`where` 只保留 `TRUE`）：

| StudentID | Major / Age | 查询 1（`and` 先算）条件结果 | 查询 1 去向 | 查询 2（括号先算）条件结果 | 查询 2 去向 |
| --- | --- | --- | --- | --- | --- |
| S01 | 计算机 / 20 | `TRUE` | 保留 | `TRUE` | 保留 |
| S02 | 计算机 / NULL | `UNKNOWN` | 滤掉 | `UNKNOWN` | 滤掉 |
| S03 | 数学 / 20 | `TRUE` | **保留** | `FALSE` | **滤掉** |
| S04 | 计算机 / 20 | `TRUE` | 保留 | `TRUE` | 保留 |
| S05 | 数学 / NULL | `UNKNOWN` | 滤掉 | `FALSE` | 滤掉 |

查询 1 返回 `S01、S03、S04` 三行（等价于 `Age = 20 or (Age = 22 and Major = '计算机')`，所以 20 岁的数学专业学生 `S03` 也进来了）；查询 2 只返回 `S01、S04` 两行。实用书写习惯：**多条件 `where` 先摆好圆括号骨架和 `and` / `or` 的位置，再往括号里填具体条件**。

### 4.4 `between`：闭区间，含两端点

`x between a and b` 等价于 `x >= a and x <= b`，包含两个端点；`x not between a and b` 等价于 `x < a or x > b`，同样不含端点。

```sql
select StudentID, Score from SC where CourseID = 'C01' and Score between 60 and 100;
```

独立执行返回 **2 行**：`(S01, 60)`、`(S03, 100)`（`60` 与 `100` 两个端点都包含）。

```sql
select StudentID, Score from SC where CourseID = 'C01' and Score not between 60 and 100;
```

独立执行返回 **2 行**：`(S02, 59)`、`(S04, 101)`。两条查询中 `Score` 为 `NULL` 的行都得到 `UNKNOWN`，被 `where` 滤掉。

### 4.5 `like` 通配符：`%` 与 `_`

- `%`：匹配**任意长度（0 个字符也可以）**的任意字符串。
- `_`（单个下划线）：匹配**恰好 1 个**任意字符（按字符计，不是按字节计）。

在 `Student` 姓名上的对照：

| 查询条件 | 匹配行（`StudentID` 与 `StudentName`） | 原因 |
| --- | --- | --- |
| `StudentName like '张%'` | `S01（张）`、`S02（张三）`、`S03（张三丰）` 共 3 行 | `'张'` 后剩 0 个字符，`%` 可匹配 0 个字符，故单名“张”也匹配 |
| `StudentName like '张_'` | 仅 `S02（张三）` 1 行 | `_` 必须恰好吃掉 1 个字符：`'张'` 后面没字不够吃，`'张三丰'` 剩 2 个字吃不完 |

对应 SQL 分别为：

```sql
select StudentID, StudentName from Student where StudentName like '张%';
select StudentID, StudentName from Student where StudentName like '张_';
```

课程名上的位置计数例子——`__数据%` 要求第 1、2 个位置为任意字符，**第 3、4 个位置固定是“数”“据”**：

```sql
select CourseID, CourseName from Course where CourseName like '%数据库%';
-- 返回 C01（数据库原理）、C02（高级数据库）

select CourseID, CourseName from Course where CourseName like '__数据%';
-- 只返回 C02（高级数据库）
```

逐位置对齐检查：

| 模式 / 课程名 | 位置 1 | 位置 2 | 位置 3 | 位置 4 | 位置 5 起 | 匹配 `__数据%` |
| --- | --- | --- | --- | --- | --- | --- |
| 模式 `__数据%` | `_` | `_` | 数 | 据 | `%` | — |
| `C01` 数据库原理 | 数 | 据 | 库 | 原 | 理 | 否（位置 3 是“库”） |
| `C02` 高级数据库 | 高 | 级 | 数 | 据 | 库 | **是** |
| `C03` 数据科学导论 | 数 | 据 | 科 | 学 | 导论 | 否（“数据”占位置 1～2，位置 3 是“科”） |
| `C04` 大数据技术 | 大 | 数 | 据 | 技 | 术 | 否（“数据”落在位置 2～3，位置 3 是“据”） |

若需匹配字面量 `%` 或 `_` 本身，使用 `escape` 声明转义字符（例如 `like '%#_%' escape '#'` 匹配包含普通下划线字符的字符串）。

### 4.6 `in` 与 `not in` 常量列表

对纯常量列表，`in` 等价于一串 `or`；对非 `NULL` 的列值，`not in` 等价于一串 `and`（排除条件）：

```sql
select StudentID, Major from Student where Major in ('计算机', '物理');
-- 等价于 Major = '计算机' or Major = '物理'，返回 S01、S02、S04 共 3 行

select StudentID, Major from Student where Major not in ('计算机', '物理');
-- 本表 Major 均非 NULL，等价于 Major <> '计算机' and Major <> '物理'，返回 S03、S05 共 2 行
```

边界说明：常量列表场景之外的 `not in` 若用于子查询，一旦子查询结果含 `NULL` 会引入 `UNKNOWN` 导致结果异常，属于子查询专题需专门处理的问题。

## 5. NULL 三值逻辑（核心）

### 5.1 `CHECK` 与 `WHERE` 的根本分歧：谁拦截 `UNKNOWN`

条件表达式在 `NULL` 参与普通比较时会产生第三种结果 `UNKNOWN`（非真非假、尚未确定）。SQL 对 `TRUE / FALSE / UNKNOWN` 的处理取决于它所处的位置：

| `Score` 的值 | `Score > 60` 的结果 | 在 `check (Score > 60)` 中（写入/更新校验） | 在 `where Score > 60` 中（查询筛选） |
| --- | --- | --- | --- |
| `100` | `TRUE` | 放行，允许写入 | 保留，出现在结果中 |
| `NULL` | `UNKNOWN` | **放行，允许写入** | **滤掉，不出现在结果中** |
| `59` | `FALSE` | 拒绝写入，报错拦截 | 滤掉，不出现在结果中 |

一句话概括因果：**`CHECK` 只拦假（`FALSE`），`WHERE` 只认真（`TRUE`）；`UNKNOWN` 非真非假，在 `CHECK` 里幸存，在 `WHERE` 里落选。**

```mermaid
flowchart LR
    A["Score 与 60 比较"] --> B{"比较结果"}
    B -->|TRUE| C["CHECK 放行写入 / WHERE 保留行"]
    B -->|UNKNOWN| D["CHECK 放行写入 / WHERE 滤掉行"]
    B -->|FALSE| E["CHECK 拒绝写入 / WHERE 滤掉行"]
```

为什么设计成这样？

- `CHECK` 的职责是**拦截明确违规的数据**。`NULL` 表示值尚未确定，补录后可能满足条件、也可能不满足，它不等于“明确违规”，所以约束层放它进来。这也是“某列可空，但一旦填值就必须合法”只需写 `check`、**不能多写 `not null`** 的原因；若业务要求“必填且合法”，才需要 `not null` 与 `check` 同时声明。
- `WHERE` 的职责是**只交付确定满足条件的行**。`UNKNOWN` 无法确认满足条件，因此 `WHERE` 只放行 `TRUE`，把 `FALSE` 和 `UNKNOWN` 一并滤掉。

### 5.2 为什么 `= null`、`!= null` 与 `Score != 60` 会失效

`NULL` 是“未知值”占位标记，既不是数字 `0`，也不是空字符串 `''`。由此推出三条关键事实：

1. **算术表达式遇 `NULL` 结果值为 `NULL`**：如 `Score + 5` 在 `Score` 为 `NULL` 时结果为 `NULL`，再拿去做比较仍得 `UNKNOWN`。
2. **普通比较运算符遇 `NULL` 结果为 `UNKNOWN`**：无论是 `Score = null`、`Score != null`，还是 `Score != 60`（当 `Score` 为 `NULL` 时），比较结果都是 `UNKNOWN`，都会被 `WHERE` 滤掉。因此 `Score = null` 连表里真正为 `NULL` 的行都查不出来，结果恒为空集。
3. **唯一正确的空值判断谓词是 `is null` 与 `is not null`**：它们直接判断“是否为空标记”，只返回确定的 `TRUE` 或 `FALSE`，绝不产生 `UNKNOWN`。

在完整 7 行 `SC` 初始表上独立执行（用 `CourseID = 'C01'` 限定到这 5 行切片）：

```sql
select StudentID, CourseID from SC where CourseID = 'C01' and Score = null;     -- 返回 0 行
select StudentID, CourseID from SC where CourseID = 'C01' and Score != null;    -- 返回 0 行
select StudentID, CourseID from SC where CourseID = 'C01' and Score != 60;      -- 返回 3 行：(S02,C01)、(S03,C01)、(S04,C01)，漏掉 S05
select StudentID, CourseID from SC where CourseID = 'C01' and Score is null;     -- 返回 1 行：(S05,C01)
select StudentID, CourseID from SC where CourseID = 'C01' and Score is not null; -- 返回 4 行：(S01,C01)、(S02,C01)、(S03,C01)、(S04,C01)
```

逐行条件真值矩阵：

| 行（`Score` 值） | `Score = null` | `Score != null` | `Score != 60` | `Score is null` | `Score is not null` |
| --- | --- | --- | --- | --- | --- |
| S01（60） | FALSE | FALSE | FALSE | FALSE | TRUE |
| S02（59） | FALSE | FALSE | TRUE | FALSE | TRUE |
| S03（100） | FALSE | FALSE | TRUE | FALSE | TRUE |
| S04（101） | FALSE | FALSE | TRUE | FALSE | TRUE |
| S05（NULL） | UNKNOWN | UNKNOWN | UNKNOWN | TRUE | FALSE |

### 5.3 三值逻辑真值表（`not` / `and` / `or`）

下表 9 行穷尽了 `P` 与 `Q` 的全部真值组合，同时包含 `not` 的三种结果：

| `P` | `Q` | `not P` | `P and Q` | `P or Q` |
| --- | --- | --- | --- | --- |
| TRUE | TRUE | FALSE | TRUE | TRUE |
| TRUE | FALSE | FALSE | FALSE | TRUE |
| TRUE | UNKNOWN | FALSE | UNKNOWN | TRUE |
| FALSE | TRUE | TRUE | FALSE | TRUE |
| FALSE | FALSE | TRUE | FALSE | FALSE |
| FALSE | UNKNOWN | TRUE | FALSE | UNKNOWN |
| UNKNOWN | TRUE | UNKNOWN | UNKNOWN | TRUE |
| UNKNOWN | FALSE | UNKNOWN | FALSE | UNKNOWN |
| UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN |

三个规律锚点：

1. **`and` 遇假必假**：只要一侧确定为 `FALSE`，整体即为 `FALSE`；两侧都不为假但含 `UNKNOWN` 时，结果为 `UNKNOWN`。
2. **`or` 遇真必真**：只要一侧确定为 `TRUE`，即使另一侧是 `UNKNOWN`，整体也为 `TRUE`；两侧都不为真但含 `UNKNOWN` 时，结果为 `UNKNOWN`。
3. **`not UNKNOWN` 仍为 `UNKNOWN`**：对“未知”取反得到的还是“未知”。逻辑运算符优先级仍是 `not > and > or`（因比较运算高于 `not`，`not Score > 60` 与 `not (Score > 60)` 解析一致，显式写圆括号更清晰）。

### 5.4 同一 5 行数据上的四连对照推演

下面四条查询**各自独立**在初始 7 行 `SC` 上执行（条件中的 `CourseID = 'C01'` 限定在同样的 5 行切片上筛选）：

```sql
-- 例 A：直接比较
select StudentID, CourseID, Score from SC where CourseID = 'C01' and Score > 60;

-- 例 B：对比较条件取反
select StudentID, CourseID, Score from SC where CourseID = 'C01' and not (Score > 60);

-- 例 C：or 上一个恒真条件（注意用圆括号包住 or 分组）
select StudentID, CourseID, Score from SC where CourseID = 'C01' and (Score > 60 or 1 = 1);

-- 例 D：非 60 分并希望包含 NULL 行，显式补上 is null
select StudentID, CourseID, Score from SC where CourseID = 'C01' and (Score != 60 or Score is null);
```

候选的 5 行切片逐行演算（每格第一行为该条件最终结果，括号为去留）：

| StudentID | Score | A：`Score > 60` | B：`not (Score > 60)` | C：`Score > 60 or 1 = 1` | D：`Score != 60 or Score is null` |
| --- | --- | --- | --- | --- | --- |
| S01 | 60 | FALSE（滤） | TRUE（留） | `FALSE or TRUE` = TRUE（留） | `FALSE or FALSE` = FALSE（滤） |
| S02 | 59 | FALSE（滤） | TRUE（留） | `FALSE or TRUE` = TRUE（留） | `TRUE or FALSE` = TRUE（留） |
| S03 | 100 | TRUE（留） | FALSE（滤） | `TRUE or TRUE` = TRUE（留） | `TRUE or FALSE` = TRUE（留） |
| S04 | 101 | TRUE（留） | FALSE（滤） | `TRUE or TRUE` = TRUE（留） | `TRUE or FALSE` = TRUE（留） |
| S05 | NULL | UNKNOWN（滤） | `not UNKNOWN` = UNKNOWN（滤） | `UNKNOWN or TRUE` = **TRUE（留）** | `UNKNOWN or TRUE` = **TRUE（留）** |

各查询精确返回结果：

- **例 A**：`(S03, C01, 100)`、`(S04, C01, 101)`，共 **2 行**。只保留确定大于 60 的行。
- **例 B**：`(S01, C01, 60)`、`(S02, C01, 59)`，共 **2 行**。直觉容易以为能查出“≤60 分以及未录入（NULL）”，但 NULL 行经过 `not` 后仍是 `UNKNOWN`，照样被滤掉。
- **例 C**：`(S01, C01, 60)`、`(S02, C01, 59)`、`(S03, C01, 100)`、`(S04, C01, 101)`、`(S05, C01, NULL)`，共 **5 行全部返回**。因为 `1 = 1` 恒为 `TRUE`，`UNKNOWN or TRUE = TRUE`，连 NULL 行也被查出。
  - 括号细节：例 C 中 `(Score > 60 or 1 = 1)` 外的圆括号用于限定只在 `CourseID = 'C01'` 内演示。若去掉这层圆括号写成 `where CourseID = 'C01' and Score > 60 or 1 = 1`，由于 `and` 优先于 `or`，会解析成 `(CourseID = 'C01' and Score > 60) or (1 = 1)`，右边恒为 `TRUE`，会把整张 `SC` 的 7 行全部返回。
- **例 D**：`(S02, C01, 59)`、`(S03, C01, 100)`、`(S04, C01, 101)`、`(S05, C01, NULL)`，共 **4 行**。想查“不等于 60 分且包含未录入成绩”，必须用 `or Score is null` 给 NULL 行显式铺一条 `TRUE` 通道。

### 5.5 NULL 常见写法正误对照速查表

| 查询 / 约束需求 | 常见错误写法 | 失效原因 | 正确写法 |
| --- | --- | --- | --- |
| 查未录入成绩（NULL）的行 | `Score = null` | 比较结果恒为 `UNKNOWN`，`WHERE` 滤掉后返回空集 | `Score is null` |
| 查已录入（非 NULL）的行 | `Score != null` | 比较结果恒为 `UNKNOWN` | `Score is not null` |
| 查“不等于 60 分”且包含未录入的行 | `Score != 60` | NULL 行得 `UNKNOWN` 被漏掉 | `Score != 60 or Score is null`（与其他 `and` 混用时加圆括号） |
| 查“≤60 分”且包含未录入的行 | `not (Score > 60)` | NULL 行 `not UNKNOWN` 仍为 `UNKNOWN` | `Score <= 60 or Score is null` |
| 可空，但一旦填值须在 0～100 | 额外多写 `not null` | `not null` 会把允许存在的 NULL 一并拒绝 | `Score int check (Score between 0 and 100)`（仅当业务要求“必填且合法”时才加 `not null`） |

`order by` 对 NULL 的排序位置属于数据库默认行为差异：排序题需先看指定的数据库环境；重点先放在 `WHERE` 对行的过滤上。

## 6. MySQL（InnoDB）实践对照

- **关键字大小写不敏感**：`select` 与 `SELECT`、`is null` 与 `IS NULL` 完全等价，按团队或个人可读性风格统一小写即可。
- **标识符与字符串的大小写规则不同**：表名/列名建议在代码与 SQL 中保持固定拼写一致——MySQL 表名是否区分大小写受操作系统与 `lower_case_table_names` 参数影响（如 Linux 默认区分表名大小写，Windows 默认不区分），而列名通常不区分；字符串字面量的值必须按业务原值写，且 MySQL 字符串比较与 `like` 的字母大小写敏感性由 collation 决定（例如常见默认 `utf8mb4_0900_ai_ci` 后缀 `_ci` 表示不区分大小写，二进制或 `_cs` collation 区分大小写），`like` 的 `_` 对非二进制字符串匹配的是 **1 个字符**而非 1 个字节。
- **列别名限制一致**：MySQL 中 `where` 同样不能使用 `select` 列别名，执行会报 `ERROR 1054 (42S22): Unknown column ... in 'where clause'`；`order by` 中可以使用别名。
- **`NULL` 排序默认位置与语法支持**：MySQL 默认把 `NULL` 视为最小值，`order by Score asc` 时 `NULL` 排在最前，`desc` 时排在最后；MySQL 8.0 不直接支持标准 SQL 的 `nulls first` / `nulls last` 语法，而 Oracle 默认升序把 `NULL` 排最后，PostgreSQL 默认升序也把 `NULL` 排最后（与 Oracle 相同，且支持 `nulls first/last`）。因此跨库写排序语句时要特别留意环境差异。
- **`CHECK` 的版本行为**：MySQL 从 **8.0.16** 起真正强制检查 `CHECK` 约束（更早版本只解析不强制执行），但即便强制检查，`CHECK` 的判定语义依然是只拒绝 `FALSE`、放行 `UNKNOWN`，与本文三值逻辑完全一致。
