---
title: PostgreSQL 常用数据类型详解：底层存储、选型权衡与工程避坑
date: 2025-04-08 06:24:00
tags: 
    - 2025
    - PostgreSQL
    - 数据库
categories: 
    - 中间件
    - PostgreSQL
mathjax: true
---

> **PostgreSQL 数据类型系统**是一套高度可扩展的强类型体系：每种类型不仅定义了数据的合法值域、运算语义与输入输出格式，还直接决定行记录在磁盘页（8 KiB Page）中的**字节布局、内存对齐（Alignment）、索引支持（B-tree / GIN / GiST）与 TOAST 压缩策略**。合理的类型选型同时影响数据正确性、存储密度与查询吞吐。

{% note info %}
核心认知：**PostgreSQL 中的数据类型并非简单的“列标签”。** 例如 `timestamptz` 内部并不存储时区、`varchar(n)` 与 `text` 底层共享完全相同的存储引擎、`jsonb` 与 `json` 的性能差异源自写入期解析与索引能力。理解底层表示是避免数据库隐性 Bug 与性能瓶颈的前提。
{% endnote %}
------

## 一、核心概念与底层存储机制

### 1.1 关键概念定义

- **定长类型与变长类型（Fixed-Length vs. `varlena`）**：`integer`、`bigint`、`boolean`、`uuid` 等属于定长类型，在元组（Tuple）中占据固定字节数；`text`、`varchar`、`jsonb`、`bytea`、`numeric`、数组等属于变长类型（Variable Length Array，简称 **`varlena`**）。对于数据体不超过 $126\text{ Bytes}$ 的短 `varlena` 值（未压缩且内联），PostgreSQL 使用 $1\text{ Byte}$ 短头部；超过该长度则使用 $4\text{ Bytes}$ 头部。
- **对齐与填充（Alignment & Padding）**：为了符合 CPU 高效访存要求，PostgreSQL 对每个字段定义了 `typalign` 对齐边界（`1`、`2`、`4` 或 `8` Bytes）。若前序字段结束偏移不满足后序字段的对齐要求，引擎会在字段间插入无意义的**填充字节（Padding）**，且整行元组最终会向平台 `MAXALIGN`（64 位系统通常为 $8\text{ Bytes}$）对齐。
- **TOAST（The Oversized-Attribute Storage Technique）**：PostgreSQL 默认数据页大小为 $8\text{ KiB}$，禁止单行元组跨页存储。当元组大小超过阈值 `TOAST_TUPLE_THRESHOLD`（约 $2\text{ KiB}$，即数据页的四分之一）时，引擎会自动触发 TOAST 机制，对支持变长存储的字段执行压缩和/或**行外存储（Out-of-Line）**至独立的 TOAST 表。

{% mermaid %}
flowchart LR
    T["行元组大小 > ~2 KiB ?"] -->|"否"| Inline["直接内联存储于主表堆页<br/>(Heap Page)"]
    T -->|"是"| Strat{"字段 TOAST 策略"}
    Strat -->|"EXTENDED (默认:<br/>text/jsonb/bytea)"| Ext["1. 尝试压缩 (pglz/lz4)<br/>2. 仍超限则切片存至 TOAST 表"]
    Strat -->|"EXTERNAL"| Extl["不压缩，直接切片<br/>存至 TOAST 表 (适合已压缩二进制)"]
    Strat -->|"MAIN"| Main["尝试压缩，尽量保留内联<br/>(最后手段才行外存储)"]
    Strat -->|"PLAIN"| Plain["禁止压缩与行外存储<br/>(仅限小定长类型)"]
{% endmermaid %}

### 1.2 列顺序对齐对行大小的真实影响

在 64 位平台上，行元组头部（`HeapTupleHeader`）固定占 $24\text{ Bytes}$。对比包含完全相同字段的两种建表顺序：

```sql
-- 顺序不佳：字段间触发大量对齐填充
CREATE TABLE bad_order (
    is_active boolean,   -- 1B (偏移 0)，后续插入 7B padding
    user_id   bigint,    -- 8B (偏移 8..15)
    is_admin  boolean,   -- 1B (偏移 16)，后续插入 3B padding
    score     integer    -- 4B (偏移 20..23)
);
-- 总行大小 = 24 (header) + 24 (data+padding) = 48 Bytes

-- 推荐顺序：按对齐边界从大到小排列 (8B -> 4B -> 2B -> 1B)
CREATE TABLE good_order (
    user_id   bigint,    -- 8B (偏移 0..7)
    score     integer,   -- 4B (偏移 8..11)
    is_active boolean,   -- 1B (偏移 12)
    is_admin  boolean    -- 1B (偏移 13)，行尾补 2B MAXALIGN padding
);
-- 总行大小 = 24 (header) + 16 (data+padding) = 40 Bytes
```

仅调整列声明顺序，**每行立省 $8\text{ Bytes}$（行体积缩减 $16.7\%$）**；在十亿行大表中可直接节约近 $8\text{ GB}$ 的堆表与 Buffer Pool 内存开销。

------

## 二、数值类型（Numeric Types）

### 2.1 常用数值类型对照

| 类型名（别名） | 存储大小 | 取值范围 / 精度 | 精确性 | 典型适用场景 |
| :--- | :--- | :--- | :---: | :--- |
| `smallint` (`int2`) | $2\text{ B}$ | $-32768 \sim +32767$ | 精确 | 状态码、小范围枚举计数、年份 |
| `integer` (`int` / `int4`) | $4\text{ B}$ | $-2147483648 \sim +2147483647$（约 $\pm 2.1 \times 10^9$） | 精确 | 常规业务计数字段、中小表主键 |
| `bigint` (`int8`) | $8\text{ B}$ | $-2^{63} \sim 2^{63}-1$（约 $\pm 9.2 \times 10^{18}$） | 精确 | **默认推荐主键**、大表 ID、订单/流水号 |
| `numeric(p, s)` (`decimal`) | 变长 | 最多小数点前 $131072$ 位、后 $16383$ 位 | **绝对精确** | 金额、税率、财务账务、精确计量 |
| `real` (`float4`) | $4\text{ B}$ | 约 $6$ 位十进制有效数字（IEEE 754） | 近似浮点 | 传感器采样、图形/近似统计值 |
| `double precision` (`float8`) | $8\text{ B}$ | 约 $15$ 位十进制有效数字（IEEE 754） | 近似浮点 | 科学计算、地理坐标、机器学习特征 |

`numeric` 内部以 $10000$ 为进制（`NBASE = 10000`）按每 4 位十进制数字一组存储为 `int16`，其字节开销估算为：

$$\text{Size}_{\text{numeric}} \approx 2 \times \left\lceil \frac{d}{4} \right\rceil + (3 \sim 8)\text{ Bytes}$$

其中 $d$ 为有效十进制位数。因此 `numeric` 的计算速度与存储紧凑度均明显弱于硬件原生支持的 `bigint` 与 `double precision`，**不应在不需要十进制精确性的场景滥用 `numeric`**。

### 2.2 三个关键工程原则

1. **严禁使用浮点数或 `money` 存储金额**：`real` / `double precision` 无法精确表示 `0.1`、`0.2` 等十进制小数，累加会产生舍入漂移；而 PostgreSQL 内置的 `money` 类型依赖数据库 `lc_monetary` 本地化区域设置，跨区域迁移或修改环境极易导致货币单位错乱。**财务字段应统一使用 `numeric(p, s)` 或以最小货币单位（如“分”）存储的 `bigint`。**
2. **用 SQL 标准 `IDENTITY` 替代 `serial` / `bigserial`**：`serial` 并非真正的数据类型，而是自动创建 `sequence` 与 `DEFAULT nextval(...)` 的语法糖，在权限管理、表结构复制和误手工插入覆盖上存在隐患。PostgreSQL 10+ 推荐使用 `GENERATED ... AS IDENTITY`：
   ```sql
   CREATE TABLE orders (
       id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
       amount     numeric(18, 2) NOT NULL CHECK (amount >= 0),
       quantity   integer NOT NULL CHECK (quantity > 0)
   );
   ```
3. **主键默认优先 `bigint` 而非 `integer`**：高写入业务或频繁回滚/删除的表容易耗尽 $2.1 \times 10^9$ 的 `integer` 上限，线上将 `int4` 主键升级为 `int8` 需要重写全表与所有外键索引，迁移代价高昂。

------

## 三、字符与布尔类型（Character & Boolean Types）

### 3.1 `char(n)`、`varchar(n)` 与 `text` 的真相

| 类型名 | 存储特征 | 长度限制语义 | 尾部空格行为 | 推荐度 |
| :--- | :--- | :--- | :--- | :---: |
| `char(n)` (`character(n)`) | `varlena`，**右侧补空格至长度 $n$** | 最多 $n$ 个字符 | 比较时忽略尾部空格，返回可能带填充 | 不推荐 |
| `varchar(n)` | `varlena`（1B 或 4B 头 + UTF-8 字节） | 最多 $n$ 个字符（非字节） | 严格保留实际尾部空格 | 按需使用 |
| `text` | `varlena`（与 `varchar` 完全相同） | 单值最大约 $1\text{ GiB}$ | 严格保留实际尾部空格 | **优先推荐** |

{% note info %}
**破除常见误区**：
1. 在 PostgreSQL 底层源码中，**`text`、`varchar`（无长度）和 `varchar(n)` 共享完全相同的存储格式与查询性能**；`varchar(n)` 只是在写入时多做一次字符数检查（并非如某些数据库那样预分配固定宽度或影响索引速度）。
2. `char(n)` 不仅**不省空间**，反而因为补空格经常比 `varchar(n)` 更占磁盘且带来语义陷阱（如多字节 UTF-8 字符按字符数而非字节数填充）。
3. **需要长度限制时**：也可以采用 `text + CHECK (char_length(col) <= 64)`。相比 `varchar(64)`，未来若需放宽或收紧限制，可通过 `ALTER TABLE ... ADD CONSTRAINT ... NOT VALID` + `VALIDATE CONSTRAINT` 避免长时间持有排他写锁（尽管单纯**调大** `varchar(n)` 在 PG 9.2+ 中也只是元数据变更，不重写表）。
{% endnote %}

### 3.2 布尔类型 `boolean`

`boolean`（别名 `bool`）固定占用 **$1\text{ Byte}$**，遵循 SQL 三值逻辑（`true`、`false`、`NULL`）。输入支持 `'t'`/`'f'`、`'true'`/`'false'`、`'yes'`/`'no'`、`'1'`/`'0'`，但规范 SQL 应统一使用标准关键字 `true` / `false`。若业务语义不允许“未知状态”，应显式声明 `NOT NULL`。

------

## 四、日期与时间类型（Date/Time Types）

### 4.1 常用时间类型对照

| 类型名 | 存储大小 | 包含组件 | 分辨率 | 时区行为 |
| :--- | :---: | :--- | :--- | :--- |
| `date` | $4\text{ B}$ | 年-月-日 | $1\text{ 天}$ | 无时区 |
| `time` | $8\text{ B}$ | 时:分:秒.微秒 | $1\ \mu\text{s}$ | 无时区 |
| `timetz` | $12\text{ B}$ | 时间 + 时区偏移 | $1\ \mu\text{s}$ | **官方明确不推荐使用** |
| `timestamp` | $8\text{ B}$ | 日期 + 时间 | $1\ \mu\text{s}$ | 忽略时区，原样存取字面值 |
| **`timestamptz`** | **$8\text{ B}$** | 日期 + 时间 | $1\ \mu\text{s}$ | **按 UTC 统一归一化存储** |
| `interval` | $16\text{ B}$ | 月数 + 天数 + 微秒 | $1\ \mu\text{s}$ | 独立保存三种单位（适应大小月与 DST） |

### 4.2 深入理解 `timestamptz`（核心误区澄清）

- **`timestamptz`（`timestamp with time zone`）并不在磁盘上保存输入时的原始时区标识**！它与 `timestamp` 一样固定占用 $8\text{ Bytes}$，内部存储自 `2000-01-01 00:00:00 UTC` 起的微秒偏移量（`int64`）：
  - **写入时**：若输入含时区偏移（如 `'2026-04-21 14:00:00+08'`），直接换算为 UTC 时间戳存入；若不含时区，则按当前会话 `TimeZone` 解释后换算为 UTC 存入。
  - **读取时**：将内部 UTC 值换算为当前会话 `TimeZone` 对应的本地时间字符串返回。
- **选型铁律**：
  - **发生过的绝对时刻**（创建/更新时间、日志时间戳、支付时间、过期时间）→ **一律使用 `timestamptz`**；若某业务还需记住用户当时的本地时区（如跨国日程提醒“下周一早上 9 点”），需额外增加一列 `tz_name text` 保存 IANA 时区名（如 `'Asia/Shanghai'`），切勿依赖 `timetz`。
  - **纯粹的挂钟时间 / 无时区概念的日历日期**（如节假日日期）→ 使用 `date` 或 `timestamp`。
- **`interval` 的三元组语义**：PostgreSQL 内部将 `interval` 存为 `(months, days, microseconds)` 三个独立整数，因此 `'1 month'::interval` 并不等价于 `'30 days'::interval`，与真实日期相加减时能够正确处理 28/29/30/31 天及夏令时（DST）跨天（23/25 小时）规则。

------

## 五、半结构化、标识与二进制类型

### 5.1 `json` vs. `jsonb`

| 对比维度 | `json` | `jsonb` |
| :--- | :--- | :--- |
| **底层格式** | 原始文本原样存储 | **分解后的二进制树结构** |
| **空白符 / 键顺序 / 重复键** | 全部原样保留 | 去除空白、不保键顺序、**重复键仅保留最后值** |
| **写入耗时** | 较快（仅做语法校验） | 略慢（需解析并构建二进制结构） |
| **读取与过滤耗时** | 慢（每次读取都需重新解析文本） | **极快**（直接二进制寻址与比较） |
| **GIN 索引支持** | 不支持直接建 GIN 索引 | **原生支持**（支持 `@>`、`?`、`?|`、`?&` 等算子） |
| **工程推荐** | 仅用于原始审计报文逐字节归档 | **99% 业务场景首选** |

#### `jsonb` 两种 GIN 操作符类权衡

- **`jsonb_ops`（默认）**：为文档中所有键和值建立倒排索引。支持 `@>`（包含）、`?`（键存在）、`?|`、`?&` 全套算子，但索引体积较大。
- **`jsonb_path_ops`**：仅存储从根到叶路径与值的哈希。索引体积通常明显更小、写入与 `@>` 包含查询更快，但**不支持 `?`、`?|`、`?&` 键存在性查询**。

```sql
CREATE TABLE events (
    id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    payload    jsonb NOT NULL,
    created_at timestamptz NOT NULL DEFAULT now()
);

-- 仅需 @> 包含查询时，jsonb_path_ops 索引更小、查询更快
CREATE INDEX idx_events_payload_gin ON events USING gin (payload jsonb_path_ops);

-- 命中 idx_events_payload_gin
SELECT id, payload->>'user' AS user_name
FROM events
WHERE payload @> '{"action": "purchase", "status": "ok"}';
```

### 5.2 `uuid`：为何强于 `varchar(36)` 以及 v4 / v7 索引差异

- **存储压缩**：`uuid` 以原生二进制形式固定占用 **$16\text{ Bytes}$**，远小于存储带连字符文本的 `varchar(36)`（$37\text{ Bytes}$），B-tree 索引页可容纳超过两倍的键值。
- **随机性引发的 B-tree 页分裂**：`gen_random_uuid()`（PostgreSQL 13+ 内置）生成的 **UUIDv4** 完全随机，作为大表主键插入时会导致 B-tree 叶子页随机分裂、索引膨胀与 Buffer Pool 缓存命中率骤降。
- **现代方案 UUIDv7**：UUIDv7 在高位编码了单调递增的毫秒级时间戳，兼具全局无中心唯一性与 B-tree 尾部追加局部性。**PostgreSQL 18 已原生内置 `uuidv7()` 函数**；在旧版本中则可在应用层生成 UUIDv7 后直接写入 `uuid` 列。

### 5.3 `bytea`

用于存储二进制字节串（如 SHA-256 哈希摘要、加密密文、极小图标），头开销 $1$ 或 $4\text{ Bytes}$。注意：**不要将 MB/GB 级的大文件、视频或图片直接塞入 `bytea`**，否则会膨胀主表/TOAST、拖慢备份恢复与复制延迟；大对象应存入对象存储（如 S3/OSS），数据库仅记录路径元数据与校验和。

------

## 六、PostgreSQL 特色高频复合类型

### 6.1 数组（Array `T[]`）

PostgreSQL 支持任何内置或自定义类型的数组（如 `text[]`、`bigint[]`）。两个常见细节：
- **默认下标从 `1` 开始**（而非 `0`）；
- **不支持原生外键约束**校验数组内各元素的引用完整性（强关系建模仍建议拆解为关联表）。

对于“多标签筛选”等读多写少场景，数组配合 GIN 索引非常高效：

```sql
CREATE TABLE articles (
    id   bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tags text[] NOT NULL DEFAULT '{}'
);

CREATE INDEX idx_articles_tags_gin ON articles USING gin (tags);

-- 包含全部指定标签 (@>) 或存在交集 (&&)
SELECT id FROM articles WHERE tags @> ARRAY['postgresql', 'index'];
SELECT id FROM articles WHERE tags && ARRAY['llm', 'rag'];
```

### 6.2 范围类型（Range Types）与排他约束

内置 `int4range`、`int8range`、`numrange`、`daterange`、`tsrange`、`tstzrange`，天然表达左闭右开 `[lower, upper)` 等连续区间。结合 **GiST 索引 + `EXCLUDE` 排他约束**，可在数据库层原子级彻底杜绝“时间段重叠 / 重复预订”的并发竞态：

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE room_bookings (
    id      bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    room_id integer NOT NULL,
    during  tstzrange NOT NULL,
    -- 保证同一 room_id 的预订时间范围绝不重叠 (&&)
    EXCLUDE USING gist (room_id WITH =, during WITH &&)
);
```

### 6.3 网络地址类型（`inet` / `cidr`）

- `inet`（$7$ 或 $19\text{ Bytes}$）：存储 IPv4/IPv6 主机地址及其可选子网掩码位；
- `cidr`（$7$ 或 $19\text{ Bytes}$）：严格表示网络块（主机位必须全为 $0$）。
二者均支持原生的子网包含运算符 `<<`、`>>`、`<<=`、`>>=`（如 `client_ip <<= '10.0.0.0/8'::cidr`），远优于使用字符串 `LIKE` 前缀匹配或手工位运算。

### 6.4 枚举类型（`enum`）的利弊权衡

PostgreSQL 的 `enum` 内部存储为 **$4\text{ Bytes}$** 的 OID 映射整数，查询紧凑且写入时自动校验值域；但其架构局限非常明显：
- **支持追加，极难删除/重排**：`ALTER TYPE ... ADD VALUE` 只能追加（或指定前后位置），但**不支持原生删除或修改已有枚举值**（需要重建新类型并迁移列）。
- **选型建议**：对于极少变更的稳定状态集（如 `order_side: buy/sell`）可用 `enum`；对于频繁演进的业务状态，**优先使用 `text + CHECK` 约束或独立字典维表（Lookup Table + 外键）**。

------

## 七、数据类型选型决策与高频避坑清单

{% mermaid %}
flowchart TB
    Start["需要存储什么数据？"] --> Num["数值"]
    Start --> Str["文本 / 标识"]
    Start --> Time["日期 / 时间"]
    Start --> Struct["半结构化 / 多值"]

    Num -->|"精确整数 / ID"| Big["bigint (主键用 IDENTITY)"]
    Num -->|"金额 / 账务"| Dec["numeric(p, s) (禁用 float / money)"]
    Num -->|"近似科学值"| Flt["double precision"]

    Str -->|"普通字符串 / 长文本"| Txt["text (+ CHECK 限长) 或 varchar(n)"]
    Str -->|"全局唯一 ID"| Uuid["uuid (优先 UUIDv7)"]
    Str -->|"枚举状态"| Enm["稳定: enum / 易变: text+CHECK 或维表"]

    Time -->|"绝对时刻 / 日志"| Tz["timestamptz (禁用 timetz)"]
    Time -->|"纯日期"| Dt["date"]
    Time -->|"时间跨度"| Intv["interval"]
    Time -->|"不重叠时间段"| Rng["tstzrange + EXCLUDE USING gist"]

    Struct -->|"动态属性 / 需索引"| JB["jsonb + GIN (优先 jsonb_path_ops)"]
    Struct -->|"简单无外键多值标签"| Arr["T[] + GIN"]
{% endmermaid %}

### 高频避坑速查表

| 常见错误做法 | 隐患 / 代价 | 正确替代方案 |
| :--- | :--- | :--- |
| 用 `varchar(36)` 存 UUID | 体积膨胀 $>2\times$，索引效率腰斩，且允许非法格式写入 | 原生 `uuid`（$16\text{ B}$） |
| 用 `double precision` 或 `money` 存金额 | 浮点精度丢失，或受 `lc_monetary` 区域设置干扰 | `numeric(p, s)` 或最小单位 `bigint` |
| 用 `timestamp` 存跨时区业务事件 | 丢失时区基准，夏令时与多区域服务产生歧义 | `timestamptz`（另存 IANA 时区名如需要） |
| 用 `char(n)` 存变长编码或文本 | 末尾强制填空格、浪费空间、引发比较与客户端剥离困扰 | `text` 或 `varchar(n)` |
| 用 `json` 存高频查询的业务扩展字段 | 每次查询反复解析文本，无法使用 GIN 索引 | `jsonb` + 合适的 GIN 操作符类 |
| 用 `serial` 建新表自增主键 | 非标准语法，易出现序列权限或手工插入冲突 | `bigint GENERATED ... AS IDENTITY` |
| 用随机 UUIDv4 作千万级大表主键 | B-tree 索引严重随机分裂与膨胀 | `bigint IDENTITY` 或有序 UUIDv7 |
| 随意排列建表列顺序 | 对齐填充字节白白浪费 $10\%\text{–}30\%$ 堆表与内存空间 | 按对齐字节降序排列（8B → 4B → 2B → 1B → 变长） |

------

## 八、总结

PostgreSQL 的类型选型本质上是在**语义精确性、物理存储效率与索引/约束表达力**之间寻找最优解：标量字段遵循“**整数用 `bigint`/`IDENTITY`、金额用 `numeric`、文本用 `text`、时刻用 `timestamptz`、标识用 `uuid`（优先 v7）、半结构化用 `jsonb`**”的基线原则，再配合 **Range + GiST 排他约束、数组 GIN 索引、`inet`/`cidr` 原生网络运算符**，即可充分发挥 PostgreSQL 强类型引擎在数据可靠性与查询性能上的全部优势；而在物理表设计阶段，留心 **`typalign` 列顺序对齐与 TOAST 阈值**，往往能在不改动一行应用代码的前提下显著压低大表存储与内存开销。