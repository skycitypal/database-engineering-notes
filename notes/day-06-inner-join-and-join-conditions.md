<!-- review_status: reviewed; reviewer: master-session -->
# 内连接与连接条件：从笛卡尔积到精确多表匹配

在关系数据库中，业务事实通常拆放在不同表里：学生信息在 `Student`，选课与分数在 `SC`，课程名称与学分在 `Course`。要回答“哪个学生选了哪门课、得了多少分”，单表查询无法完成，必须按业务含义把不同表中互相对应的行配成对。内连接（`inner join`）就是只保留满足连接条件的配对、不保留任何落单外侧行的查询方式。

## 一、为什么要连接：笛卡尔积只是候选池

若不给任何匹配条件，左表每一行都会和右表每一行组合一次，形成笛卡尔积：左表 M 行、右表 N 行，就有 M×N 行候选组合。假设学生表 1,000 行、选课表 10,000 行，直接相乘就是 1,000 万个候选对，其中绝大多数把甲学生的信息和乙学生的选课记录硬凑在一起。

内连接的本质是在候选组合上加一道配对闸门：`on` 条件结果为 `true` 的组合保留，结果为 `false` 或 `unknown` 的组合丢弃。标准写法如下（`inner` 可省略写成 `join`，两者完全等价）：

```sql
select s.StudentID, s.StudentName, sc.Score
from Student s inner join SC sc on s.StudentID = sc.StudentID;
```

下面用一组干净的小数据看完整过程。固定三表结构与约束如下：

- `Student(StudentID varchar(10), StudentName varchar(50), Major varchar(50), Age int)`：`StudentID` 主键，`StudentName` 非空。
- `Course(CourseID varchar(10), CourseName varchar(50), Credit numeric(3,1))`：`CourseID` 主键，`CourseName` 非空，`Credit` 非空且 `0 < Credit <= 10`。
- `SC(StudentID varchar(10), CourseID varchar(10), Score int)`：联合主键 `(StudentID, CourseID)`，`StudentID`、`CourseID` 为外键，`Score` 可空。

初始数据（已满足上述约束，查询不修改表数据）：

表 `Student`：

| StudentID | StudentName | Major | Age |
| --- | --- | --- | --- |
| S01 | 林晓 | 计算机 | 20 |
| S02 | 周航 | 数学 | 21 |
| S03 | 陈宁 | 软件工程 | 20 |
| S04 | 何远 | 物理 | 23 |

表 `Course`：

| CourseID | CourseName | Credit |
| --- | --- | --- |
| C01 | 数据库 | 3.0 |
| C03 | 编译原理 | 4.0 |

表 `SC`：

| StudentID | CourseID | Score |
| --- | --- | --- |
| S01 | C01 | 88 |
| S02 | C01 | NULL |
| S03 | C03 | 91 |

`Student` 4 行与 `SC` 3 行组成 12 个候选格，只有学号相等的 3 格成立：S01 配 88 分，S02 配 NULL 分，S03 配 91 分。`S04` 何远在 `SC` 中没有记录，落单被滤掉。因此上面的查询返回 3 行：

| StudentID | StudentName | Score |
| --- | --- | --- |
| S01 | 林晓 | 88 |
| S02 | 周航 | NULL |
| S03 | 陈宁 | 91 |

老式逗号写法在内连接场景下与它等价：

```sql
select s.StudentID, s.StudentName, sc.Score
from Student s, SC sc
where s.StudentID = sc.StudentID;
```

逗号写法先列两表所有组合再用 `where` 筛学号；`inner join ... on` 则把“表间怎样配对”写在 `on` 旁边，把“配对后还要筛什么业务条件”留给 `where`，职责更清晰。注意不要在 `join ... on` 链的两个 `join` 之间插入逗号：前一个 `on` 条件后直接写下一个 `join` 即可。

## 二、同名列消歧、N-1 个连接条件与外键约束的关系

两张表都有 `StudentID` 时，裸写 `select StudentID` 会因来源不唯一而报列不明确（`ambiguous`）错误，必须写 `s.StudentID` 或 `sc.StudentID`。本例中 `on` 已保证两者值相等，取哪个都一样；对不重名的列如 `sc.Score` 也建议统一带别名前缀，可读性更好。

三表连接时，`Course` 没有 `StudentID`，必须借 `SC` 这座桥：

```mermaid
flowchart LR
    S["Student 学生表"] -->|"s.StudentID = sc.StudentID"| SC["SC 选课桥接表"]
    SC -->|"sc.CourseID = c.CourseID"| C["Course 课程表"]
```

对应的完整查询（查出课程名为 `'数据库'` 的学生的姓名、课程名和分数）是：

```sql
select s.StudentName, c.CourseName, sc.Score
from Student s
inner join SC sc on s.StudentID = sc.StudentID
inner join Course c on sc.CourseID = c.CourseID
where c.CourseName = '数据库';
```

结果是两行：`(林晓, 数据库, 88)` 和 `(周航, 数据库, NULL)`（依次为姓名、课程名、分数三列）。这里 `N = 3` 张表用了 `N-1 = 2` 个链式连接条件：第 1 张表不需要连接条件，之后每接入一张新表，至少用 1 个有效条件把它连到已接通的部分。注意 `N-1` 只是数量下限，条件还必须真正把各表接成一整条连通链；如果反复在两表之间堆条件而让第三张表孤立，仍会漏掉必要的连接。

漏条件的代价在 MySQL 生产库中非常实际。若在不带 `where` 的三表查询中漏掉 `sc.CourseID = c.CourseID`，`Course` 会与 3 个已配对的学生选课组合两两组合，结果从正确的 3 行膨胀成 `3 × 2 = 6` 行，分数被错贴到不相干的课程名下。即使保留 `where c.CourseName = '数据库'`，错误也不会自动消失：陈宁的 `C03`（编译原理，91 分）仍会被强行贴上“数据库”，使查询错误地返回 3 行而不是 2 行。在大表上，漏条件或错条件还可能放大中间结果，额外消耗内存、CPU 与 I/O。因此写完多表 SQL 先核对连接条件数与对应业务键，并抽查几行配对是否合理，是成本很低的自检动作。

另外，**连接不依赖是否声明了外键约束**。只要两个列类型兼容（例如同为 `varchar(10)`）、业务含义对应，就可以写进 `on`；数据库比较的是行里的值，不会先检查外键是否存在。外键约束的职责是在写入数据时拦截“引用不存在的学号或课程号”这类脏数据，而不是给 `inner join` 发放许可。没有外键约束时查询照样执行，但若 `SC` 里已经混入悬空学号，内连接只会把配不上的行静默筛掉——“能连接”和“数据完整可信”要分开看。

## 三、NULL 的两种角色与结果行数三步估算

内连接的 `on` 与 `where` 一样遵循三值逻辑，只放行 `true`：

| 比较情形 | 等号结果 | 在 `on` 中的去向 |
| --- | --- | --- |
| `'S01' = 'S01'` | `true` | 保留该配对 |
| `null = 'S01'` 或 `'S01' = null` | `unknown` | 滤掉 |
| `null = null` | `unknown` | 滤掉，两个未知值不被视为相等 |

由此产生一个极易混淆的差别：

- **连接键为 NULL 会卡住配对**：主线 `SC.StudentID` 因属于联合主键本身不可为 NULL；但若在允许连接键为 NULL 的表结构中，`on` 用到的某一侧连接列是 NULL，无论对面是什么值（哪怕是 NULL），等号比较都得 `unknown`，该行配不上。
- **普通结果列 `Score` 为 NULL 不影响入选**：只要连接键配对已经成功，`select` 只是把值取出来展示，不会对 `Score` 额外做非空检查。所以 `(S02, C01, NULL)` 能正常配上学号为 `S02` 的周航，结果里照样保留这一行并显示 NULL。只有当后续 `where` 再写 `sc.Score > 60` 这类条件时，`null > 60` 得到 `unknown`，才会在 `where` 阶段把这行筛掉。

手算内连接结果行数可按三步走：

1. 按非 NULL 连接键值归类，分别数出键值 k 在左表出现 `L(k)` 次、在右表出现 `R(k)` 次；含 NULL 的键单独标记。
2. 对每个非 NULL 键值计算 `L(k) × R(k)`（例如左 1 行配右 2 行就是 2 行）并求和；在等值连接条件下，NULL 键组的配对数记 0。
3. 最后核对 `where` 中的业务筛选条件还会不会过滤掉已配对行。

掌握这条主线后，多表查询就不再是背连接模板，而是能清楚推演每一步“生成了哪些候选、谁满足配对、谁被后续条件筛掉”。