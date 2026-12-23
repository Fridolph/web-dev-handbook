# 关系建模与 SQL 查询

先列出业务操作，例如「列出用户有效角色」「查角色可见菜单」「移动菜单」「删除父菜单」。再用这些操作检验模型能否表达关联、约束和删除规则。

## 用户、角色和菜单怎样拆表？

| 表 | 常见字段和约束 | 表达的关系 |
| --- | --- | --- |
| `users`、`roles` | 各自以 `id` 为主键，角色标识按业务范围唯一 | 用户与角色独立管理 |
| `user_roles` | `user_id`、`role_id` 两个外键，组合主键防止重复分配 | 用户和角色多对多 |
| `menus` | `id` 为主键，`parent_id` 可空且引用本表，`sort_order` 用于排序 | 菜单一对多树，空父节点表示根 |
| `role_menus` | `role_id`、`menu_id` 两个外键，组合主键防止重复绑定 | 角色和菜单多对多 |

主键唯一标识记录。外键保证引用存在，删除动作选 `RESTRICT`、`CASCADE` 或 `SET NULL` 时，以业务含义为依据。例如删除角色可以清理关联记录，删除父菜单则需要明确是阻止、移动子节点还是删除整个子树。自引用外键允许形成环，移动菜单还需要检查祖先关系和并发移动。多租户系统应将租户范围用于查询和授权，必要时用带 `tenant_id` 的复合外键防止跨租户关联。

`NOT NULL` 表达必填，`DEFAULT` 在省略列或显式使用 `DEFAULT` 时提供初始值，`UNIQUE` 保护业务唯一性，`CHECK` 可保护单行规则，如排序值非负。应用预校验可以给出更友好的错误，最终由数据库约束处理并发写入。创建菜单只写菜单本身，角色分配是明确的独立操作，也可按业务要求放入同一事务。接口授权使用服务端的权限策略，菜单主要表达导航可见性。参见 [RBAC 与 CASL](../18nestjs/s_nestjs_13-authorization_models)。

## 常见 SQL 操作

- `SELECT` 读取所需列，`WHERE` 过滤记录，`ORDER BY` 确定返回顺序，分页需要再加唯一字段打破并列。
- `INSERT` 创建记录，`UPDATE` 和 `DELETE` 通过 `WHERE` 限定影响范围。应用应检查受影响行数，并用事务协调多个写入。
- `INNER JOIN` 只保留匹配行，`LEFT JOIN` 保留左表未匹配行。左连接后把右表过滤条件写在 `WHERE` 中，可能过滤掉原本需要保留的空匹配行。
- `GROUP BY` 按维度聚合，`WHERE` 筛选聚合前的行，`HAVING` 筛选聚合结果。`COUNT(*)` 统计行数，`COUNT(column)` 忽略空值。

以 PostgreSQL 为例，列出角色及其可见菜单数量。`$1` 由驱动绑定为参数。

```sql
SELECT roles.id, roles.code, COUNT(role_menus.menu_id) AS menu_count
FROM roles
LEFT JOIN role_menus ON role_menus.role_id = roles.id
WHERE roles.tenant_id = $1
GROUP BY roles.id, roles.code
ORDER BY menu_count DESC, roles.id ASC;
```

同一个菜单可以通过多个角色被授予。查询用户最终菜单时要按菜单去重，例如使用 `EXISTS` 判断是否存在有效关联。SQL 参数绑定用于数据值，动态排序列和方向应映射到服务端定义的白名单。参见 [SQL 注入防护](../10safe/s_safe_6-sql_injection)。

下一步读 [索引与执行计划](./s_database_3-index_query_plan) 和 [事务与并发控制](./s_database_4-transactions_concurrency)，然后完成 [数据库自测](/学习自测/19database/q_database_2-sql_concurrency)。

> 来源 [PostgreSQL 约束](https://www.postgresql.org/docs/current/ddl-constraints.html) · [表表达式](https://www.postgresql.org/docs/current/queries-table-expressions.html)
