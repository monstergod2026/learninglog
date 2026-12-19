# SQL与索引

[学习笔记](README.md) · [相关题目](../01_Backend/Database/README.md)

| 知识点 | 核心记忆内容 |
| --- | --- |
| SELECT | 查询数据 |
| FROM | 指定数据来源 |
| LEFT JOIN | 保留左表所有记录 |
| INNER JOIN | 保留满足连接条件的记录 |
| GROUP BY | 分组，不保证排序 |
| ORDER BY | 排序，默认 ASC |
| WHERE | 分组前过滤 |
| HAVING | 分组后过滤 |
| COUNT(\*) | 统计记录数 |
| COUNT(列名) | 统计非 NULL 值数量 |
| B+ 树 | MySQL InnoDB 索引结构 |
| 回表 | 根据二级索引中的主键查询聚簇索引 |
| 索引下推 | 在存储引擎层提前过滤部分记录 |
| 前缀索引 | 使用字符串前缀建立索引 |
