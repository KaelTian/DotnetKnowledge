# 第七章 · 数据层：SQL Server / T-SQL

> 数据库是多数 .NET 应用最重的依赖：一次错误的索引设计、一次隐式类型转换、一次长事务，就可能把 P99 从 50ms 拉到数秒，甚至引发锁风暴。
> 本章聚焦「为什么慢、为什么锁、为什么计划选错」：存储与索引原理、执行计划、统计信息、锁与死锁、事务、查询写法，以及表设计与 EF Core 数据访问的正确姿势。
> 模板：核心要点 → 深度问答 → 代码示例 → 自查问答

---

## 7.1 存储基础：页、堆与聚集索引

### 核心要点

**SQL Server 以页为最小 IO 单位。** 每页 8KB，8 个连续页组成一个区（extent，64KB）。无论查一行还是一整表，磁盘与缓冲池都按页读写。所以衡量一次查询代价的核心指标是**逻辑读页数**（`SET STATISTICS IO` 里的 `logical reads`），而不是「扫描了多少行」。行少但页多（宽表、碎片、回表）同样慢。

**表数据只有两种组织方式**：

| 形式 | 结构 | 特点 |
|------|------|------|
| 堆（Heap） | 无聚集索引，行按插入位置散落 | 插入快、按 RID 定位；范围查询与排序需全表扫描 |
| 聚集索引（Clustered） | B+ 树，叶子层就是数据行，按键有序 | 范围查询与排序友好；键选择影响插入与所有非聚集索引 |

**B+ 树的形态**：根与中间层只存键和子页指针，叶子层存放键与数据，叶子之间用双向链表相连——这正是范围扫描与 `ORDER BY` 能顺序读取的原因。树的层数取决于行数与键宽度：几十万行的表通常 3 层，一次点查约 3~4 次逻辑读。

**行的物理限制**：单行不能跨页，表内行最大约 8060 字节（含行头）。变长列超限时，SQL Server 会把部分列移到 `ROW_OVERFLOW` 页；`(MAX)` 类型（LOB）直接存于 LOB 页，行内只留指针。因此宽表、`NVARCHAR(MAX)` 滥用会让每页容纳的行数骤降，扫描代价成倍上升。

**页拆分与碎片**：向已满的页插入数据时，SQL Server 会分裂页面并搬移约一半数据。随机键（如无序 GUID）造成大量随机拆分，形成逻辑与外部碎片，页填充率下降。顺序键（自增、顺序 GUID）只在尾部追加，拆分少、密度高。

**常见误区**：
- ❌ 把「聚集索引」等同于「主键」：两者可以不同，主键默认建聚集索引，但也能建非聚集索引。
- ❌ 认为堆表一定差：小表、只追加的日志表用堆可能更合适，省去维护聚集键的成本。
- ❌ 只看「返回行数」：返回 10 行也可能扫了 10 万页，关键看逻辑读。
- ❌ 用宽表承载所有字段：一次点查可能带出大量 LOB 和溢出页，缓冲池很快被污染。
- ❌ 频繁重建索引而不看碎片类型：页密度低（填充率）和逻辑碎片要分别处理，盲目 `REBUILD` 大表会长时间阻塞。

### 深度问答

> **Q：为什么一张表只能有一个聚集索引？**

解析：聚集索引的叶子层**就是数据行本身**，数据只能按一种顺序物理组织。多个聚集索引意味着同一份数据要在多个 B+ 树里各存一份，这是复制而不是索引。需要多种访问顺序时，用非聚集索引 + 回表，或加 `INCLUDE` 做成覆盖索引。

> **Q：为什么说主键/聚集键的选择会影响「所有」非聚集索引？**

解析：非聚集索引的叶子必须能定位到数据行。在聚集表里，行定位符就是聚集键；若非聚集索引键不唯一，还要把聚集键追加进来做唯一化。所以聚集键越宽（例如 16 字节 GUID），每个非聚集索引的每一行都变宽，页数、逻辑读、内存全部上升。选窄而稳定的键（`INT`/`BIGINT`）是常见优化。

> **Q：`SET STATISTICS IO` 里的逻辑读、物理读、预读分别说明什么？**

解析：**逻辑读**是从缓冲池读取的页数，反映查询真实工作量，是优化的主指标；**物理读**是缓冲池未命中、从磁盘读取的页数；**预读**是查询优化器预判并提前异步读入的页数，用于判断顺序扫描规模。缓存预热后物理读趋近于零，但逻辑读不会降——逻辑读高才是查询本身的问题。

### 代码示例

```sql
-- 查看表的存储形态、碎片与页数（SAMPLED 采样，避免高峰全量扫描）
SELECT
    index_id,
    index_type_desc,
    avg_fragmentation_in_percent,
    page_count
FROM sys.dm_db_index_physical_stats(
    DB_ID(), OBJECT_ID('dbo.Orders'), NULL, NULL, 'SAMPLED');
```

```sql
-- 逻辑读是评估查询代价的核心指标
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT OrderId, CustomerId, Total
FROM dbo.Orders
WHERE CustomerId = 42;

-- 输出关注：logical reads（页数）、CPU time、elapsed time
```

```sql
-- 宽列与 MAX 类型：数据行/溢出页增加，页密度下降
CREATE TABLE dbo.Articles (
    ArticleId BIGINT IDENTITY(1,1) NOT NULL
        CONSTRAINT PK_Articles PRIMARY KEY CLUSTERED,
    Title     NVARCHAR(200) NOT NULL,
    Summary   NVARCHAR(500) NOT NULL,
    Content   NVARCHAR(MAX) NULL,          -- 存于 LOB 页，行内只留指针
    CreatedAt DATETIME2(3) NOT NULL
        CONSTRAINT DF_Articles_CreatedAt DEFAULT SYSUTCDATETIME()
);
```

### 自查问答

**Q1：为什么「扫了多少行」不是判断查询代价的好指标？**

解析：IO 以页为单位，一行 100 字节的行读取和一行 5KB 的行读取，代价差几十倍。宽表、碎片、回表都会让少量行对应大量页。用逻辑读页数衡量，更接近真实资源消耗。

**Q2：随机 GUID 主键为什么会导致性能问题？**

解析：随机值插入位置分散，目标页常已满，触发大量页拆分与数据搬移，碎片上升、页密度下降；同时宽键让所有非聚集索引变大。解决方向是使用顺序键，或 `NEWSEQUENTIALID()` / 应用侧顺序 GUID，并接受分布式场景下的权衡。

---

## 7.2 索引原理：B+ 树、聚集与非聚集、覆盖

### 核心要点

**两种索引，两种叶子内容**：

| 索引 | 叶子层内容 | 点查路径 |
|------|-----------|----------|
| 聚集索引 | 完整数据行 | 从根 seek 到叶子，直接拿到行 |
| 非聚集索引 | 索引键 + 行定位符（聚集键或 RID） | seek 到叶子；若所需列不在索引中，再回表 |

**回表（Lookup）是主要成本来源。** 计划中的 `Key Lookup`（聚集表）或 `RID Lookup`（堆表）按行逐个定位数据页，通常是随机 IO；当命中行数多时，优化器可能干脆放弃索引、改成扫描，于是索引「失效」。

**覆盖索引（Covering Index）**：查询涉及的所有列都包含在索引中，无需回表。列既可以来自键列，也可以来自 `INCLUDE`：

- **键列**：参与 seek、排序、唯一性，列顺序有语义；
- **INCLUDE 列**：只存在叶子层，不参与树的有序键结构，适合把「只取不回表」的大列挂上去。

**非唯一非聚集索引的隐式扩展**：为了能唯一定位每一行，非唯一索引会把聚集键追加到键中（聚集表），因此键宽与聚集键强相关。唯一索引则无需额外后缀。

**范围与排序的收益**：B+ 树叶子链表让 `WHERE col BETWEEN ...` 和 `ORDER BY col` 可以顺序读取，避免额外排序（`Sort` 算子）与随机回表，这是索引除点查外最重要的价值。

**常见误区**：
- ❌ 认为「WHERE 里出现的列」都会自动成为 seek 条件：只有最左连续的前导键才参与 seek。
- ❌ 把所有列都塞进 `INCLUDE`：索引越宽，页越多、写放大越大，点查 IO 也变高。
- ❌ 认为「有了索引就不会扫描」：选择性差、命中行多、统计信息过期时，优化器会故意扫描。
- ❌ 一个复合索引想服务所有查询：列顺序决定能力边界，冲突的查询需要不同索引。

### 深度问答

> **Q：`Key Lookup` 为什么比 `Index Seek` 贵？**

解析：`Seek` 在索引 B+ 树中按顺序定位，页基本连续、可预读；`Lookup` 则拿着每一行的定位符回到数据页，行在物理上分散，接近逐行随机 IO。命中行数越多，`Lookup` 越不划算，因此「少量回表」常被保留，「大量回表」会退化成扫描。

> **Q：`INCLUDE` 和把列放进键有什么区别？**

解析：键列参与 B+ 树排序与 seek 逻辑，改变树的结构与可查询模式；`INCLUDE` 列只在叶子层冗余存储，让查询「正好被覆盖」，不改变 seek 能力。原则是：**用于过滤、排序、连接的列放键，仅用于输出的列放 INCLUDE**。

> **Q：看起来索引都建了，为什么还是走扫描？**

解析：常见原因：命中比例过高（如查 30% 的行，扫描反而便宜）；统计信息过期导致估算失真；隐式转换/函数包裹让列无法 seek；查询列不在索引中且优化器认为回表不如扫描；表太小，扫描成本极低。要结合实际执行计划判断。

### 代码示例

```sql
-- 非覆盖：叶子只有 CustomerId + 聚集键，取 Total 需逐行回表
CREATE INDEX IX_Orders_Customer ON dbo.Orders (CustomerId);

SELECT OrderId, Total
FROM dbo.Orders
WHERE CustomerId = 42;   -- 计划中出现 Key Lookup
```

```sql
-- 覆盖：过滤列放键，输出列放 INCLUDE，消除回表
CREATE INDEX IX_Orders_Customer_Created
ON dbo.Orders (CustomerId, CreatedAt)
INCLUDE (Total);

SELECT CustomerId, CreatedAt, Total
FROM dbo.Orders
WHERE CustomerId = 42
ORDER BY CreatedAt DESC;  -- 计划为 Index Seek，无 Lookup、无 Sort
```

```sql
-- 唯一索引避免追加聚集键后缀；同时提供唯一约束
CREATE UNIQUE INDEX UX_Orders_OrderNo
ON dbo.Orders (OrderNo);
```

### 自查问答

**Q1：什么情况下应优先使用覆盖索引而不是添加新索引？**

解析：当同一个查询模式需要「按 A 过滤、取 B/C」时，先把 A 作为键、B/C 作为 INCLUDE，通常比另建索引更省空间，也减少写放大。覆盖查询还能避免排序与回表，往往一次 `Seek` 完成。

**Q2：为什么「给每个外键都建单列索引」不一定够？**

解析：外键索引能加速关联与父表删除时的检查，但业务查询常带「外键 + 时间/状态」组合过滤与排序。单列索引只能 seek 外键，其余条件变成残差过滤，命中后又大量回表。应按真实查询模式设计复合索引。

---

## 7.3 索引设计：复合索引与最左前缀

### 核心要点

**复合索引的能力由列顺序决定。** 对索引 `(a, b, c)`：

| 查询条件 | 能否 seek | 说明 |
|----------|----------|------|
| `a = ?` | 能 | 命中前导列 |
| `a = ? AND b = ?` | 能 | 连续前导列 |
| `a = ? AND b = ? AND c = ?` | 能 | 全部键列 |
| `b = ?` | 通常不能 | 跳过前导列，退化为扫描或残差过滤 |
| `a = ? AND c = ?` | 部分 | 只有 `a` 参与 seek，`c` 做残差 |

**等值列在前、范围列在后。** seek 在遇到范围条件后，其后的列无法再用于定位（只能做残差过滤）。所以 `(Status, CreatedAt)` 适合「状态等值 + 时间范围」，而 `(CreatedAt, Status)` 在时间范围查询中只能利用第一列。

**选择性（Selectivity）**：`不同值数 / 总行数`。选择性高的列（如订单号、用户 ID）过滤后剩余行少，适合靠前；`status`、`is_deleted` 这类低选择性列单独建索引收益有限，通常作为复合索引的前导列与其他条件搭配。

**排序与分组**：索引键顺序与 `ORDER BY` 一致时（方向也需考虑），可省掉 `Sort`；分组同理。但请注意，复合索引只能匹配一种排序方向组合，混合升降序需按需设计。

**写放大与维护成本**：每个索引在插入、更新、删除时都要同步维护，消耗 CPU、日志与 IO。索引不是免费的：多一个覆盖索引，换来读变快、写变慢、空间变大，并且优化器选择成本上升。

**过滤索引**：`CREATE INDEX ... WHERE IsDeleted = 0` 只包含部分行，适合「活跃数据少、历史数据多」的场景，但查询谓词必须与过滤条件兼容才能使用。

**未被使用的索引**：用 `sys.dm_db_index_usage_stats` 观察 seeks/scans/lookups 与 updates 的比例，长期零读取却持续写入的索引应评估删除。

**常见误区**：
- ❌ 认为 `(a, b)` 与 `(b, a)` 等价：能力完全不同。
- ❌ 把范围列放在复合索引前面：后面的等值列无法 seek。
- ❌ 每个查询都建一个索引：写放大、空间膨胀、优化器选择更多反而更慢。
- ❌ 只看索引数量，不看索引宽度：覆盖索引过宽与建多个索引可能同样昂贵。

### 深度问答

> **Q：为什么范围条件之后的列不能用于 seek？**

解析：B+ 树按「第一列、第二列……」的字典序排列。第一列取范围时，第二列在范围内并不单调，只有第一列确定后第二列才有序。因此范围列之后的条件只能逐行判断（残差），不能继续走树定位。设计时把范围列放最后。

> **Q：低选择性列是不是完全不该建索引？**

解析：不一定。若查询总是「低选择性列 + 高选择性列」组合，把它作为复合索引前导列仍可缩小 seek 范围；若单独查询大量返回行，优化器本就倾向扫描。关键是结合查询模式与命中比例，而不是机械地按选择性排序。

> **Q：如何判断某个索引该不该删？**

解析：看三件事：使用统计（长期零 seek/scan/lookup）、写开销（updates 高）、是否被其他索引的前导列覆盖（冗余索引）。删除前先在测试环境验证关键查询计划，并保留回滚脚本。统计信息在实例重启后重置，观察窗口要足够长。

### 代码示例

```sql
-- 等值在前、范围在后：状态等值 + 时间范围，输出列覆盖
CREATE INDEX IX_Orders_Status_Created
ON dbo.Orders (Status, CreatedAt)
INCLUDE (CustomerId, Total);

-- 可 seek：Status 等值定位，CreatedAt 范围在索引内完成
SELECT OrderId, CustomerId, Total
FROM dbo.Orders
WHERE Status = 'Paid'
  AND CreatedAt >= '2026-01-01';
```

```sql
-- 反例：跳过前导列，通常退化为 Index Scan 或扫描 + 残差
SELECT OrderId
FROM dbo.Orders
WHERE CreatedAt >= '2026-01-01';
```

```sql
-- 找出「只写不读」的候选索引（注意：统计在实例重启后清零）
SELECT
    OBJECT_NAME(i.object_id) AS TableName,
    i.name AS IndexName,
    s.user_seeks + s.user_scans + s.user_lookups AS Reads,
    s.user_updates AS Writes
FROM sys.indexes i
JOIN sys.dm_db_index_usage_stats s
  ON s.object_id = i.object_id
 AND s.index_id = i.index_id
WHERE OBJECTPROPERTY(i.object_id, 'IsUserTable') = 1
  AND s.user_seeks + s.user_scans + s.user_lookups = 0
  AND s.user_updates > 0;
```

### 自查问答

**Q1：复合索引 `(A, B)` 能服务 `WHERE B = ?` 吗？**

解析：通常不能有效 seek。B 单独在索引内部并不全局有序，优化器要么全索引扫描（比全表扫描略窄），要么直接扫描表。若 B 查询是高频模式，应另建以 B 为前导的索引，或调整索引顺序。

**Q2：为什么说「索引越多，写越慢」？**

解析：每次增删改都要在每个受影响的索引上维护 B+ 树：分裂页、写日志、更新统计。索引越多，单次写入的 IO、CPU 与日志量越大，锁持有时间也更长。读优化与写成本要按读写比权衡。

---

## 7.4 执行计划与索引失效

### 核心要点

**先看计划，再改 SQL。** 获取执行计划的方式：SSMS 的「实际执行计划」、`SET STATISTICS IO/TIME`、Query Store、`sys.dm_exec_query_stats` 等。实际计划包含**实际行数**，与预估行数对比，是发现统计信息问题的第一线索。

**关键算子**：

| 算子 | 含义 | 关注点 |
|------|------|--------|
| Table Scan / Clustered Index Scan | 扫描整表/整个聚集索引 | 是否本可 seek |
| Index Seek | 按 B+ 树定位 | 通常是好现象 |
| Index Scan | 扫描整个非聚集索引 | 可能比表扫描窄，但仍可能过量 |
| Key Lookup / RID Lookup | 回表取列 | 行数多时是主要成本 |
| Nested Loops / Hash Match / Merge Join | 连接方式 | 与行数、排序、内存相关 |
| Sort / Spool | 排序与缓存中间结果 | 能否由索引顺序消除 |

同时通读计划中的**预估行数与实际行数**：两者相差数量级，往往指向统计信息过期、参数嗅探或无法估算的表达式，这是「计划为什么差」的高频根因。

**索引失效的常见原因**：

| 类别 | 例子 | 修复方向 |
|------|------|----------|
| 隐式转换 | `INT` 列与 `NVARCHAR` 参数比较；`VARCHAR` 列与 `NVARCHAR` 参数比较 | 类型对齐；Unicode 列用 `NVARCHAR` |
| 函数包裹列 | `WHERE YEAR(CreatedAt) = 2026`、`WHERE UPPER(Name) = @n` | 改成范围条件或计算列 |
| 前导通配符 | `LIKE '%关键词%'` | 全文索引、倒排索引或搜索引擎 |
| 运算/表达式 | `WHERE Total * 1.13 > @x` | 把运算移到参数侧 |
| OR / NOT / `<>` | `WHERE A = 1 OR B = 2`、`WHERE Status <> 'X'` | 改 `UNION ALL`、`EXISTS` 或调整索引 |
| 低选择性 / 大比例命中 | 返回 40% 的行 | 扫描可能更优，别强行 seek |
| 统计信息过期 | 预估 1 行、实际百万行 | 更新统计信息 |
| 参数嗅探 | 同一语句有时快有时慢 | 重编译、`OPTIMIZE FOR`、拆分逻辑 |

**扫描不一定是坏计划。** 小表、返回大部分行、只读一遍的场景，扫描更便宜。判断标准是「逻辑读是否与实际需要匹配」，而不是「计划里有没有 Scan」。

**常见误区**：
- ❌ 看到 `Index Scan` 就断定要加索引：先看扫描行数与页数。
- ❌ 只看预估计划不看实际行数：估算错误常是根因。
- ❌ 用 `NOLOCK` 掩盖阻塞：换来脏读与漏读，问题没解决。
- ❌ 在列上套函数再比较：这是最常见的隐式失效。

### 深度问答

> **Q：为什么 .NET 传进来的字符串参数会让 `VARCHAR` 列索引失效？**

解析：`SqlParameter` 的 `string` 默认按 `NVARCHAR` 发送（`DbType.String`/`NVarChar`），而列是 `VARCHAR`。`NVARCHAR` 的数据类型优先级高于 `VARCHAR`，SQL Server 会把列转换成 `NVARCHAR` 再比较，谓词变成 `CONVERT_IMPLICIT(nvarchar(...), [Col]) = @p`——列被函数包裹，索引无法 seek，退化为扫描。修复：列改用 `NVARCHAR`（推荐，支持 Unicode），或参数显式指定 `DbType.AnsiString`。

> **Q：`WHERE YEAR(CreatedAt) = 2026` 为什么慢？怎么改？**

解析：函数作用在列上，SQL Server 必须逐行计算 `YEAR(...)` 后才能比较，无法利用 `CreatedAt` 上的索引。改为可搜索（SARGable）的区间：`CreatedAt >= '2026-01-01' AND CreatedAt < '2027-01-01'`。同理，`DATEDIFF`、`CAST`、字符串拼接都应移到参数侧。

> **Q：`OR` 条件为什么常导致无法 seek？**

解析：一个索引通常只按一种键顺序组织。`A = 1 OR B = 2` 需要两个不同的定位路径，单个索引无法同时高效满足；优化器可能选择扫描，或做「索引并集」。可把 `OR` 改写为两个查询 + `UNION ALL`，让每个分支各自 seek，再合并结果。

### 代码示例

```sql
-- 隐式转换：UserId 是 INT，参数按 NVARCHAR 传入
DECLARE @UserId NVARCHAR(20) = N'42';
SELECT UserId, Name
FROM dbo.Users
WHERE UserId = @UserId;
-- 实际谓词：CONVERT_IMPLICIT(nvarchar(20), [UserId]) = @UserId → 扫描
```

```sql
-- VARCHAR 列 + NVARCHAR 参数（.NET string 的默认行为）
-- 谓词变成 CONVERT_IMPLICIT(nvarchar(50), [OrderNo]) = @p0
-- 修复：列使用 NVARCHAR，或参数显式 AnsiString
```

```sql
-- 函数包裹列 → 改为范围条件
SELECT OrderId FROM dbo.Orders
WHERE CreatedAt >= '2026-01-01'
  AND CreatedAt <  '2027-01-01';
```

```sql
-- 定位高开销语句（按总耗时与平均逻辑读排序）
SELECT TOP 20
    qs.execution_count,
    qs.total_elapsed_time / qs.execution_count / 1000.0 AS AvgElapsedMs,
    qs.total_logical_reads / qs.execution_count AS AvgLogicalReads,
    SUBSTRING(
        t.text,
        qs.statement_start_offset / 2 + 1,
        (CASE qs.statement_end_offset
            WHEN -1 THEN DATALENGTH(t.text)
            ELSE qs.statement_end_offset
         END - qs.statement_start_offset) / 2 + 1) AS StatementText
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) t
ORDER BY qs.total_elapsed_time DESC;
```

### 自查问答

**Q1：实际执行计划里「预估 1 行、实际 10 万行」说明什么？**

解析：基数估算严重偏低，常见于统计信息过期、参数嗅探、表变量无统计信息、或使用了无法估算的表达式。估算错误会连带选错连接方式、内存授予、并行度与索引，是「计划差」的高发根因。

**Q2：为什么说「扫描不一定差，seek 不一定好」？**

解析：扫描的顺序 IO 吞吐高，返回大部分行时成本可能低于大量随机回表；反之，强制 seek 后逐行 lookup 可能更慢。判断依据是逻辑读、命中比例与数据分布，而不是算子名称本身。

---

## 7.5 统计信息与参数嗅探

### 核心要点

**优化器是「基于成本」的估算器。** 它不执行查询，而是依靠统计信息估算每个算子的行数与代价，再选择计划。统计信息的核心是**直方图**（按值分布分桶，最多 200 步）与**密度**（平均重复度）。数据分布变化后统计信息若未更新，估算就失真。

**统计信息什么时候更新**：默认在数据变化超过阈值时自动更新。旧阈值约为「500 行 + 表的 20%」，大表很难触发；SQL Server 2016 起对大表采用动态阈值（随行数增长的平方根比例），明显降低漏更新概率。仍建议对关键大表安排定期维护。

**参数嗅探（Parameter Sniffing）**：存储过程或参数化查询首次编译时，优化器会「嗅探」当时的参数值，据此生成计划并缓存。若后续传入的参数分布差异很大（例如个别状态占了 80% 的行），缓存计划可能对新参数极差——表现为**同一语句有时毫秒级、有时秒级**。

**信号识别**：同一语句耗时波动大；实际行数与预估行数相差数量级；不同参数值计划不同但在缓存中只保留一份。可以在 `sys.dm_exec_cached_plans`、Query Store 中对比不同参数下的计划。

**应对手段**（按侵入性从低到高）：
1. 更新统计信息（`UPDATE STATISTICS`）；
2. 局部重编译 `OPTION (RECOMPILE)`（适合执行不频繁、参数差异大的语句）；
3. `OPTION (OPTIMIZE FOR (@p = UNKNOWN))` 或指定典型值；
4. 拆分存储过程逻辑，让不同分支各自拥有计划；
5. 计划指南（Plan Guide）或 Query Store 强制计划；
6. SQL Server 2017+ 的自适应查询处理（交错执行、内存授予反馈等）。

**表变量 vs 临时表**：SQL Server 2019 之前，表变量没有统计信息，优化器通常按 1 行估算，容易产生差计划；临时表有统计信息。2019 引入表变量延迟编译，改善但仍不等同于临时表。小结果集用表变量，参与复杂连接或行数不可控时优先临时表。

**常见误区**：
- ❌ 认为「自动更新统计」覆盖所有场景：大表阈值、采样率、维护窗口都会影响。
- ❌ 给所有过程无脑加 `RECOMPILE`：编译开销、CPU 上升，且失去计划复用。
- ❌ 把表变量当临时表用：行数估算错误可能引发内存授予不足与糟糕连接。
- ❌ 只看一次执行快就认为没问题：参数嗅探的故障是「条件触发」的。

### 深度问答

> **Q：参数嗅探为什么是「设计特性」而不是 bug？**

解析：复用计划能省编译 CPU、稳定性能，大多数语句的参数分布相似，嗅探出的计划通用。问题只出现在「分布高度倾斜 + 复用同一计划」的组合。因此修复应针对具体语句，而不是全局禁用计划缓存。

> **Q：`OPTION (RECOMPILE)` 与 `OPTIMIZE FOR UNKNOWN` 怎么选？**

解析：`RECOMPILE` 每次执行都针对当前参数重新编译，计划最贴合，但牺牲编译开销与计划复用；适合低频、参数差异大、编译成本可接受的语句。`OPTIMIZE FOR UNKNOWN` 用平均密度估算，计划稳定但对极端值不够精确；适合高频、无法承受频繁编译的场景。结合 Query Store 观察效果再定。

> **Q：为什么大表统计信息「看起来更新了」但估算仍不准？**

解析：可能是采样比例低（`rows_sampled` 远小于 `rows`），直方图没有覆盖倾斜值；也可能统计信息被更新，但查询使用了无法估算的表达式或表变量。需要检查 `sys.dm_db_stats_properties` 的 `last_updated`、`rows_sampled`、`steps`，必要时 `FULLSCAN` 更新关键表。

### 代码示例

```sql
-- 全扫描更新关键表统计，消除采样误差
UPDATE STATISTICS dbo.Orders WITH FULLSCAN;

-- 查看统计信息的更新时间、采样行数与直方图步数
SELECT
    s.name AS StatsName,
    sp.last_updated,
    sp.rows,
    sp.rows_sampled,
    sp.steps
FROM sys.stats s
CROSS APPLY sys.dm_db_stats_properties(s.object_id, s.stats_id) sp
WHERE s.object_id = OBJECT_ID('dbo.Orders');
```

```sql
-- 参数嗅探场景：状态分布倾斜时，缓存计划可能不适合所有参数
CREATE OR ALTER PROCEDURE dbo.GetOrdersByStatus
    @Status VARCHAR(20)
AS
BEGIN
    SELECT OrderId, Total
    FROM dbo.Orders
    WHERE Status = @Status
    OPTION (RECOMPILE);   -- 低频且参数差异大时可用
END;
```

```sql
-- 用典型值替代嗅探，保持计划稳定
SELECT OrderId, Total
FROM dbo.Orders
WHERE Status = @Status
OPTION (OPTIMIZE FOR (@Status = 'Paid'));
```

### 自查问答

**Q1：为什么同一存储过程「有时快有时慢」？**

解析：典型参数嗅探。首次编译基于某一参数生成计划并被缓存，后续参数若分布差异大（命中行数相差几个数量级），就会沿用不合适的计划。用实际执行计划对比预估/实际行数即可确认，再按需重编译或固定参数估算。

**Q2：表变量为什么可能产生差计划？**

解析：2019 之前表变量没有统计信息，优化器按固定小行数（通常 1 行）估算，导致连接方式、内存授予、并行度判断失真。行数较大或参与复杂连接时改用临时表，或升级到支持表变量延迟编译的版本并验证效果。

---

## 7.6 锁、阻塞与隔离级别

### 核心要点

**锁是隔离的实现，隔离级别是业务契约。** SQL Server 通过锁（或多版本）协调并发访问，锁有两个维度：**模式**与**粒度**。

| 锁模式 | 含义 |
|--------|------|
| S（共享） | 读锁，多个事务可同时持有 |
| X（排他） | 写锁，独占 |
| U（更新） | 更新前的过渡锁，防止锁转换死锁 |
| IS / IX / SIX | 意图锁，标记下层已有锁，用于层级检查 |

粒度包括行（RID/KEY）、页、区、表。锁粒度由优化器与资源竞争动态选择；当一个语句在单表上获取的锁超过阈值（约 5000 个）时，会触发**锁升级**为表锁，可能瞬间放大阻塞。

**隔离级别对照**：

| 级别 | 脏读 | 不可重复读 | 幻读 | 读与写 |
|------|------|-----------|------|--------|
| Read Uncommitted | 可能 | 可能 | 可能 | 读不申请 S 锁 |
| Read Committed（默认） | 禁止 | 可能 | 可能 | S 锁语句结束即释放 |
| Repeatable Read | 禁止 | 禁止 | 可能 | S 锁持有到事务结束 |
| Serializable | 禁止 | 禁止 | 禁止 | 范围锁（Key-Range） |
| Snapshot | 禁止 | 禁止（事务级一致） | 禁止 | 读旧版本，不阻塞写 |

**阻塞与死锁不同**：阻塞是「等」，是并发下的正常现象；死锁是「环」，彼此等待对方释放，必须由数据库打破。**长事务是阻塞的头号来源**：事务越长，锁持有越久，阻塞链越长，日志与版本存储也持续增长。

**Snapshot / RCSI 的取舍**：开启 `READ_COMMITTED_SNAPSHOT` 后，读使用行版本，读写互不阻塞，适合读多写少、易发生读写阻塞的系统；代价是 tempdb 行版本存储增长、更新冲突（错误 3960）需要重试、以及额外的版本清理开销。

**排查工具**：`sys.dm_exec_requests` 看阻塞链（`blocking_session_id`）、`sys.dm_tran_locks` 看锁、`sys.dm_os_wait_stats` 看等待类型（`LCK_M_X` 等锁等待、`PAGEIOLATCH_*` 磁盘等待）、扩展事件会话 `system_health` 捕获死锁图。

**`NOLOCK` / `READ UNCOMMITTED` 的坑**：可能出现脏读、漏读（页拆分期间）、重复读，甚至读取不一致的页数据。它适合「允许近似结果」的报表，不应作为解决阻塞的默认手段。

**常见误区**：
- ❌ 认为默认的 Read Committed 就不会阻塞：写锁仍会阻塞读，读锁也会短暂阻塞写。
- ❌ 用 `NOLOCK` 掩盖长事务：根因是事务太长或扫描太多行。
- ❌ 认为锁升级只在大批量操作发生：阈值按语句级锁数，偶发也会触发。
- ❌ 把阻塞当死锁处理：先看等待链是「链」还是「环」。

### 深度问答

> **Q：Read Committed 下，查询为什么还会被阻塞？**

解析：RC 只保证不脏读，读操作仍会申请 S 锁（拿到即用、语句结束释放）。若目标行正被未提交事务持有 X 锁，读就必须等待。阻塞的根因通常是写事务过长、更新范围过大，或缺少索引导致扫描并锁定大量行。

> **Q：快照隔离能彻底消灭阻塞吗？**

解析：只能消除**读写之间**的阻塞。写写之间仍然互斥；快照还可能因更新冲突抛出 3960，需要业务重试。此外行版本存放在 tempdb，长事务会拖住版本清理，导致 tempdb 膨胀。它是缓解手段，不是银弹。

> **Q：锁升级为什么会突然造成大面积阻塞？**

解析：单语句在单表获取的锁超过阈值后，SQL Server 会把大量细粒度锁合并为表级 X 锁以节省内存。原本只锁几百行的操作瞬间锁整表，其他会话全部排队。缓解方式包括缩小批处理规模、优化索引减少扫描行数、或评估是否调整升级行为。

### 代码示例

```sql
-- 当前阻塞链：谁在等谁
SELECT
    r.session_id,
    r.blocking_session_id,
    r.wait_type,
    r.wait_time / 1000.0 AS WaitSeconds,
    r.status,
    t.text AS SqlText
FROM sys.dm_exec_requests r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.blocking_session_id <> 0;
```

```sql
-- 查看锁的持有与等待（row/page 级资源通过 hobt_id 关联分区）
SELECT
    l.request_session_id,
    l.resource_type,
    l.request_mode,
    l.request_status,
    OBJECT_NAME(p.object_id) AS TableName
FROM sys.dm_tran_locks l
LEFT JOIN sys.partitions p
  ON p.hobt_id = l.resource_associated_entity_id
WHERE l.resource_database_id = DB_ID();
```

```sql
-- 开启快照隔离（读不阻塞写）
ALTER DATABASE Sales SET ALLOW_SNAPSHOT_ISOLATION ON;

-- 切换 RCSI 通常需要短暂独占数据库（可使用 WITH ROLLBACK IMMEDIATE，
-- 但会回滚其他活动事务），应在维护窗口执行
ALTER DATABASE Sales SET READ_COMMITTED_SNAPSHOT ON;
```

### 自查问答

**Q1：阻塞和死锁的本质区别是什么？**

解析：阻塞是单向等待，等待方在对方释放后继续，属于正常并发；死锁是循环等待，双方都无法前进，数据库必须选择牺牲一个（1205）。阻塞只需优化事务与索引，死锁需要打破环路：统一访问顺序、缩短事务、减少锁范围。

**Q2：为什么不推荐用 `WITH (NOLOCK)` 解决报表阻塞？**

解析：它绕过共享锁，换来脏读、漏读、重复读与页拆分期间的不一致读。报表看似「快了」，但可能算出错误数字。正确方向是读写分离、快照隔离、报表走只读副本，或缩短写事务。

---

## 7.7 死锁与事务陷阱

### 核心要点

**死锁的四个必要条件**：互斥、占有并等待、不可剥夺、循环等待。数据库无法预防全部死锁，只能检测并牺牲代价较小的会话（错误 1205），由应用重试。

**常见死锁模式**：

| 模式 | 成因 |
|------|------|
| 交叉更新顺序 | 事务 A 先更新行 1 再行 2，事务 B 相反 |
| 范围锁交叉 | 缺少索引导致扫描并锁定大量行/页 |
| 外键检查 | 更新子表时检查父表，与父表更新交叉 |
| 书签查找升级 | 大量 Key Lookup 使锁从行升级到页/表 |
| 索引维护 | 不同语句以不同顺序更新同一批索引 |

**规避原则**：统一访问顺序（如按主键升序处理）、缩短事务（把非数据库操作移出事务）、减少锁范围（索引避免扫描）、必要时使用快照隔离、在应用层捕获死锁并退避重试。

**捕获与分析**：默认扩展事件会话 `system_health` 会记录死锁图；也可开启 `xml_deadlock_report`。死锁图会显示两个会话各自的语句、锁资源与等待关系，是定位根因的直接证据。

**嵌套事务的真相**：SQL Server 没有「独立的内层事务」。`BEGIN TRAN` 嵌套只增加 `@@TRANCOUNT`；内层 `COMMIT` 仅减少计数，不真正提交；任意层 `ROLLBACK` 会回滚整个事务（除非使用保存点 `SAVE TRANSACTION`）。EF Core 的 `SaveChanges`、显式事务与 `TransactionScope` 组合时，要清楚谁在控制提交边界。

**事务与日志**：长事务阻止日志截断，`FULL` 恢复模式下若无日志备份，日志会持续增长；大事务还会让回滚耗时、版本存储膨胀。大批量操作应分批提交。

**分布式事务**：跨库/跨资源依赖 MSDTC，成本高、故障面大。优先用本地事务 + Outbox/最终一致性（见第五章）替代，只在确实需要强一致且范围可控时使用分布式事务。

**常见误区**：
- ❌ 用 `TRY/CATCH` 捕获后不重试死锁：1205 是「可重试」错误。
- ❌ 认为内层 `COMMIT` 已提交：外层回滚会全部撤销。
- ❌ 在事务里做 HTTP 调用、文件 IO、`Task.Delay`：锁被长时间持有。
- ❌ `TransactionScope` 异步代码未开启 `TransactionScopeAsyncFlowOption.Enabled`：事务不随异步流传递。
- ❌ 用 `XACT_ABORT OFF` 吞掉部分错误：状态可能已不一致。

### 深度问答

> **Q：死锁为什么选择「牺牲一个」而不是都等待？**

解析：循环等待没有自然解，继续等待只会永久挂起。数据库的死锁监视器周期性检测等待图，发现环后选择回滚代价最小的会话（通常是已做工作少、日志量小的一方），让其余会话继续。应用应把 1205 当作瞬时错误重试。

> **Q：嵌套事务里，内层回滚为什么会让外层也失败？**

解析：SQL Server 只有一个真实事务，`@@TRANCOUNT` 只是嵌套计数。内层 `ROLLBACK` 会把整个事务回滚并把计数清零，外层再 `COMMIT` 会报「没有对应 BEGIN TRAN」。需要局部回滚时用 `SAVE TRANSACTION` + `ROLLBACK TRANSACTION 保存点名`。

> **Q：如何避免「更新一批数据」引发的死锁？**

解析：核心是让并发事务以相同顺序访问相同资源：按主键排序后分批更新；用一条集合式 `UPDATE` 代替应用层循环逐行更新；确保过滤条件走索引，避免扫描扩大锁范围；控制批大小，减少锁升级。应用层再加死锁重试作为兜底。

### 代码示例

```sql
-- 死锁根因示例：两个事务以相反顺序更新同一批行
-- 会话 1
BEGIN TRAN;
UPDATE dbo.Accounts SET Balance = Balance - 100 WHERE Id = 1;
UPDATE dbo.Accounts SET Balance = Balance + 100 WHERE Id = 2;
COMMIT;

-- 会话 2（相反顺序）可能与会话 1 形成环
BEGIN TRAN;
UPDATE dbo.Accounts SET Balance = Balance - 50 WHERE Id = 2;
UPDATE dbo.Accounts SET Balance = Balance + 50 WHERE Id = 1;
COMMIT;
```

```sql
-- 嵌套事务：内层提交不真正提交，外层回滚全部撤销
BEGIN TRAN;                 -- @@TRANCOUNT = 1
    INSERT INTO dbo.Log(Message) VALUES ('outer');
    BEGIN TRAN;             -- @@TRANCOUNT = 2
        INSERT INTO dbo.Log(Message) VALUES ('inner');
    COMMIT;                 -- @@TRANCOUNT = 1，尚未真正提交
ROLLBACK;                   -- 两条记录全部回滚
```

```sql
-- 局部回滚：使用保存点
BEGIN TRAN;
SAVE TRANSACTION BeforeChild;
BEGIN TRY
    INSERT INTO dbo.Child(ParentId) VALUES (1);
END TRY
BEGIN CATCH
    ROLLBACK TRANSACTION BeforeChild;  -- 仅回滚到保存点
END CATCH
COMMIT;
```

```csharp
// 死锁牺牲者（1205）属于可重试错误：退避重试
private const int DeadlockVictim = 1205;

public async Task<T> ExecuteWithRetryAsync<T>(
    Func<CancellationToken, Task<T>> action,
    CancellationToken ct)
{
    for (var attempt = 1; ; attempt++)
    {
        try
        {
            return await action(ct);
        }
        catch (SqlException ex) when (ex.Number == DeadlockVictim && attempt < 3)
        {
            await Task.Delay(TimeSpan.FromMilliseconds(50 * attempt), ct);
        }
    }
}
```

```csharp
// TransactionScope 用于异步代码时必须开启异步流
using var scope = new TransactionScope(
    TransactionScopeOption.Required,
    new TransactionOptions { IsolationLevel = IsolationLevel.ReadCommitted },
    TransactionScopeAsyncFlowOption.Enabled);

await using var db = new SalesDbContext();
await db.SaveChangesAsync(ct);

scope.Complete();
```

### 自查问答

**Q1：死锁错误 1205 应该怎么处理？**

解析：视为瞬时故障，在应用层做有限次退避重试（有上限、有总超时）。同时从死锁图定位根因：是否访问顺序不一致、事务过长、缺索引导致范围锁。重试是兜底，不是修复。

**Q2：为什么要把 HTTP 调用移出数据库事务？**

解析：事务期间锁一直被持有，网络抖动、下游超时会把锁持有时间放大到秒级甚至更久，引发大面积阻塞与死锁。正确做法是「先做外部调用、再开短事务写库」，或用 Outbox 模式解耦。

---

## 7.8 查询写法：SARGable、分页与批量

### 核心要点

**SARGable（Search ARGument able）**：谓词能让优化器转化为索引查找。原则是**让列保持「裸」**——不套函数、不做运算、类型与参数一致、不做前导模糊。可搜索的写法把计算放在参数侧：

| 不可搜索 | 可搜索 |
|----------|--------|
| `WHERE YEAR(d) = 2026` | `WHERE d >= '2026-01-01' AND d < '2027-01-01'` |
| `WHERE UPPER(Name) = @n` | 存规范化列或使用不区分大小写排序规则 |
| `WHERE Total * 1.13 > @x` | `WHERE Total > @x / 1.13`（注意精度） |
| `WHERE Name LIKE '%张%'` | 全文索引 / 搜索引擎 |
| `WHERE CAST(Id AS VARCHAR) = @s` | 参数转为 `INT` 再比较 |

**分页**：`OFFSET/FETCH`（SQL Server 2012+）写起来简单，但 `OFFSET n` 要先扫描并丢弃前 n 行，页码越深越慢，且数据变动时结果可能漂移。**键集分页（Keyset Pagination）** 用上一页最后一行的排序键作游标，`WHERE` 直接 seek，代价与页码无关，适合无限滚动与大数据量场景。

**排序确定性**：分页排序键必须唯一（通常是「业务排序键 + 主键」），否则相同值的行顺序不稳定，导致重复或漏行。

**集合思维**：游标、应用层循环逐行处理会把一个集合操作拆成 N 次往返，放大锁与 IO。能用一条集合式 `UPDATE/DELETE/INSERT ... SELECT` 完成的，不要用循环；确实要分批时，用 `TOP (n)` 循环并控制批大小。

**`SELECT *` 的代价**：传输多余列、阻止覆盖索引、schema 变更时行为改变。只取需要的列。

**存在性判断**：用 `EXISTS` 而非 `COUNT(*)`；`COUNT(*)` 要统计全部匹配行，`EXISTS` 找到第一行即可短路。

**批量写入**：`SqlBulkCopy`、表值参数（TVP）、EF Core 的 `AddRange`（自动分批）与 `ExecuteUpdate/Delete`（EF Core 7+）能显著降低往返。超大 `IN` 列表在较新的 EF Core 中会被参数化为 JSON 数组（SQL Server 2016+ `OPENJSON`），但仍应控制列表规模。

**临时表 vs 表变量**：小结果集、无统计需求用表变量；参与复杂连接、行数不可控、需要统计信息时用临时表。临时表还会在 tempdb 产生日志与 IO，注意索引与清理。

**`MERGE` 慎用**：语法简洁但存在并发与已知缺陷风险，复杂场景优先「先查后改 + 唯一约束兜底」或明确加锁提示。

**常见误区**：
- ❌ 用 `OFFSET` 做深分页并认为加索引就能解决：扫描丢弃的成本仍在。
- ❌ 认为 `EXISTS` 一定比 `IN` 快：取决于子查询与 NULL 语义，但存在性判断优先 `EXISTS`。
- ❌ 大批量删除一条语句完成：大事务、锁升级、日志暴涨。
- ❌ 用 `TOP` 却不加确定性排序：返回的行不确定。

### 深度问答

> **Q：键集分页为什么比 `OFFSET` 快？**

解析：`OFFSET n` 必须定位并跳过前 n 行，n 越大工作量越大；键集分页把「上一页最后一行」作为起点，直接从索引的对应位置 seek，读取固定页数，与页码无关。它要求排序键稳定且唯一，并且不能随意跳页。

> **Q：为什么大批量删除要分批？**

解析：单条大删除会持有大量锁（可能升级为表锁）、生成巨量日志、长时间阻塞，失败时回滚同样昂贵。分批 `DELETE TOP (n)` 循环把大事务拆成小事务，锁范围与日志峰值可控，失败也只影响一批。

> **Q：`COUNT(*)` 与 `EXISTS` 在判断存在性时差别在哪？**

解析：`COUNT(*)` 需要遍历所有匹配行才能给出准确计数；`EXISTS` 只要找到第一条就返回，可能提前结束扫描。只关心「有没有」时用 `EXISTS`，需要总数时才 `COUNT`。

### 代码示例

```sql
-- 深分页：OFFSET 越大，扫描丢弃的行越多
SELECT OrderId, CreatedAt
FROM dbo.Orders
ORDER BY CreatedAt DESC, OrderId DESC
OFFSET 100000 ROWS FETCH NEXT 20 ROWS ONLY;
```

```sql
-- 键集分页：用上一页最后一行的排序键定位，走索引且代价稳定
SELECT TOP (20) OrderId, CreatedAt
FROM dbo.Orders
WHERE CreatedAt < @LastCreatedAt
   OR (CreatedAt = @LastCreatedAt AND OrderId < @LastOrderId)
ORDER BY CreatedAt DESC, OrderId DESC;
```

```sql
-- 分批删除：控制锁范围与日志峰值
WHILE 1 = 1
BEGIN
    DELETE TOP (5000)
    FROM dbo.AuditLogs
    WHERE CreatedAt < DATEADD(DAY, -180, SYSUTCDATETIME());

    IF @@ROWCOUNT < 5000 BREAK;

    WAITFOR DELAY '00:00:00.050';
END
```

```sql
-- 存在性判断：找到一行即短路
IF EXISTS (SELECT 1 FROM dbo.Orders WHERE CustomerId = @CustomerId)
BEGIN
    -- ...
END
```

### 自查问答

**Q1：为什么给 `WHERE YEAR(CreatedAt) = 2026` 加索引仍然慢？**

解析：函数作用在列上，索引按 `CreatedAt` 原值排序，无法直接匹配 `YEAR(...)` 的结果。必须改成 `CreatedAt` 的区间条件，让列以原值参与 seek；若确需按年聚合，可用计算列 + 索引，或预聚合。

**Q2：深分页数据变动时为什么会出现重复/漏行？**

解析：`OFFSET` 依赖「从当前结果集的第 n 行开始」，插入/删除会改变行位置，同一页可能重复或跳过。键集分页以稳定的排序键（含唯一键）为游标，避免了位置偏移问题，但也不支持任意跳页。

---

## 7.9 表设计与 EF Core 数据访问

### 核心要点

**主键与聚集键设计**：优先使用窄、稳定、递增的键（`INT`/`BIGINT IDENTITY`）。随机 GUID 会造成页分裂与碎片，且宽键拖累所有非聚集索引；分布式场景可用顺序 GUID（`NEWSEQUENTIALID()` 或应用侧生成有序 GUID），但要接受键宽带来的索引膨胀。主键是业务标识还是技术标识要分开：业务单号加唯一约束，外部不暴露自增键时可另设 `Guid` 公共标识。

**数据类型**：最小够用。金额用 `DECIMAL(18,2)` 而非 `FLOAT`；时间用 `DATETIME2`（精度可控，范围更大）；Unicode 文本用 `NVARCHAR`；避免把 `(MAX)` 用在普通列；状态用短 `VARCHAR` 或 `TINYINT` 并加约束。

**约束即契约**：主键、外键、唯一约束、`CHECK` 约束把数据完整性放到数据库层；软删除用 `IsDeleted` 列 + 过滤索引，查询统一附带条件，避免遗忘。

**乐观并发**：用 `ROWVERSION` 列作为并发令牌，更新时带上版本条件，影响 0 行即冲突。EF Core 用 `[Timestamp]`/`IsRowVersion()` 自动映射并抛 `DbUpdateConcurrencyException`。相比悲观锁，它不长时间持有数据库锁，适合 Web 场景。

**DbContext 生命周期**：默认 `Scoped`（每请求一个），**非线程安全**，不能跨线程共享，也不能当单例长期持有。后台服务用 `IDbContextFactory<T>` 按需创建短生命周期上下文。

**EF Core 数据访问要点**：
- 只读查询用 `AsNoTracking()`，减少状态管理与内存；
- 用投影（`Select`）只取需要的列，天然避免 N+1 与多余传输；
- 集合导航按需 `Include`，多个集合考虑 `AsSplitQuery()` 避免笛卡尔爆炸；
- 批量更新/删除用 `ExecuteUpdateAsync`/`ExecuteDeleteAsync`，避免先加载再逐条保存；
- 用 `ToQueryString()` 查看生成的 SQL，`EnableSensitiveDataLogging` 仅在开发环境；
- 连接串配置重试（`EnableRetryOnFailure`）与命令超时；
- 参数化是默认行为，不要用字符串拼接 SQL；原始 SQL 也必须参数化。

**连接池**：ADO.NET 默认最大 100 个连接；连接泄漏（未释放）与长事务会耗尽池并表现为超时。`DbContext` 的 `Dispose` 会归还连接，务必使用 `using/await using`。

**常见误区**：
- ❌ 把 `DbContext` 注入为 Singleton 或在并发任务中共享：状态错乱、连接竞争。
- ❌ 用 `ToList()` 后再在内存里过滤：把全表拉到应用层。
- ❌ 只读页面也开启跟踪：无谓的内存与 CPU 开销。
- ❌ 用 `Contains` 传入上万 ID：参数膨胀、计划退化，改用临时表/TVP 或分批。
- ❌ 依赖数据库自增键做业务主键：迁移、合并、外部暴露都会受限。

### 深度问答

> **Q：为什么 Web 应用常用乐观并发而不是 `SELECT ... FOR UPDATE` 式的悲观锁？**

解析：悲观锁在读取到提交期间一直持有锁，Web 请求链路长、用户思考时间不可控，锁会被长时间占用，吞吐急剧下降甚至死锁。乐观并发只在校验时比较版本，冲突时由应用重试或提示用户，锁持有时间极短。

> **Q：EF Core 的 N+1 是怎么产生的？怎么从 SQL 层确认？**

解析：访问集合导航属性且未预加载时，EF 会为每个父实体再发一条查询。用日志/拦截器统计一次请求的 SQL 条数，若与集合大小成正比即是 N+1；`ToQueryString()` 也能看到生成的语句。修复用 `Include`、投影或分批预加载。

> **Q：`AsNoTracking` 什么时候不能用？**

解析：需要 EF 跟踪实体状态并在同一上下文内更新时不能用（否则更新不会生效或需手动 `Attach`）。典型只读 DTO 查询、报表、列表页适合 `AsNoTracking`；写完立即读同一实体、需要变更追踪的场景保持跟踪。

### 代码示例

```sql
-- 表设计：窄聚集键 + 并发令牌 + 业务唯一约束 + 组合索引
CREATE TABLE dbo.Orders (
    OrderId    BIGINT IDENTITY(1,1) NOT NULL
        CONSTRAINT PK_Orders PRIMARY KEY CLUSTERED,
    OrderNo    VARCHAR(32) NOT NULL,
    CustomerId INT NOT NULL,
    Status     VARCHAR(20) NOT NULL,
    Total      DECIMAL(18,2) NOT NULL,
    CreatedAt  DATETIME2(3) NOT NULL
        CONSTRAINT DF_Orders_CreatedAt DEFAULT SYSUTCDATETIME(),
    RowVersion ROWVERSION NOT NULL,
    CONSTRAINT FK_Orders_Customers
        FOREIGN KEY (CustomerId) REFERENCES dbo.Customers(CustomerId),
    CONSTRAINT CK_Orders_Total CHECK (Total >= 0)
);

CREATE UNIQUE INDEX UX_Orders_OrderNo ON dbo.Orders (OrderNo);
CREATE INDEX IX_Orders_Customer_Created ON dbo.Orders (CustomerId, CreatedAt);
```

```csharp
public sealed class Order
{
    public long OrderId { get; set; }
    public string OrderNo { get; set; } = string.Empty;
    public int CustomerId { get; set; }
    public string Status { get; set; } = string.Empty;
    public decimal Total { get; set; }
    public DateTime CreatedAt { get; set; }

    [Timestamp]                       // 映射 ROWVERSION，作为乐观并发令牌
    public byte[]? RowVersion { get; set; }
}
```

```csharp
// 只读查询：不跟踪 + 投影，避免 N+1 与多余列
var items = await db.Orders
    .AsNoTracking()
    .Where(o => o.CustomerId == customerId)
    .OrderByDescending(o => o.CreatedAt)
    .Select(o => new OrderListItem(o.OrderId, o.Status, o.Total, o.CreatedAt))
    .Take(20)
    .ToListAsync(ct);
```

```csharp
// 批量更新：翻译为单条 UPDATE，不加载实体
await db.Orders
    .Where(o => o.Status == "Pending" && o.CreatedAt < cutoff)
    .ExecuteUpdateAsync(s => s.SetProperty(o => o.Status, "Timeout"), ct);
```

```csharp
// 并发冲突：影响 0 行时抛异常，由业务决定重试或提示
try
{
    await db.SaveChangesAsync(ct);
}
catch (DbUpdateConcurrencyException ex)
{
    foreach (var entry in ex.Entries)
    {
        await entry.ReloadAsync(ct);
    }
}
```

```csharp
// 连接串：瞬时故障重试与命令超时
builder.Services.AddDbContext<SalesDbContext>(options =>
    options.UseSqlServer(connectionString, sql =>
    {
        sql.EnableRetryOnFailure(maxRetryCount: 3);
        sql.CommandTimeout(30);
    }));
```

### 自查问答

**Q1：为什么推荐 `ROWVERSION` 做乐观并发，而不是比较 `UpdatedAt` 时间戳？**

解析：时间精度可能不足（同一时刻多次更新无法区分），且时间可被时钟回拨或应用误写。`ROWVERSION` 由数据库在行变更时自动递增，能精确检测任何修改，语义可靠。

**Q2：`AsNoTracking` 与 `AsSplitQuery` 分别解决什么问题？**

解析：`AsNoTracking` 关闭变更跟踪，降低只读查询的内存与 CPU；`AsSplitQuery` 把多个集合 `Include` 拆成多条 SQL，避免笛卡尔积导致的结果集爆炸。两者可组合使用，但拆查询会增加往返次数，需要权衡。

---

## 7.10 本章综合自测

> 用法：让 Claude「用这一节抽查我，我答，你点评」。
> 先自己答，再看参考解析。

### A 组 · 存储与索引

**A1. 为什么「聚集索引的叶子就是数据行」意味着一张表只能有一个聚集索引？**
> 数据只能按一种顺序物理组织，多个聚集索引等于数据多份副本。需要多种访问顺序时，用非聚集索引 + 覆盖/回表。

**A2. 什么是覆盖索引？键列和 `INCLUDE` 列的分工是什么？**
> 查询所需列全在索引中，无需回表。过滤、排序、连接列放键；仅输出列放 `INCLUDE`，不改变 seek 能力但可消除 Lookup。

**A3. 复合索引 `(Status, CreatedAt)`，查询只带 `CreatedAt` 范围，会发生什么？**
> 跳过前导列，通常无法 seek，退化为索引扫描或表扫描 + 残差过滤。高频查询应调整索引顺序或另建索引。

**A4. 随机 GUID 主键为什么慢？**
> 随机插入导致页分裂与碎片、页密度下降；宽键还会被追加到所有非聚集索引，放大页数与逻辑读。用顺序键或有序 GUID。

### B 组 · 执行计划与统计信息

**B1. 为什么 `NVARCHAR` 参数查询 `VARCHAR` 列会索引失效？**
> 类型优先级使列被 `CONVERT_IMPLICIT(nvarchar, col)` 包裹，列不再「裸」，无法 seek。列改 `NVARCHAR` 或参数显式 `AnsiString`。

**B2. 「预估 1 行、实际 10 万行」说明什么？怎么处理？**
> 基数估算严重错误。检查统计信息是否过期/采样不足、是否参数嗅探、是否使用表变量；更新统计、重编译或调整写法。

**B3. 参数嗅探的典型症状与三种应对手段？**
> 同一语句耗时波动大、不同参数共用差计划。手段：`OPTION (RECOMPILE)`、`OPTIMIZE FOR`（含 UNKNOWN）、拆分过程/计划指南，辅以更新统计。

**B4. 执行计划里有 `Index Scan`，是否一定需要优化？**
> 不一定。小表、返回大部分行、顺序扫描更便宜时是合理选择。看逻辑读、命中比例与实际行数，而不是算子名称。

### C 组 · 锁、事务与死锁

**C1. Read Committed 下读操作为什么还会阻塞？**
> 读仍申请 S 锁，若目标行被未提交事务持有 X 锁就必须等待。根因常是长事务、大范围更新或缺索引导致扫描锁定大量行。

**C2. 死锁与阻塞的区别？1205 应该怎么处理？**
> 阻塞是单向等待，死锁是循环等待。1205 是死锁牺牲者，属于可重试错误：有限次退避重试，并从死锁图修复访问顺序/事务长度/索引。

**C3. 嵌套事务里内层 `COMMIT` 与 `ROLLBACK` 各有什么效果？**
> 内层 `COMMIT` 只减少 `@@TRANCOUNT`，不真正提交；任意层 `ROLLBACK` 回滚整个事务。局部回滚用 `SAVE TRANSACTION` + 回滚保存点。

**C4. 快照隔离解决了什么，又带来什么代价？**
> 解决读写互阻；代价是 tempdb 行版本存储、更新冲突（3960）需重试、长事务拖慢版本清理。写写仍互斥。

### D 组 · 查询写法与 EF Core

**D1. 什么是 SARGable？举一个不可搜索写法的修复。**
> 谓词能让列以原值参与索引查找。`YEAR(CreatedAt)=2026` 改为 `CreatedAt >= '2026-01-01' AND CreatedAt < '2027-01-01'`。

**D2. 深分页为什么慢？键集分页的适用条件？**
> `OFFSET n` 需扫描丢弃前 n 行。键集分页以唯一排序键为游标，直接 seek、代价稳定；要求排序稳定唯一，且不支持任意跳页。

**D3. EF Core 中 `AsNoTracking`、投影、`ExecuteUpdate` 各自解决什么问题？**
> `AsNoTracking` 降低只读跟踪开销；投影只取所需列并避免 N+1；`ExecuteUpdate/Delete` 直接翻译为批量 SQL，避免加载实体逐条保存。

**D4. 为什么 `DbContext` 不能做成单例并被并发共享？**
> 它非线程安全，内部跟踪状态与连接不可并发复用；单例长期持有还会导致缓存膨胀与陈旧数据。用 Scoped 或 `IDbContextFactory`。

---

## 本章速记卡（快速回顾）

- 存储以 8KB 页为 IO 单位，8 页一区；单行上限约 8060 字节，LOB 走独立页。
- 表数据要么在堆，要么在聚集索引叶子；聚集索引只能有一个，叶子即数据行。
- 非聚集索引叶子 = 键 + 聚集键（或 RID）；查询列不全则回表，Key Lookup 是主要成本。
- 覆盖索引消除回表；过滤/排序列放键，仅输出列放 `INCLUDE`。
- 复合索引最左前缀：等值在前、范围在后；跳过前导列通常无法 seek。
- 索引不是越多越好：写放大、空间、统计维护与优化器成本都要付。
- 执行计划先看实际行数与预估行数是否一致；再看 seek/scan/lookup 与连接方式。
- 索引失效高频原因：隐式转换、函数包裹、前导模糊、表达式运算、OR、统计过期。
- .NET 的 `string` 参数默认 `NVARCHAR`，与 `VARCHAR` 列比较会触发 `CONVERT_IMPLICIT`。
- 优化器基于统计信息估算成本；大表用动态阈值，关键表定期 `FULLSCAN` 更新。
- 参数嗅探：首次编译绑定参数值，分布倾斜时复用计划会翻车；按需重编译/固定估算。
- 默认隔离级别 Read Committed 仍会读写阻塞；串行化加范围锁，快照隔离读写不互阻但有版本代价。
- 锁升级阈值约 5000：大批量操作会让行锁变表锁，引发突发阻塞。
- 长事务是阻塞与日志膨胀的头号来源：外部调用移出事务，批量操作分批。
- 死锁是循环等待，数据库牺牲一个（1205）；统一访问顺序 + 短事务 + 索引 + 重试。
- 嵌套事务只是计数，内层提交不提交、任意回滚全回滚；局部回滚用保存点。
- SARGable：列保持裸值；范围替代函数，参数侧做运算，类型对齐。
- 深分页用键集分页；排序键必须唯一，否则分页结果不稳定。
- 判断存在用 `EXISTS`；大批量增删改用分批/TVP/`SqlBulkCopy`。
- 表设计：窄递增主键、最小够用类型、约束表达完整性、`ROWVERSION` 做乐观并发。
- EF Core：`DbContext` 非线程安全且 Scoped；只读 `AsNoTracking` + 投影；批量用 `ExecuteUpdate/Delete`。

---

*上一章：[06-性能与问题排查.md](06-性能与问题排查.md) · 下一章：[08-工程实践.md](08-工程实践.md)*
