PostgreSQL 的 CREATE RULE 三种基本执行语义
1. DO ALSO
```
CREATE RULE log_update AS
ON UPDATE TO accounts
DO ALSO
    INSERT INTO audit_log(id)
    VALUES (NEW.id);
```