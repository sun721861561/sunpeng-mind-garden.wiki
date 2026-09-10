主例：

```sql
SELECT a.id, a.balance + 10 AS adjusted
FROM public.parser_demo AS a
WHERE a.id = 42 AND a.status = 'active'
ORDER BY adjusted DESC
LIMIT 5;
```

## 1. 词法分析：字节如何成为 token

```c
int core_yylex(core_YYSTYPE *value,
              YYLTYPE *location,
              core_yyscan_t scanner);
```

它通过三部分返回结果：

```text
return 值  = token 类型
*value     = token 的附带内容
*location  = token 起始字节偏移
```

### Flex 的匹配原理
