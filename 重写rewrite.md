# 1. PostgreSQL 的 CREATE RULE 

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

# 2. rewriter原理
## 1. 简介
重写器的输入是一棵 Query,输出是一个 Query 链表(List)。一条语句进去,可能出来 0 条(DO INSTEAD NOTHING)、1 条(普通/视图展开)或多条(DO ALSO 规则)。

重写做的事本质上只有两类:
规则系统(Rule System):CREATE RULE 定义的重写规则,包括视图赖以实现的 ON SELECT DO INSTEAD 规则。
视图/RLS 展开:视图内联、行级安全策略、CTE 的 SEARCH/CYCLE 展开、可自动更新视图的改写。

## 2. 主入口 QueryRewrite
```
List *
QueryRewrite(Query *parsetree)
{
    /* Step 1: 应用所有非 SELECT 规则,可能得到 0~多个 query */
    querylist = RewriteQuery(parsetree, NIL, 0, 0);

    /* Step 2: 对每个 query 应用所有 RIR(视图/SELECT)规则 */
    foreach(l, querylist)
        results = lappend(results, fireRIRrules((Query *) lfirst(l), NIL));

    /* Step 3: 决定哪一个结果 query 负责设置命令标签(canSetTag) */
    ...
}
```
* Step 1 RewriteQuery:处理 INSERT/UPDATE/DELETE/MERGE 上的规则(以及可更新视图改写)。这一步会"横向"产生多条查询。
* Step 2 fireRIRrules:对每一条查询"纵向"展开其内部引用的视图、子查询、RLS。
* Step 3:重写后原查询可能已不在结果中(被 INSTEAD 替换),需要重新指定谁来设置命令结果标签(如 UPDATE 5)。

### RewriteQuery（处理写）
#### 1. 先递归处理 WITH 子句里的数据修改语句

数据修改 CTE 必须保持“一次执行”
```
CREATE RULE r
AS ON INSERT TO target
DO ALSO INSERT INTO audit ...;
```
原查询
```
WITH changed AS (
    DELETE FROM source RETURNING *
)
INSERT INTO target
SELECT * FROM changed;
```
如果允许重写
```
Query 1:
  WITH changed AS (DELETE FROM source RETURNING *)
  INSERT INTO target ...

Query 2:
  WITH changed AS (DELETE FROM source RETURNING *)
  INSERT INTO audit ...
```
问题是`changed` 被复制了两份。两棵 Query 各自执行自己的 CTE：
```
第一次 DELETE source
第二次再次 DELETE source
```
#### 2. 目标列归一化`rewriteTargetListIU`
职责是把用户写的、可能残缺乱序的目标列整理成 与表物理列一一对应的标准形式.
* 用一个`new_tles[numattrs]` 数组按`resno` 归位,避免 O(N²) 扫描;junk 列单独收集追加到末尾。
* 补默认值
* 过滤dropped列，未指定列置null，planner处理
```
UPDATE users
SET (name, age) = (
    SELECT new_name, new_age
    FROM staging
    WHERE staging.id = users.id
);
```
```
普通目标列:
  name = PARAM_MULTIEXPR(subquery=1, column=1)
  age  = PARAM_MULTIEXPR(subquery=1, column=2)

junk 工作列:
  MULTIEXPR_SUBLINK(
      SELECT new_name, new_age
      FROM staging ...
  )
```
#### 3. 收集匹配的规则
从`relation->rd_rules` (relcache 里缓存的规则集)中挑出当前表sql和`event` 匹配的规则。
#### 4. 触发规则`fireRules`
`fireRules()` 的“触发”不是立即执行规则 SQL，而是遍历`matchLocks()` 选出的规则，把每个规则动作改写成可执行的`Query` ，并决定原查询是否保留、替换或增加条件。

把“有条件 INSTEAD”拆成互补的两条路径：满足条件走规则动作，不满足或为 NULL 时走修改后的原查询.
**因为“有条件 INSTEAD”的语义是：只对满足规则条件的行，用规则动作替代原操作；其他行仍执行原操作。但 PostgreSQL 重写系统操作的是整棵`Query` ，不是运行时逐行调用规则。因此必须把一条原查询静态拆成两个带互补条件的 Query。**

四个输出：规则动作列表、`instead_flag` 、`returning_flag` 、`qual_product`
* 规则动作列表：改写后的规则动作 Query 列表
* instead_flag：是否存在无条件 INSTEAD
* returning_flag：是否有规则动作承接原查询 RETURNING
* 条件 INSTEAD 情况下，增加反条件后的原查询副本
完整示例
```
CREATE RULE audit_order AS
ON INSERT TO orders
DO ALSO
    INSERT INTO audit_log(order_id, amount)
    VALUES (NEW.id, NEW.amount);

CREATE RULE redirect_large_order AS
ON INSERT TO orders
WHERE NEW.amount > 1000
DO INSTEAD
    INSERT INTO large_orders(id, amount)
    VALUES (NEW.id, NEW.amount);
```
用户执行
```
INSERT INTO orders(id, amount)
VALUES (1, 1500);
```
`matchLocks()` 返回两个规则。
`fireRules()` 产出：
```
results:
  Query A:
    INSERT audit_log
    VALUES (1, 1500)
    querySource = QSRC_NON_INSTEAD_RULE

  Query B:
    INSERT large_orders
    VALUES (1, 1500)
    WHERE 1500 > 1000
    querySource = QSRC_QUAL_INSTEAD_RULE

instead_flag  = false
returning_flag = false

qual_product:
  INSERT orders
  VALUES (1, 1500)
  WHERE (1500 > 1000) IS NOT TRUE
```

#### 5. rewriteRuleAction
1. 把创建规则时独立保存、引用伪关系 OLD/NEW 的规则动作 Query，嫁接到本次实际触发规则的原查询 Query 上。
`rewriteRuleAction()` 实现的是一次 查询树级别的宏展开和变量绑定。

原查询
```
UPDATE accounts AS a
SET balance = a.balance * r.factor
FROM rates AS r
JOIN regions AS g ON g.id = r.region_id
WHERE a.rate_id = r.id
  AND g.enabled;
```
rtable情况
```
1 accounts    目标表
2 rates
3 regions
4 rates JOIN regions    JOIN RTE
```
```
CREATE RULE audit_account AS
ON UPDATE TO accounts
DO ALSO
    INSERT INTO account_audit
    VALUES (OLD.id, OLD.balance, NEW.balance);
```
规则rtable
```
1 OLD
2 NEW
3 account_audit
```
合并后
```
1 accounts
2 rates
3 regions
4 JOIN RTE
5 OLD              通常不再使用
6 NEW              稍后不再使用
7 account_audit

OLD 被重定向
OLD.id      Var(5,1) → Var(1,1)
OLD.balance Var(5,2) → Var(1,2)
NEW暂时不变，后面会改成对应表达式
NEW.balance → Var(6,2) → Var(1,balance) * Var(2,factor)
```
2. 权限校验
原查询sql的权限和规则sql的权限都要有。
3. 原查询WHERE条件补充到规则

#### 6. 可自动更新视图`rewriteTargetView`
把对视图的写入改写成对 基表 的写入

#### 7. 递归重写 product queries + 递归检测
规则改写后的query也可能再触发规则，需要递归判断。
规则动作也是普通 Query
→ 可能再次触发规则
→ 深度优先递归，直到没有新 Query
→ 将结果展平为 List<Query>


为了防止出现递归环造成无限递归，需要有递归检测，检测结构体
```
关系 OID + 规则事件类型
typedef struct rewrite_event
{
    Oid     relation;
    CmdType event;
} rewrite_event;
``` 
```
(a, UPDATE)
  → (b, INSERT) 
   → ...
    → (a, UPDATE)
```
展平,planner 后续逐个规划这些 Query
```
不是：
  UPDATE a
    children:
      UPDATE b
        children:
          INSERT audit

而是：
  [INSERT audit, UPDATE b, UPDATE a]
```
### fireRIRrules（处理读）
PostgreSQL 的普通视图本质上就是一条特殊的 ON SELECT 规则。`fireRIRrules()` 的职责是：

递归遍历一棵 Query 中所有可能包含查询的地方，将视图 RTE 替换为视图定义子查询，并为最终暴露出的基表注入 RLS 条件。
```
CREATE TABLE accounts (
    id        int,
    tenant_id int,
    balance   numeric,
    active    bool
);

ALTER TABLE accounts ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_policy ON accounts
USING (tenant_id = current_setting('app.tenant_id')::int);

CREATE VIEW active_accounts AS
SELECT id, tenant_id, balance
FROM accounts
WHERE active;

CREATE VIEW rich_accounts AS
SELECT id, balance
FROM active_accounts
WHERE balance > 1000;
```
执行
```
SELECT *
FROM rich_accounts
WHERE id IN (
    SELECT id FROM active_accounts WHERE balance > 5000
);
```
初始 Query 近似：
```
outer Query
├── rtable[1] = rich_accounts      RTE_RELATION
├── WHERE id IN (SubLink)
└── SubLink Query
    └── rtable[1] = active_accounts RTE_RELATION
```
`fireRIRrules()` 后：
```
outer Query
├── rtable[1] = RTE_SUBQUERY
│   └── rich_accounts definition
│       └── rtable = RTE_SUBQUERY
│           └── active_accounts definition
│               └── accounts RTE
│                   └── securityQuals:
│                       tenant_id = current tenant
└── SubLink Query
    └── active_accounts definition
        └── accounts RTE
            └── securityQuals:
                tenant_id = current tenant
```
语音上近似
```
SELECT *
FROM (
    SELECT id, balance
    FROM (
        SELECT id, tenant_id, balance
        FROM accounts
        WHERE active
          AND tenant_id = current_tenant
    ) active_accounts
    WHERE balance > 1000
) rich_accounts
WHERE id IN (
    SELECT id
    FROM (
        SELECT id, tenant_id, balance
        FROM accounts
        WHERE active
          AND tenant_id = current_tenant
    ) active_accounts
    WHERE balance > 5000
);
```