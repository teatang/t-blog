---
title: SQLite WAL（Write-Ahead Logging）模式详解
date: 2026-05-11 06:24:00
tags:
  - 2026
  - SQLite
  - 中间件
categories:
  - 中间件
  - SQLite
mathjax: true
---

> **WAL（Write-Ahead Logging，预写式日志）模式**是 SQLite 自 3.7.0 版本引入的一种事务日志与并发控制机制。与默认的**回滚日志（Rollback Journal）**模式将旧页面搬迁至日志文件、原地覆盖主库文件不同，WAL 模式**保持主数据库文件只读不变，将所有修改以新数据页帧（Frame）的形式顺序追加至独立的 `-wal` 文件中**，并通过共享内存索引（`-shm`）实现读写互不阻塞的**多版本快照隔离（Snapshot Isolation）**。

{% note info %}
核心权衡：WAL 模式通过将随机写转化为顺序追加写，并解耦读事务与写事务的互斥锁，实现了**多读一写全并发（Concurrent Readers & Single Writer）**与更高的写入吞吐；但其代价是引入了额外的共享内存状态协调与周期性检查点（Checkpoint）回写开销，且不再兼容缺乏 POSIX 共享内存一致性的网络文件系统。
{% endnote %}

------

## 一、关键概念定义

* **Rollback Journal（回滚日志模式）**：SQLite 默认的事务模式（`journal_mode=DELETE`）。修改主库页前先将**原始旧页（Before-Image）**备份至 `-journal` 文件，再原地改写主库文件；事务提交时删除/截断日志，崩溃恢复时将旧页回放以撤回未提交事务。
* **WAL 文件（`<db>-wal`）**：顺序追加写入的预写日志文件，保存事务修改后的**新数据页（After-Image）**。每个数据页及其元数据被封装为一个 **Frame（帧）**。
* **WAL-index（`<db>-shm`）**：基于 `mmap` 映射的**共享内存哈希索引文件**，用于在多个连接/进程之间加速定位任意数据库页号（`pgno`）在 `-wal` 文件中最新已提交的帧位置，并记录活跃读者的快照水位。
* **mxFrame（最大已提交帧号）**：截至当前时刻，WAL 文件中最后一个有效已提交事务对应的帧序号。未提交事务写入的帧虽然物理上位于 `-wal` 尾部，但对读者不可见。
* **Read-mark（读标记）**：`-shm` 文件头部维护的 5 个快照水位槽位（`aReadMark[0..4]`），用于向 Checkpoint 流程声明当前所有活跃读事务仍需依赖的最早帧边界。
* **Checkpoint（检查点）**：将 `-wal` 文件中已提交的最新数据页批量写回主数据库文件（`.db`），并在确认没有活跃读事务依赖旧版本后回收或复用 `-wal` 空间的过程。
* **Salt（盐值）**：WAL 头部记录的一组随机数（`salt-1`, `salt-2`），每次 WAL 重置（从头覆写）时递增或重新随机生成，用于在崩溃恢复时区分新旧周期的残留帧。

------

## 二、为什么需要 WAL？—— 两种日志模式对比

在默认的 Rollback Journal 模式下，**读与写严格互斥**：写事务在改写主库文件期间必须持有 `EXCLUSIVE` 锁，所有并发读请求都会被阻塞甚至报 `SQLITE_BUSY`；反之，只要存在活跃读事务，写事务也无法提交。

{% mermaid %}
flowchart LR
    subgraph Rollback["Rollback Journal 模式（原地覆盖 / 读写互斥）"]
        direction LR
        R1["1. 备份旧页至 -journal"] --> R2["2. 加 EXCLUSIVE 锁<br/>(阻塞所有读者)"] --> R3["3. 随机覆写主库 .db"] --> R4["4. 删除 -journal 提交"]
    end

    subgraph WAL["WAL 模式（追加写入 / 读写并发）"]
        direction LR
        W1["1. 顺序追加新页帧<br/>至 -wal 文件"] --> W2["2. 写入 Commit 标记帧<br/>并更新 -shm 索引"] --> W3["主库 .db 保持不变<br/>(读者同时安全读取)"] --> W4["3. 异步/按需触发<br/>Checkpoint 回写 .db"]
    end
{% endmermaid %}

| 对比维度 | Rollback Journal (`DELETE` / `TRUNCATE`) | WAL 模式 (`WAL`) |
| :--- | :--- | :--- |
| **读写并发能力** | 读写互斥（写阻塞读，读阻塞写） | **读写并发**（读不阻塞写，写不阻塞读） |
| **写写并发能力** | 单写者互斥 | 单写者互斥（同一时刻仍仅允许一个写事务） |
| **事务写入 I/O 模式** | 双倍写入 + 主库随机写 + 频繁目录元数据操作 | `-wal` **纯顺序追加写**，多数情况下 `fsync` 次数更少 |
| **事务提交成本** | 需将修改页刷入主库并销毁日志 | 仅需追加最后一个带提交标记的帧 |
| **崩溃恢复机制** | 将旧页从 `-journal` 反向覆盖回主库（Undo） | 重放 `-wal` 中校验通过且已提交的帧至 `-shm`（Redo） |
| **额外辅助文件** | 事务期间临时存在 `-journal` | 持久存在 `-wal` 与 `-shm` 两个伴生文件 |
| **网络文件系统 (NFS/SMB)** | 一定条件下可用（依赖文件锁） | **严禁使用**（依赖同一主机上的共享内存一致性） |
| **超大事务表现** | 内存占用较低 | 需顺序扫描/维护较大的 `-wal` 与 `-shm` 哈希表 |

------

## 三、物理文件结构与索引机制

开启 WAL 模式后，数据库在磁盘上由三个文件共同组成：主数据库文件（`app.db`）、预写日志文件（`app.db-wal`）和共享内存索引文件（`app.db-shm`）。

### 3.1 `-wal` 文件字节布局与校验链

`-wal` 文件由一个 **32 字节的文件头（WAL Header）** 和若干连续定长的 **Frame（帧）** 组成：

```text
+-----------------------+-----------------------------------+-----------------------------------+-----+
|  WAL Header (32 B)    |  Frame 1: Header(24B) + Page(P)   |  Frame 2: Header(24B) + Page(P)   | ... |
+-----------------------+-----------------------------------+-----------------------------------+-----+
```

设数据库页大小（`PRAGMA page_size`，默认 $4096$ 字节）为 $P$，第 $i$ 个帧（从 $i = 1$ 开始编号）在 `-wal` 文件中的字节偏移量为：

$$\text{Offset}(i) = 32 + (i - 1) \cdot (24 + P)$$

* **Frame Header（24 字节）核心字段**：
  1. `pgno`（4 B）：该帧对应的主库逻辑页号；
  2. `db_size`（4 B）：**事务提交标记**。对于非提交帧，该字段恒为 `0`；**仅在事务的最后一个帧中写入提交后的数据库总页数（$> 0$）**；
  3. `salt-1` / `salt-2`（8 B）：必须与 WAL Header 中的盐值完全一致，防止误读上一轮复用前残留的历史旧帧；
  4. `checksum-1` / `checksum-2`（8 B）：覆盖 WAL Header 到当前帧全部字节的**累积校验和（Cumulative Checksum）**。

由于校验和采用前后链式累积计算，事务提交具备天然的**原子性**：即便断电导致最后一个提交帧只写入了一半字节，校验和链也会在该帧断裂，恢复程序会安全丢弃整个未完整提交的事务。

### 3.2 `-shm`（WAL-index）的本质与限制

若没有索引，读者每次查询页号 `pgno` 都必须从 `-wal` 末尾反向线性扫描整份日志文件，复杂度为 $O(N_{\text{frames}})$。

`-shm` 文件通过操作系统 `mmap` 映射为多进程共享内存，内部将 `-wal` 中的帧按固定分片组织成**多级开放寻址哈希表（每片管理 4096 个帧，约占 32 KB 索引内存）**，使页面查找降为近似 $O(1)$。

* **为何不存储持久状态**：`-shm` 完全可以从 `-wal` 重建，它本身不含任何不可丢失的业务数据。一旦主机重启或连接异常终止后重新打开数据库，首个连接会依据 `-wal` 重构 `-shm`。
* **为何不支持 NFS/SMB**：`-shm` 依赖**同一操作系统内核页缓存（Page Cache）下的内存映射一致性**。若不同主机上的两个进程挂载同一份 NFS 文件并并发写入 `-wal`，各自的本地内存视图无法同步，会直接导致索引错乱与**静默数据损坏（Database Corruption）**。

------

## 四、多版本快照隔离（Snapshot Isolation）

当一个读事务（`BEGIN`）启动并执行首条查询时，它仅需读取 `-shm` 中的当前已提交最大帧号 `mxFrame`，并将其记录为自己的快照上界 $m_R$（同步注册到 `-shm` 的 `aReadMark` 槽位中）。

对于任意逻辑页号 `pgno`，读者 $R$ 检索的可见版本定义为满足以下条件的最大帧序号 $i^*$：

$$i^* = \max \{ i \mid \text{pgno}(i) = \text{pgno} \land i \le m_R \}$$

若集合为空（即该页在 $m_R$ 之前未被修改过），则直接从主库文件 `.db` 中读取对应页。

{% mermaid %}
sequenceDiagram
    autonumber
    participant R1 as 读事务 R1
    participant W1 as 写事务 W1
    participant R2 as 读事务 R2
    participant WAL as -wal / -shm (主库未变)

    Note over WAL: 初始状态: mxFrame = 2 (Page 5 在 Frame 2)
    R1->>WAL: 启动快照，锁定 ReadMark = 2
    W1->>WAL: 追加 Frame 3 (Page 5 v2, db_size=0)
    W1->>WAL: 追加 Frame 4 (Page 9 v2, db_size=100 Commit)
    Note over WAL: 提交生效: mxFrame 更新为 4
    R1->>WAL: 读取 Page 5 (限定 i <= 2)
    WAL-->>R1: 命中 Frame 2 (仍读到旧版 Page 5 v1)
    R2->>WAL: 启动新快照，锁定 ReadMark = 4
    R2->>WAL: 读取 Page 5 (限定 i <= 4)
    WAL-->>R2: 命中 Frame 3 (读到新版 Page 5 v2)
{% endmermaid %}

* **并发读写零冲突**：写事务 `W1` 始终只在 `-wal` 尾部追加大于 `2` 的新帧，既不会覆写 `R1` 正在读的 `Frame 2`，也不会修改主库文件 `.db`。
* **隔离级别保证**：`R1` 在其整个事务生命周期内严格满足**可重复读 / 快照隔离（Snapshot Isolation）**，不受后续提交影响。

------

## 五、Checkpoint（检查点）机制与空间回收

随着写事务不断提交，`-wal` 文件会持续增长。Checkpoint 负责将已提交帧刷回主库 `.db`，并在条件满足时允许 `-wal` **从偏移量 0 重新覆写（Reset/Wrap-around）**。

### 5.1 自动触发机制

默认情况下，SQLite 启用了 `PRAGMA wal_autocheckpoint = 1000`：当某次写事务提交导致 `-wal` 文件帧数达到或超过 **1000 页**（4 KB 页大小时约为 **4 MB**）时，提交该事务的连接会自动触发一次 `PASSIVE` 检查点。

### 5.2 四种 Checkpoint 模式对比

通过 `PRAGMA wal_checkpoint(MODE);` 可以显式执行以下四种检查点，返回值三元组为 `(busy, log, checkpointed)`（是否被阻塞、总帧数、已刷回主库的帧数）：

| 模式 | 是否等待活跃读者 | 是否阻塞新写入 | 是否截断 `-wal` 物理文件大小 | 典型适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| **`PASSIVE`** | 否（遇到锁冲突立即跳过） | 否 | 否（仅重置逻辑写指针） | 默认自动检查点，优先保证低延迟不阻塞 |
| **`FULL`** | **是**（等待当前所有阻止刷回的读者结束） | 是 | 否（刷完后允许后续写入从头复用） | 需要尽力完成全部页面落盘时 |
| **`RESTART`** | **是**（且等待使用旧前缀的所有读者结束） | 是 | 否（确保下一笔写入必然回到文件头部） | 防止 `-wal` 持续因并发读交错而无法回卷 |
| **`TRUNCATE`** | **是**（同 `RESTART`） | 是 | **是**（物理截断 `-wal` 至 `0` 字节） | 批量导入结束、运维瘦身、冷备切换前 |

### 5.3 WAL 无限膨胀（Checkpoint Starvation）根因

若存在一个**长期未提交/未关闭的读事务**（持有的 `aReadMark` 停留在很早的帧号 $m_{\text{old}}$），Checkpoint 为了不破坏该读者的快照数据，最多只能将帧号 $\le m_{\text{old}}$ 的页面写回主库。即使 `-wal` 尾部已经追加了数 GB 的新事务，Checkpoint 也**无法推进到末尾，更无法将写指针回卷到偏移量 `0`**，最终导致磁盘爆满。

> **排查指标**：若 `PRAGMA wal_checkpoint(PASSIVE)` 返回的 `busy == 1` 或长期 `checkpointed < log`，应立即检查进程中是否存在未关闭的 `Cursor`、未 `commit/rollback` 的只读事务或连接泄露。

------

## 六、持久性与 `PRAGMA synchronous` 语义

在 WAL 模式下，`PRAGMA synchronous` 的安全边界与 Rollback Journal 模式**显著不同**：

| 配置值 | `fsync` 触发时机 | 进程崩溃（`kill -9` / OOM） | 操作系统崩溃 / 突然断电 | 写入性能 |
| :--- | :--- | :--- | :--- | :--- |
| **`OFF`** | 从不主动 `fsync` | 无损坏风险 | **可能导致数据库损坏** | 极高 |
| **`NORMAL`**（WAL 推荐） | **仅在 Checkpoint 前后 `fsync`**（提交时不刷盘） | 零数据丢失、零损坏 | 数据库**不会损坏**，但**最近未刷盘的少量已提交事务可能回滚丢失** | 高（吞吐最佳） |
| **`FULL`**（默认） | **每次事务提交**均对 `-wal` 执行 `fsync` | 零数据丢失、零损坏 | **严格持久（Strict Durability）**，已提交事务不丢失 | 中等 |

* **工程选型建议**：对于缓存、监控指标或允许极小窗口重放的本地状态存储，`journal_mode=WAL` 搭配 `synchronous=NORMAL` 是 SQLite 官方推荐的黄金组合；对于金融账本、强一致任务元数据等绝不允许丢失已提交 ACK 的场景，则必须显式保留 `synchronous=FULL`。

------

## 七、工程配置与 Python 并发实践

### 7.1 推荐初始化 PRAGMA 集合

```sql
-- 1. 启用 WAL 模式（该设置会持久化记录在主库文件头中）
PRAGMA journal_mode = WAL;

-- 2. 平衡持久性与吞吐（强持久场景改为 FULL）
PRAGMA synchronous = NORMAL;

-- 3. 遇到写锁冲突时最多重试等待 5000ms，而非立刻抛出 SQLITE_BUSY
PRAGMA busy_timeout = 5000;

-- 4. 限制内存缓存大小（负数表示 KB，此处约 64 MB）
PRAGMA cache_size = -64000;

-- 5. 控制自动检查点阈值（1000 页 ≈ 4 MB）
PRAGMA wal_autocheckpoint = 1000;

-- 6. 限制极端场景下的 WAL 上限（可选，如 64 MB；仅在可截断时生效）
PRAGMA journal_size_limit = 67108864;
```

### 7.2 多线程并发读写与 `BEGIN IMMEDIATE` 实践（Python）

使用 WAL 实现真正并发时，**每个工作线程必须持有独立的数据库连接**，并注意使用 `BEGIN IMMEDIATE` 避免锁升级死锁：

```python
import sqlite3
import threading
import time
from pathlib import Path

DB_PATH = Path("wal_demo.db")


def create_conn(db_path: Path) -> sqlite3.Connection:
    """为每个线程创建独立连接，并显式配置 WAL 与超时参数"""
    conn = sqlite3.connect(
        str(db_path),
        timeout=5.0,
        isolation_level=None,  # 关闭隐式事务，手动精确控制 BEGIN/COMMIT
    )
    conn.execute("PRAGMA journal_mode = WAL;")
    conn.execute("PRAGMA synchronous = NORMAL;")
    conn.execute("PRAGMA busy_timeout = 5000;")
    return conn


def init_db() -> None:
    conn = create_conn(DB_PATH)
    conn.execute(
        "CREATE TABLE IF NOT EXISTS metrics (id INTEGER PRIMARY KEY AUTOINCREMENT, val INTEGER);"
    )
    conn.close()


def writer_worker(total_rows: int) -> None:
    conn = create_conn(DB_PATH)
    try:
        for i in range(total_rows):
            # 关键细节：写事务务必使用 BEGIN IMMEDIATE 直接获取 RESERVED 写锁，
            # 避免先读后写引发锁升级冲突 (忽略 busy_timeout 直接报 SQLITE_BUSY)
            conn.execute("BEGIN IMMEDIATE;")
            conn.execute("INSERT INTO metrics (val) VALUES (?);", (i,))
            conn.execute("COMMIT;")
            time.sleep(0.005)
    finally:
        conn.close()


def reader_worker(reader_id: int, rounds: int) -> None:
    conn = create_conn(DB_PATH)
    try:
        for _ in range(rounds):
            # 开启独立快照读取，不会被并发的 writer_worker 阻塞
            conn.execute("BEGIN;")
            count = conn.execute("SELECT COUNT(*) FROM metrics;").fetchone()[0]
            conn.execute("COMMIT;")
            print(f"[Reader-{reader_id}] snapshot count = {count}")
            time.sleep(0.01)
    finally:
        conn.close()


if __name__ == "__main__":
    init_db()

    writer = threading.Thread(target=writer_worker, args=(40,))
    readers = [threading.Thread(target=reader_worker, args=(rid, 15)) for rid in range(2)]

    writer.start()
    for r in readers:
        r.start()

    writer.join()
    for r in readers:
        r.join()

    # 运维收尾：显式执行 TRUNCATE 检查点，将帧刷回主库并清空 -wal 物理体积
    conn = create_conn(DB_PATH)
    busy, log_frames, ckpt_frames = conn.execute("PRAGMA wal_checkpoint(TRUNCATE);").fetchone()
    print(f"Checkpoint TRUNCATE result: busy={busy}, log={log_frames}, checkpointed={ckpt_frames}")
    conn.close()
```

------

## 八、生产环境常见陷阱与排障清单

1. **读事务升级写事务无视 `busy_timeout`（经典死锁陷阱）**：
   若连接 A 执行默认的 `BEGIN`（等价于 `DEFERRED`）并先执行了 `SELECT`，随后尝试执行 `INSERT/UPDATE`，此时连接 B 已经持有写锁，SQLite 会**立刻返回 `SQLITE_BUSY` 且完全忽略 `busy_timeout`**。这是因为如果允许 A 带着旧快照原地等待 B 提交，A 的快照视图将无法与 B 的更新保持可串行化语义。
   * *解决方案*：任何包含写入意图的事务，必须显式使用 **`BEGIN IMMEDIATE`**（或 `BEGIN EXCLUSIVE`）在事务起点直接排队获取写锁。
2. **错误的文件级热备份方式**：
   在 WAL 模式下仍有写入时，直接执行 `cp app.db backup.db` 会**遗漏 `-wal` 中尚未 Checkpoint 的最新数据**，且可能拷贝到处于写入中间态的破损页面。
   * *解决方案*：使用 SQLite 在线备份命令 `VACUUM INTO 'backup.db';`、`.backup` CLI 或原生 Online Backup API（C/Python/Go 均内置支持）。
3. **只读权限目录导致无法打开 WAL 数据库**：
   即使连接以只读模式打开数据库，SQLite 默认仍需在同一目录下创建或写入 `-shm` 文件以协调跨进程快照。若部署容器将目录挂载为只读，会报错 `SQLITE_READONLY_DIRECTORY`。
   * *解决方案*：提前执行 Checkpoint 将 `-wal` 合入主库并切回 `DELETE` 模式，或在确认没有任何进程会修改文件的前提下使用 URI 参数 `file:app.db?immutable=1`。
4. **单写者瓶颈与写放大误区**：
   WAL 解决的是“**读写互斥**”，并未改变 SQLite 作为嵌入式数据库的“**全局单写锁**”架构。在高频短事务写入场景下，应将多条独立 `INSERT/UPDATE` 合并到批量事务中（Batch Commit，如每 500～2000 行提交一次），或引入应用层单一写者队列（Single-Writer Actor）消除 `SQLITE_BUSY` 竞争重试。