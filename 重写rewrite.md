PostgreSQL 的 CREATE RULE 三种基本执行语义
1. DO ALSO 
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