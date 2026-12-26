---
title: WAL（Write-Ahead Logging）机制详解：不变量、ARIES 恢复与工业实践
date: 2026-07-25 06:24:00
tags:
  - 2026
  - 日志
  - 开发工具
categories:
  - 开发工具
  - 日志
mathjax: true
---

> **WAL（Write-Ahead Logging，预写式日志）** 是现代数据库管理系统与分布式存储引擎（如 PostgreSQL、MySQL InnoDB、SQLite、RocksDB、etcd）实现事务 **原子性（Atomicity）** 与 **持久性（Durability）** 的核心机制。其核心准则极其简洁：**在对数据页本身执行任何持久化修改之前，必须先将描述该修改的日志记录追加写入并持久化（`fsync`）到磁盘上的顺序日志文件中。**

{% note info %}
核心洞察：WAL 同时解决了存储引擎的两大根本矛盾——
1. **性能矛盾**：将提交路径上的大量**随机数据页写（Random I/O）**，转化为单一日志文件的**顺序追加写（Sequential Append-only I/O）**，使脏页得以在后台批量延迟刷盘；
2. **可靠性矛盾**：借助持久化日志流与幂等重放/回滚协议，在进程崩溃、断电等任意时刻恢复至**已提交事务全生效、未提交事务全消除**的一致状态。
{% endnote %}

------

## 一、关键概念定义

* **LSN（Log Sequence Number，日志序列号）**：全局单调递增的整数（通常为 64 位无符号整数），唯一标识一条日志记录。在 PostgreSQL / InnoDB 中，LSN 直接对应日志流中的**物理字节偏移量**，天然支持顺序比较与快速文件寻址。
* **PageLSN**：存储在每个数据页页头（Page Header）中的 LSN，记录**最近一次修改该数据页的日志记录的 LSN**。它是崩溃恢复阶段判断“某条日志是否已落盘至该数据页”以及保障重放幂等性的关键水位线。
* **FlushedLSN（已刷盘日志水位）**：已通过 `fsync` / `fdatasync` 确认落盘到非易失性存储（SSD/HDD）的最大连续 LSN。
* **Buffer Pool 与 Dirty Page（脏页）**：内存中的数据页缓存池；已在内存修改但尚未写回主数据文件的页称为脏页。
* **Steal / No-Steal 策略**：决定缓冲池淘汰时是否允许将**未提交事务修改过的脏页**提前刷入主数据文件。`Steal` 允许（提高内存利用率，但崩溃后需要 **Undo** 回滚）。
* **Force / No-Force 策略**：决定事务提交（Commit）时是否必须将该事务修改过的**所有数据页**立刻刷回主数据文件。`No-Force` 不强制（极大提升吞吐，但崩溃后需要 **Redo** 重放）。
* **Checkpoint（检查点）**：周期性推进日志安全恢复起点的机制，将脏页刷盘进度与元信息持久化，用于限制崩溃恢复的扫描长度并允许回收旧日志段。
* **Torn Page（撕裂页 / 部分页写）**：数据库逻辑页大小（如 PostgreSQL 8KB、InnoDB 16KB）通常大于操作系统/磁盘扇区原子写粒度（通常 512B / 4KB）；若刷盘中途断电，磁盘上会残留“前半页新数据、后半页旧数据”的损坏页。
* **Group Commit（组提交）**：将多个并发到达的事务提交日志合并写入，仅执行一次 `fsync` 即可批量确认所有等待事务，摊薄磁盘同步延迟。
* **CLR（Compensation Log Record，补偿日志记录）**：在回滚（Undo）某条修改时追加写入的特殊 Redo-only 日志，确保即便在**崩溃恢复途中再次崩溃**，也不会对同一操作重复回滚。

------

## 二、为什么需要 WAL？——从缓冲池管理矩阵谈起

若没有 WAL，仅靠控制数据页刷盘时机来保证 ACID，缓冲池策略在四个象限中只能做出尴尬妥协：

| 策略组合 | 性能表现 | 所需日志能力 | 工程评价 |
| :--- | :--- | :--- | :--- |
| **No-Steal + Force** | 极差（提交即随机刷大量页，且未提交事务锁死内存） | 无（理论上无需 Undo/Redo） | 不可用于生产 OLTP |
| **No-Steal + No-Force** | 中（大事务可能直接撑爆 Buffer Pool） | 仅需 **Redo** | 内存受限场景不稳健 |
| **Steal + Force** | 差（每次提交仍需随机 I/O 刷盘） | 仅需 **Undo** | 写放大与延迟过高 |
| **Steal + No-Force** | **最优**（随时可淘汰页，提交仅追加顺序日志） | **Undo + Redo（即 WAL）** | **工业级数据库绝对主流** |

采用 **Steal + No-Force** 后，内存脏页的刷盘节奏与事务提交彻底解耦：事务只需在日志尾部追加几百字节并刷盘即可返回成功，后台刷盘线程（Checkpointer / Page Cleaner）则可以合并多次热页修改、排序后异步批量刷写数据文件。

------

## 三、WAL 的两条黄金不变量与写入路径

### 3.1 两条核心不变量

在 Steal + No-Force 架构下，任何存储引擎必须严格满足两条持久化顺序不等式：

1. **Undo-Before-Steal（支持原子性 / 回滚）**：
   任意脏页 $P$ 被允许写回主数据文件之前，其当前最新修改对应的日志必须已经持久化到磁盘：
   $$P.\text{PageLSN} \le \text{FlushedLSN}$$
   这保证了即使未提交事务的脏页被提前淘汰落盘，磁盘日志中仍完整保留了将其还原所需的旧值（Before Image）。

2. **Redo-Before-Commit（支持持久性 / 提交）**：
   任意事务 $T$ 被允许向客户端返回 `COMMIT SUCCESS` 之前，该事务产生的全部日志（包括最后的 `COMMIT` 记录）必须已经持久化到磁盘：
   $$T.\text{CommitLSN} \le \text{FlushedLSN}$$
   这保证了即便数据页尚在内存中未刷盘就突然断电，重启后仍可依据日志完整重演事务效果。

### 3.2 正常写入路径（Write Path）

{% mermaid %}
sequenceDiagram
    participant C as Client / Executor
    participant BP as Buffer Pool (数据页内存)
    participant LB as Log Buffer (日志内存)
    participant WAL as WAL Segment (磁盘顺序日志)
    participant DF as Data Files (磁盘数据页)

    C->>LB: 1. 构造日志记录 (LSN=101, prevLSN, Before/After Image)
    C->>BP: 2. 修改内存数据页，更新 PageLSN = 101
    C->>LB: 3. 追加 COMMIT 记录 (LSN=102)
    C->>WAL: 4. 顺序写并 fsync (推进 FlushedLSN >= 102)
    WAL-->>C: 5. 落盘确认
    C-->>C: 6. 向客户端返回 COMMIT SUCCESS
    Note over BP,DF: 异步阶段 (仅当 FlushedLSN >= PageLSN 时允许执行)
    BP-->>DF: 7. 后台线程批量刷脏页 (随机 I/O 合并后移)
{% endmermaid %}

{% note info %}
注意步骤 1～2 的逻辑顺序：**工程上可先在内存中写 Log Buffer 并锁页修改，但决不能在 `FlushedLSN >= PageLSN` 之前将该脏页刷往 Data Files**。这也正是 PostgreSQL 与 InnoDB 都维护 `FlushedLSN` 水位检查（WAL Write-Ahead Rule）的原因。
{% endnote %}

### 3.3 常见日志记录类型与帧格式

一条典型的 WAL 日志记录通常包含固定头、载荷和校验和：

```text
+-------------------------------------------------------------------------+
| Header                                                                  |
|   LSN (8B) | prevLSN (8B) | TxID (8B) | Type (1B) | PayloadLen (4B)    |
+-------------------------------------------------------------------------+
| Payload (变长，依 Type 而定：PageID, Offset, BeforeImage, AfterImage...) |
+-------------------------------------------------------------------------+
| CRC32C / Checksum (4B)  -- 用于识别崩溃产生的尾部半写入 (Torn Tail)       |
+-------------------------------------------------------------------------+
```

* **`prevLSN`**：串联同一事务发出的上一条日志记录，形成单事务逆向链表，供回滚阶段精确跳转而无需扫描无关事务。
* **核心记录类型**：`BEGIN`、`UPDATE`、`INSERT`、`DELETE`、`COMMIT`、`ABORT`、`CLR`、`CHECKPOINT_BEGIN / END`。

------

## 四、日志粒度：Physical vs Logical vs Physiological

日志内容如何描述一次修改，直接决定了恢复效率、锁粒度与并发能力：

| 日志类型 | 记录内容 | 代表系统 | 优点 | 局限 |
| :--- | :--- | :--- | :--- | :--- |
| **物理日志（Physical）** | “页 `P` 偏移 `off` 的字节从 `old_bytes` 改为 `new_bytes`” | 早期引擎、PostgreSQL 整页镜像（FPW） | 恢复极快、严格幂等 | 体积大；无法应对页内空间整理产生的并发位移 |
| **逻辑日志（Logical）** | “执行 `INSERT INTO t VALUES (1, 'a')`” | MySQL Binlog（Statement/Row 模式） | 日志紧凑、便于跨版本主从复制 | **无法保证页级崩溃恢复一致性**（例如 B+ 树分裂中途断电，重放整条 SQL 会破坏结构） |
| **生理日志（Physiological）** | “在物理页 `P` 上执行逻辑槽位操作（如向 Slot 5 插入键值对）” | **InnoDB Redo Log、PostgreSQL WAL** | 兼顾**物理页级定位**（快速幂等）与**页内逻辑操作**（紧凑、允许页内压缩/重排） | 依赖单页原子落盘，否则需防 **Torn Page** |

工业级关系数据库几乎全部采用 **生理日志（Physiological Logging）** 作为主 WAL 格式，同时辅以 **Full Page Writes** 或 **Doublewrite Buffer** 修补撕裂页漏洞。

------

## 五、Checkpoint（检查点）与日志回收

如果不对 WAL 设置检查点，重启恢复就必须从创世 LSN 开始重放，磁盘也会被日志无限撑满。

{% mermaid %}
flowchart LR
    T0["LSN=0<br/>(可安全截断回收)"] --> R["redo_point / min(recLSN)<br/>(最老未刷盘脏页的首次修改LSN)"]
    R --> C["Checkpoint Begin<br/>(记录 ATT & DPT 快照)"]
    C --> E["Checkpoint End<br/>(写入控制文件/Master Record)"]
    E --> F["FlushedLSN<br/>(崩溃点)"]
{% endmermaid %}

* **Sharp Checkpoint（静止检查点）**：暂停全库写入、把所有脏页一次性刷光后再推进检查点。实现简单但会导致严重的**周期性写停顿（STW）**，生产 OLTP 中已基本淘汰。
* **Fuzzy Checkpoint（模糊检查点）**：主流方案。不阻塞正常读写，只记录当前时刻的**活跃事务表（ATT）**与**脏页表（DPT）**快照，并在后台平滑限速刷脏页。恢复时只需从 `min(所有活跃事务最早LSN, DPT 中最小 recLSN)` 开始向后扫描即可，**Checkpoint 之前的日志段即可归档或安全回收**。

> 注意：日志截断（Truncation / Recycling）除了受 Checkpoint 约束外，在开启复制或备份的系统里还必须满足 **Replication Slot / Archive 确认位点**，否则备用节点拉取日志时会遭遇断档。

------

## 六、崩溃恢复算法：ARIES 三阶段模型

**ARIES（Algorithms for Recovery and Isolation Exploiting Semantics）** 是工业级 WAL 崩溃恢复的理论标准。它在重启后执行三个严格顺序的阶段：

{% mermaid %}
flowchart TB
    Start["数据库重启：读取控制文件定位最近 Checkpoint"] --> A["阶段 1：Analysis（分析）<br/>从 Checkpoint 正向扫描至日志尾<br/>重建：ATT（活跃事务表）与 DPT（脏页表）"]
    A --> R["阶段 2：Redo（重放历史）<br/>从 min(DPT.recLSN) 正向扫描至日志尾<br/>重做所有尚未落盘的修改（含已提交与未提交事务）"]
    R --> U["阶段 3：Undo（回滚未决事务）<br/>按 LSN 逆序回滚 ATT 中所有 Loser 事务<br/>写入 CLR 并记录 undoNextLSN"]
    U --> Done["写 Checkpoint 并对外开放服务"]
{% endmermaid %}

### 6.1 阶段一：Analysis（分析）

从最近一次成功的 Checkpoint 出发，**正向扫描**到日志末尾，重构崩溃瞬间的两张内存状态表：
* **ATT（Active Transaction Table，活跃事务表）**：记录崩溃时尚未结束的 **Loser 事务**及其 `lastLSN`；遇到 `COMMIT` / `ABORT` 记录则将对应事务移出 ATT；
* **DPT（Dirty Page Table，脏页表）**：记录崩溃时**可能仍未刷盘**的脏页，以及每个脏页首次变脏时的 **`recLSN`（Recovery LSN）**。

### 6.2 阶段二：Redo（重放历史 / Repeating History）

从 `redoLSN = min(DPT.recLSN)` 出发正向扫描到日志尾。**ARIES 的关键设计是不区分事务最终是否提交，全部“重放历史”**——将数据库恢复至崩溃发生前一刻的精确物理状态。

对于每条指向数据页 `P` 的更新日志或 CLR，只有当以下条件全部满足时才真正执行重放：
1. `P` 存在于 `DPT` 中，且 `record.LSN >= DPT[P].recLSN`（快速过滤，甚至无需读盘）；
2. 读取磁盘上的数据页 `P` 后，满足：
   $$P.\text{PageLSN} < \text{record.LSN}$$

若 $P.\text{PageLSN} \ge \text{record.LSN}$，说明该修改在崩溃前已随数据页落盘，**直接跳过**——这从数学上保证了 Redo 阶段的**严格幂等性**。

### 6.3 阶段三：Undo（逆序回滚与 CLR）

选取 ATT 中所有尚未提交的 Loser 事务，借助全局优先队列（按 **`max(lastLSN / undoNextLSN)`** 从大到小弹出）执行逆序回滚：
* 若弹出的是普通 `UPDATE` 记录：执行逆操作（恢复 Before Image），**同时追加一条 `CLR` 日志**，令 `CLR.undoNextLSN = record.prevLSN`（并将 `P.PageLSN` 更新为 `CLR.LSN`）；
* 若弹出的是 **`CLR` 记录**：说明上次崩溃恢复已经回滚过该步，**无需再次执行逆操作，直接跳转到 `CLR.undoNextLSN` 继续回滚**。

> **为什么需要 CLR？** 假设回滚一条长事务到一半时系统再次断电。如果没有 CLR，重启后要么重复回滚（破坏逻辑一致性），要么陷入“回滚 → 崩溃 → 再把回滚本身也回滚掉”的死循环。CLR 将 Undo 本身转化为只前滚不回滚的 **Redo-only** 操作，彻底保障了**恢复期间可任意次中断重启仍能收敛**。

------

## 七、最小 WAL 引擎核心实现（Go）

以下 Go 代码演示了一个生产风格 WAL 组件的核心骨架：**定长头 + CRC32C 校验 + 单调 LSN + `fsync` 落盘 + 崩溃尾部截断恢复（Torn Tail Detection）**：

```go
package wal

import (
	"encoding/binary"
	"errors"
	"hash/crc32"
	"io"
	"os"
	"sync"
)

const (
	// 帧格式: [LSN:8][Type:1][PayloadLen:4][Payload:N][CRC32C:4]
	headerSize   = 8 + 1 + 4
	checksumSize = 4
)

var (
	castagnoliTable = crc32.MakeTable(crc32.Castagnoli)
	ErrCorruptTail  = errors.New("wal: corrupt or torn tail record")
)

type RecordType uint8

const (
	RecordUpdate RecordType = 1
	RecordCommit RecordType = 2
	RecordCLR    RecordType = 3
)

type Record struct {
	LSN     uint64
	Type    RecordType
	Payload []byte
}

type WAL struct {
	mu         sync.Mutex
	file       *os.File
	nextLSN    uint64
	flushedLSN uint64
	writeOff   int64
}

func Open(path string) (*WAL, []Record, error) {
	f, err := os.OpenFile(path, os.O_CREATE|os.O_RDWR, 0o644)
	if err != nil {
		return nil, nil, err
	}
	records, validOff, maxLSN, err := recoverRecords(f)
	if err != nil {
		_ = f.Close()
		return nil, nil, err
	}
	// 截断崩溃时残留在尾部的半写入字节，保证后续追加从干净边界开始
	if err := f.Truncate(validOff); err != nil {
		_ = f.Close()
		return nil, nil, err
	}
	if _, err := f.Seek(validOff, io.SeekStart); err != nil {
		_ = f.Close()
		return nil, nil, err
	}
	return &WAL{
		file:       f,
		nextLSN:    maxLSN + 1,
		flushedLSN: maxLSN,
		writeOff:   validOff,
	}, records, nil
}

// Append 将记录顺序追加至 OS Page Cache（尚未 fsync 持久化）。
func (w *WAL) Append(typ RecordType, payload []byte) (uint64, error) {
	w.mu.Lock()
	defer w.mu.Unlock()

	lsn := w.nextLSN
	frame := encodeFrame(lsn, typ, payload)
	if _, err := w.file.Write(frame); err != nil {
		return 0, err
	}
	w.nextLSN++
	w.writeOff += int64(len(frame))
	return lsn, nil
}

// Sync 持久化已写入的日志至磁盘，并推进 FlushedLSN。
// 遵循不变量：COMMIT 返回或脏页落盘前，必须确保 FlushedLSN >= 目标 LSN。
func (w *WAL) Sync() (uint64, error) {
	w.mu.Lock()
	defer w.mu.Unlock()

	if err := w.file.Sync(); err != nil {
		return w.flushedLSN, err
	}
	w.flushedLSN = w.nextLSN - 1
	return w.flushedLSN, nil
}

func (w *WAL) FlushedLSN() uint64 {
	w.mu.Lock()
	defer w.mu.Unlock()
	return w.flushedLSN
}

func (w *WAL) Close() error {
	w.mu.Lock()
	defer w.mu.Unlock()
	return w.file.Close()
}

func encodeFrame(lsn uint64, typ RecordType, payload []byte) []byte {
	buf := make([]byte, headerSize+len(payload)+checksumSize)
	binary.LittleEndian.PutUint64(buf[0:8], lsn)
	buf[8] = byte(typ)
	binary.LittleEndian.PutUint32(buf[9:13], uint32(len(payload)))
	copy(buf[headerSize:headerSize+len(payload)], payload)

	crc := crc32.Checksum(buf[:headerSize+len(payload)], castagnoliTable)
	binary.LittleEndian.PutUint32(buf[headerSize+len(payload):], crc)
	return buf
}

// recoverRecords 顺序扫描日志并在遇到尾部半写入/校验失败时停止于最后一条合法记录边界。
func recoverRecords(f *os.File) ([]Record, int64, uint64, error) {
	info, err := f.Stat()
	if err != nil {
		return nil, 0, 0, err
	}
	fileSize := info.Size()
	var (
		off     int64
		maxLSN  uint64
		records []Record
		hdr     [headerSize]byte
	)

	for off < fileSize {
		if fileSize-off < headerSize+checksumSize {
			break // 尾部不足以构成完整最小帧，按撕裂尾截断
		}
		if _, err := f.ReadAt(hdr[:], off); err != nil {
			return nil, 0, 0, err
		}
		lsn := binary.LittleEndian.Uint64(hdr[0:8])
		typ := RecordType(hdr[8])
		payloadLen := int64(binary.LittleEndian.Uint32(hdr[9:13]))
		frameLen := headerSize + payloadLen + checksumSize
		if payloadLen < 0 || off+frameLen > fileSize {
			break // 长度异常或半写入截断
		}

		bodyAndCRC := make([]byte, payloadLen+checksumSize)
		if _, err := f.ReadAt(bodyAndCRC, off+headerSize); err != nil {
			return nil, 0, 0, err
		}
		expectedCRC := binary.LittleEndian.Uint32(bodyAndCRC[payloadLen:])
		crc := crc32.New(castagnoliTable)
		_, _ = crc.Write(hdr[:])
		_, _ = crc.Write(bodyAndCRC[:payloadLen])
		if crc.Sum32() != expectedCRC {
			break // 校验和不匹配，视为崩溃撕裂尾
		}

		records = append(records, Record{
			LSN:     lsn,
			Type:    typ,
			Payload: bodyAndCRC[:payloadLen],
		})
		if lsn > maxLSN {
			maxLSN = lsn
		}
		off += frameLen
	}
	return records, off, maxLSN, nil
}
```

{% note warning %}
**生产增强提示**：上述代码演示了单段 WAL 的核心帧校验逻辑，但严格生产实现中还需区分**“尾部断电半写入（可安全截断）”**与**“日志中段磁盘静默损坏（Bit-rot，绝不能静默截断丢数据，必须直接报错停机等待人工/备库介入）”**；同时新建 WAL 段文件时还需对其**父目录执行 `fsync`**。
{% endnote %}

------

## 八、工业级优化与典型数据库差异

| 机制 / 问题 | PostgreSQL (`pg_wal`) | MySQL InnoDB (`ib_logfile` / `#innodb_redo`) |
| :--- | :--- | :--- |
| **防撕裂页（Torn Page）** | **FPW（Full Page Writes）**：每次 Checkpoint 后某个页**首次**被修改时，将**整页 8KB 镜像**写入 WAL；恢复时直接覆盖受损页 | **Doublewrite Buffer**：刷脏页前先将 16KB 脏页顺序写入共享双写区并落盘，再写主表空间；恢复时用完好副本修复撕裂页 |
| **高并发刷盘优化** | WAL Insert Locks 分片 + Group Commit（`commit_delay` / `commit_siblings`） | 无锁/分段 Log Buffer（MySQL 8.0 `log_writer` / `log_flusher` 线程解耦）+ 三阶段 Binlog/Redo Group Commit |
| **日志延伸价值** | **流复制（Streaming Replication）**、**PITR（按时间点恢复）** | 主从复制主要依赖 Binlog，Redo 专注实例崩溃恢复与两阶段提交（XA）协调 |

除了 DB 内核，在 LSM-Tree 存储引擎（如 **RocksDB / LevelDB**）中，WAL 的角色更为轻量：因为 MemTable 本身就是追加式内存结构且 SSTable 不可变，**RocksDB WAL 仅用于崩溃后恢复尚未 Flush 成 SSTable 的 MemTable，不需要 Undo**。

------

## 九、常见工程陷阱（Pitfalls）

{% note warning %}
1. **误把 `write()` 当作持久化**：POSIX `write()` 只把字节拷贝进内核 OS Page Cache。进程崩溃可能还在缓存里，但**内核恐慌或主机断电会丢失全部未 `fsync` 的日志**。
2. **忽视 `fsync(dir)` 导致新文件元数据丢失**：创建新 WAL 段文件或执行 `rename` 切换段后，如果不对父目录执行 `fsync`，断电重启后新文件名可能直接从目录项中消失。
3. **误用 `Truncate` 吞噬日志中段损坏**：仅当确认损坏位置位于未确认提交的**日志尾部**时才允许截断。若因磁盘坏道导致中段某条记录 CRC 错误而被静默截断，**其后所有已向客户端返回成功的事务都会永久蒸发**。
4. **忽略生理日志与撕裂页的冲突**：如果使用生理日志（依赖旧页结构完好）却既不启用 FPW 也不启用 Doublewrite Buffer，一次刷脏页中途断电就可能让整个数据页不可恢复。
5. **用 `fsync` 串行锁死高并发吞吐**：单条事务持全局锁执行 `fsync` 在 HDD/云盘上往往只有数百 TPS。生产系统必须引入 **Group Commit**（或依据 SLA 配置弱持久化策略，如 `synchronous_commit = off` / `innodb_flush_log_at_trx_commit = 2`，明确接受毫秒级断电窗口）。
6. **忘记为日志归档与复制消费设置上限保护**：长事务、卡死的 Replication Slot 或归档脚本失败都会阻止旧 WAL 回收，最终写满磁盘直接导致整库宕机。
{% endnote %}

------

## 十、总结

WAL 机制之所以历经数十年仍是存储系统的绝对基石，在于它用**极简的两条不变量**——`PageLSN <= FlushedLSN`（先写日志再刷页）与 `CommitLSN <= FlushedLSN`（先刷日志再确认提交）——把随机写入的沉重代价转移到后台异步路径，同时借助 **LSN 顺序性、生理日志、Fuzzy Checkpoint、ARIES 三阶段恢复与 CLR 补偿记录**，在任意崩溃乃至“恢复中再崩溃”的极端故障下依然收敛于强一致状态。在工程落地中，只需补齐 **CRC 校验与 Torn-Tail/Mid-Corruption 区分、防撕裂页保护（FPW/Doublewrite）、Group Commit 以及日志回收监控** 四道防线，就能构建出可靠且高吞吐的持久化基座。