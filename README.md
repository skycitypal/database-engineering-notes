# Database Engineering Notes

数据库系统知识笔记，围绕数据库基础理论、关系模型、SQL、数据库设计与事务机制持续整理，并结合 MySQL 使用与运维实践记录概念辨析与工程理解。

## 目录规划

```text
notes/      每日一篇独立笔记（命名格式：day-NN-简短英文主题.md，一天一个独立文件，不合并覆盖往日笔记）
syllabus/   学习总路线、分批章节大纲与实时学习进度看板
```

## 学习大纲与进度

- [学习大纲与实时进度看板](syllabus/README.md)：当前进度速览、已完成课程与新版分阶段计划（每次课后归档审阅时同步）。
- [学习路线与逐课计划](syllabus/study-roadmap.md)：考试基线、求职必备技能先行与细课颗粒度节奏、Day 1～131 逐课计划与后续阶段冲刺安排。
- [章节大纲（分批确认）](syllabus/chapter-outlines.md)：当前已确认第一批核心五章（第 6、7、8、11、12 章），后续批次结合学习情况补充。

## 内容索引

> 每日笔记经审阅确认内容准确、表达清晰后，在此索引中按日期补充直达链接。

| 天数 | 主题 | 笔记链接 | 状态 |
| --- | --- | --- | --- |
| Day 1 | 数据库基本概念、DBMS 功能、三级模式与数据独立性 | [查看笔记](notes/day-01-database-three-level-schema.md) | 已审阅 |
| Day 2 | 数据模型三要素、E-R 概念模型与四种基本数据模型 | [查看笔记](notes/day-02-data-model-and-er-intro.md) | 已审阅 |
| Day 3 | 关系模型术语、键的层级（超键/候选键/主键/主属性/外键）与三类完整性约束 | [查看笔记](notes/day-03-relation-keys-and-integrity.md) | 已审阅 |
| Day 4 | SQL 数据定义与完整性约束：标准 DDL、参照动作与三种删除方式辨析 | [查看笔记](notes/day-04-sql-ddl-and-constraints.md) | 已审阅 |
| Day 5 | SQL 单表查询与 NULL 三值逻辑：从 CHECK 到 WHERE 的条件过滤本质 | [查看笔记](notes/day-05-single-table-query-and-null-logic.md) | 已审阅 |
| Day 6 | 多表内连接与连接条件：笛卡尔积配对、N-1 条件与 NULL 匹配边界 | [查看笔记](notes/day-06-inner-join-and-join-conditions.md) | 已审阅 |
| Day 7 | 自连接与角色别名：一张表里的上下级关系与连接自查 | [查看笔记](notes/day-07-self-join-and-join-conditions.md) | 已审阅 |

## 相关实践项目

- [MySQL 运维与性能诊断实践](https://github.com/skycitypal/mysql-dba-portfolio)：MySQL 环境清点、问题定位、索引与参数调优实践记录。
