# 数据库概念

> 以 PostgreSQL 为主线，逐步整理数据建模、事务、MVCC、索引和查询优化，并结合 Redis 理解缓存与业务数据的分工。概念文章将随学习进度补充。

目前可先阅读[PostgreSQL 与 MySQL 对比及选型](/学习自测/19database/q_database_1-postgresql_vs_mysql)，建立整体认识。

## 关系型数据库基础

- [关系建模与 SQL 查询](./s_database_2-modeling_sql) 从用户、角色和菜单理解约束、关联、JOIN 与聚合。
- [索引、执行计划与慢 SQL](./s_database_3-index_query_plan) 理解 B-tree 联合索引，并用计划核对真实访问路径。
- [事务、MVCC 与并发控制](./s_database_4-transactions_concurrency) 复习 ACID、隔离级别、锁和版本条件更新。
- [关系模型与文档模型选型](./s_database_5-document_model) 比较关系表、MongoDB 文档和 PostgreSQL JSONB。

## Redis 与缓存

- [Redis 与关系型数据库：缓存、读写与持久化](./s_database_1-redis_cache)：从数据库分工、热点读取和写入性能出发，理解 RDB / AOF、复制、事务边界、Cache-Aside、一致性与故障保护，再关联 NestJS 的会话和权限场景。

## ORM 与数据库演进

从 NestJS 项目的数据访问入手，可阅读[TypeORM、Prisma 与数据库迁移复习](../18nestjs/s_nestjs_14-orm_migrations)：涵盖工具差异、开发与部署命令、影子库、失败恢复，以及兼容发布、数据回填和 PostgreSQL DDL 锁。示例是学习方案，本站没有执行真实数据库迁移。

## 数据访问与凭证安全

以下原理统一维护在 Web 安全模块，适用于 PostgreSQL、MySQL 等数据库与上层应用：

- [SQL 注入与参数化查询](../10safe/s_safe_6-sql_injection)：查询结构与数据分离，理解 ORM 和动态 SQL 的边界。
- [彩虹表与离线密码破解](../10safe/s_safe_7-rainbow_tables)：理解密码验证数据泄露后的风险。
- [密码哈希、加盐与存储](../10safe/s_safe_8-password_hashing)：学习应用用户密码的存储、验证与升级。

应用用户密码哈希与数据库连接账号的认证是不同层次；例如 PostgreSQL 的 SCRAM-SHA-256 服务于数据库连接认证，不等于业务用户密码存储方案。

相关入口：[数据库面试题](/学习自测/19database/intro) · [数据库实践](/编码与实践/19database/intro)
