# PostgreSQL 的 CREATE RULE 

## 总结
| 类型               | 原始语句                 | 规则动作         |
| ------------------ | ------------------------ | ---------------- |
| DO ALSO action     | 保留                     | 执行             |
| DO INSTEAD action  | 删除                     | 执行             |
| 条件 DO ALSO       | 保留                     | 条件满足时执行   |
| 条件 DO INSTEAD    | 不满足条件的部分保留     | 条件满足时执行   |
| DO INSTEAD NOTHING | 删除                     | 无               |
| DO ALSO NOTHING    | 保留                     | 无               |


## 是否替代原语句
```
三种基本执行语义
DO ALSO: 追加执行
DO INSTEAD: 替代执行
DO ... NOTHING: 没有规则动作
```
### 1. DO ALSO 

追加执行规则动作，原始 SQL 仍然执行。
```
CREATE RULE log_update AS
ON UPDATE TO accounts
DO ALSO
    INSERT INTO audit_log(id)
    VALUES (NEW.id);
```
执行
```
UPDATE accounts SET balance = 100 WHERE id = 1;
```
重写后相当于产生两条 Query
```
INSERT INTO audit_log ...   -- QSRC_NON_INSTEAD_RULE
UPDATE accounts ...         -- QSRC_ORIGINAL
```
### 2. 无条件 DO INSTEAD 
完全替换原始语句
```
CREATE RULE redirect_delete AS
ON DELETE TO source_table
DO INSTEAD
    INSERT INTO archive_table VALUES (OLD.*);
```
结果
```
原 DELETE：丢弃
规则 INSERT：执行

内部标记：QSRC_INSTEAD_RULE
```

### 3. 条件 DO INSTEAD

只替换满足条件的行
```
CREATE RULE protect_vip AS
ON DELETE TO users
WHERE OLD.vip
DO INSTEAD
    INSERT INTO delete_attempts VALUES (OLD.id);
```
原始
```
DELETE FROM users WHERE expired;
```
逻辑上被拆成
```
-- 满足规则条件
INSERT INTO delete_attempts
SELECT id FROM users
WHERE expired AND vip;

-- 不满足规则条件
DELETE FROM users
WHERE expired AND vip IS NOT TRUE;

内部类型：QSRC_QUAL_INSTEAD_RULE
```

### 4. 条件 DO ALSO

满足条件时附加执行动作，但原语句始终执行
```
CREATE RULE audit_large_update AS
ON UPDATE TO accounts
WHERE NEW.balance > 100000
DO ALSO
    INSERT INTO audit_log VALUES (NEW.id);

```
效果
```
满足条件：原 UPDATE + INSERT 日志
不满足条件：只执行原 UPDATE

内部类型：QSRC_NON_INSTEAD_RULE
```

### 5.  DO INSTEAD NOTHING

直接吞掉原始语句
```
CREATE RULE block_delete AS
ON DELETE TO protected_table
DO INSTEAD NOTHING;
```

## Rule 的事件类型
```
ON SELECT
ON INSERT
ON UPDATE
ON DELETE
```

# rewriter原理
重写器的输入是一棵 Query,输出是一个 Query 链表(List)。一条语句进去,可能出来 0 条(DO INSTEAD NOTHING)、1 条(普通/视图展开)或多条(DO ALSO 规则)。

重写做的事本质上只有两类:
规则系统(Rule System):CREATE RULE 定义的重写规则,包括视图赖以实现的 ON SELECT DO INSTEAD 规则。
视图/RLS 展开:视图内联、行级安全策略、CTE 的 SEARCH/CYCLE 展开、可自动更新视图的改写。
