# 关系模型与文档模型选型

先列出最常见的读取、更新和跨对象约束，再决定数据如何存放。PostgreSQL / MySQL 支持成熟的关系建模。MongoDB 以 BSON 文档为基本存储单位，也支持索引、聚合和多文档事务。

| 访问与变更方式 | 常见选择 | 例子 |
| --- | --- | --- |
| 多对多、关系单独更新，且需要约束 | 关系表与关联表 | 用户、角色、权限，授权关系独立维护 |
| 有界的小对象随父对象一起读写 | 嵌入文档或关系表中的 JSON 字段 | 简历的一组自定义展示选项 |
| 子对象独立查询、频繁变化或持续增长 | 独立表或独立文档加引用 | 会话中的消息，用户的操作记录 |
| 字段结构有变化，同时需要事务与关系约束 | PostgreSQL 普通列配合 `JSONB` | 用列存租户、归属、版本，用 JSONB 存动态内容 |

MongoDB 单文档写入具有原子性，多文档事务需要考虑部署形态、访问模式和成本。引用关系需要应用或数据访问层负责维护。嵌入能减少查询往返，但要评估文档增长、重复数据同步和大文档带来的写入代价。PostgreSQL 的 `JSONB` 支持查询与索引，经常关联、约束或独立过滤的字段适合优先建成列。

以 AI 知识库为例，文档的所有者、版本和访问权限适合明确建模。分片单独存储便于按文档删除和重建索引。需要向量检索时，可在 PostgreSQL 评估 pgvector，也可以采用独立检索服务，两种方式都要限制检索范围，并保留分片与原文版本的联系。

变更数据库结构时，以可审查、可回放的迁移演进数据库。ORM 自动同步适合某些可丢弃的开发环境。文档数据库同样可能需要版本化文档、兼容旧字段和回填，灵活结构只是降低了部分结构调整的门槛。

相关阅读 [PostgreSQL 与 MySQL 选型](/学习自测/19database/q_database_1-postgresql_vs_mysql) · [ORM 与迁移](../18nestjs/s_nestjs_14-orm_migrations) · [向量数据库](../17ai/s_ai_26-vector_database)。

> 来源 [MongoDB 数据建模](https://www.mongodb.com/docs/manual/data-modeling/) · [MongoDB 事务](https://www.mongodb.com/docs/manual/core/transactions/) · [PostgreSQL JSON 类型](https://www.postgresql.org/docs/current/datatype-json.html) · [pgvector](https://github.com/pgvector/pgvector)
