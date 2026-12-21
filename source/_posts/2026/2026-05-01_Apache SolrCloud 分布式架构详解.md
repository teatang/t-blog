---
title: Apache SolrCloud 分布式架构详解
date: 2026-05-01 06:24:00
tags:
  - 2026
  - Solr
  - 中间件
  - 分布式
categories:
  - 中间件
  - Solr
mathjax: true
---

> **SolrCloud** 是 Apache Solr 提供的原生分布式集群模式。它基于 **Apache Lucene** 检索引擎与 **Apache ZooKeeper** 协调服务构建，具备无中心单点故障（SPOF）、自动分片路由、近实时检索（NRT）、副本自动故障转移以及水平扩展能力。

{% note info %}
核心设计哲学：SolrCloud 采用**去中心化的对等节点架构**（所有 Solr 节点均可接收读写请求）与**集中式的状态协调**（依赖 ZooKeeper 维护集群拓扑与配置），从而兼顾了高可用性与数据一致性。
{% endnote %}

------

## 一、核心概念与物理架构

### 1.1 关键概念定义

* **Collection（集合）**：逻辑上的完整索引，相当于关系型数据库中的“库”或“表”。一个 Collection 由一个或多个 Shard 组成，并关联一套共享的配置集（ConfigSet）。
* **Shard（分片）**：Collection 的水平切分单元（Horizontal Partition）。每个 Shard 仅包含全量文档的一个子集，其边界由哈希范围（Hash Range）界定。
* **Replica（副本）**：Shard 的物理实例，在底层对应一个独立的 **Solr Core**（即一个 Lucene 索引实例）。同一 Shard 下的多个 Replica 存储相同的数据子集，用于提供高可用与读负载均衡。
* **Leader（主副本）与 Follower（从副本）**：每个 Shard 内部会通过选举产生唯一的 Leader 节点，负责协调该分片的写入顺序与数据同步；其余副本作为 Follower 接收来自 Leader 的更新或拉取索引段。
* **ZooKeeper Ensemble（协调集群）**：SolrCloud 的“大脑”，负责存储 `state.json`（集群拓扑与分片路由表）、托管 `schema.xml` / `solrconfig.xml` 配置文件、监控节点存活（Ephemeral Nodes）以及协调 Leader 选举。

### 1.2 Replica 的三种类型

自 Solr 7.x 起，SolrCloud 支持按业务读写特征混合部署三种类型的副本：

| 副本类型 | 写入方式 | 事务日志 (tlog) | 本地构建索引 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| **NRT (Near Real-Time)** | 接收 Leader 转发的文档 | 是 | 是 | 默认类型，支持软提交（Soft Commit），适用于对写入可见性要求极高的实时场景 |
| **TLOG** | 接收 Leader 转发的文档 | 是 | 仅 Leader 构建，Follower 定期从 Leader 拉取索引段 | 适用于读多写少场景，可减少 Follower 节点的 CPU 与 GC 开销，同时保留选举为 Leader 的资格 |
| **PULL** | 不直接接收更新请求 | 否 | 否（仅定期从 Leader/TLOG 拉取完整索引段） | 纯读扩展节点，**不参与 Leader 选举**，适合隔离复杂聚合查询与写入负载 |

### 1.3 集群拓扑与容错数学模型

为避免脑裂（Split-Brain），ZooKeeper 集群节点数 $N$ 通常配置为奇数，其法定人数（Quorum）与最大容忍故障节点数 $F$ 满足：

$$
Q = \left\lfloor \frac{N}{2} \right\rfloor + 1, \quad F = \left\lfloor \frac{N - 1}{2} \right\rfloor
$$

例如，3 节点 ZooKeeper 集群（$N=3$）的法定人数 $Q=2$，允许最多 $F=1$ 个节点宕机而不影响集群元数据的读写可用性。

典型的 3 节点 SolrCloud 物理部署架构（包含 1 个 Collection、2 个 Shard、每个 Shard 2 个 Replica）如下所示：

{% mermaid %}

flowchart TB
    subgraph ZK ["ZooKeeper Ensemble (集群大脑)"]
        direction LR
        ZK1["ZK Node 1 (Leader)"]
        ZK2["ZK Node 2 (Follower)"]
        ZK3["ZK Node 3 (Follower)"]
    end

    subgraph Cluster ["SolrCloud 集群 (3 个对等 Solr 节点)"]
        direction LR
        subgraph Node1 ["Solr Node 1"]
            direction TB
            S1L["Shard 1 - Replica 1 (Leader / NRT)"]
            S2F["Shard 2 - Replica 2 (Follower / TLOG)"]
        end
        subgraph Node2 ["Solr Node 2"]
            direction TB
            S1F["Shard 1 - Replica 2 (Follower / TLOG)"]
            S2L["Shard 2 - Replica 1 (Leader / NRT)"]
        end
        subgraph Node3 ["Solr Node 3"]
            direction TB
            S1P["Shard 1 - Replica 3 (PULL)"]
            S2P["Shard 2 - Replica 3 (PULL)"]
        end
    end

    Cluster <-->|"监听状态与心跳 /live_nodes & state.json"| ZK

    %% 节点角色样式定义
    classDef zkLeader fill:#312e81,stroke:#818cf8,stroke-width:2px,color:#e0e7ff,rx:6,ry:6
    classDef zkFollower fill:#1e293b,stroke:#6366f1,stroke-width:1.5px,color:#c7d2fe,rx:6,ry:6
    classDef solrLeader fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#d1fae5,rx:6,ry:6
    classDef solrTlog fill:#1e293b,stroke:#38bdf8,stroke-width:1.5px,color:#e0f2fe,rx:6,ry:6
    classDef solrPull fill:#451a03,stroke:#fbbf24,stroke-width:1.5px,color:#fef3c7,rx:6,ry:6

    %% 应用节点样式
    class ZK1 zkLeader
    class ZK2,ZK3 zkFollower
    class S1L,S2L solrLeader
    class S1F,S2F solrTlog
    class S1P,S2P solrPull

    %% 子图容器样式
    style ZK fill:#0f172a,stroke:#6366f1,stroke-dasharray: 4 4,color:#c7d2fe
    style Cluster fill:transparent,stroke:#475569,stroke-dasharray: 4 4,color:#94a3b8
    style Node1 fill:#0f172a,stroke:#334155,color:#e2e8f0
    style Node2 fill:#0f172a,stroke:#334155,color:#e2e8f0
    style Node3 fill:#0f172a,stroke:#334155,color:#e2e8f0

{% endmermaid %}

------

## 二、分布式写入与路由机制（Write Path）

### 2.1 文档路由算法

SolrCloud 支持两种路由策略决定文档归属的 Shard：

1. **`compositeId`（默认路由）**：对文档主键 `id` 计算 32 位 MurmurHash，将其映射到全量哈希空间 $[-2^{31}, 2^{31}-1]$（即 `0x80000000` 到 `0x7fffffff`）对应的 Shard 区间。支持使用 `!` 作为前缀分隔符（如 `tenantA!doc123`），将同一租户的文档聚集到同一分片以优化局部性。
2. **`implicit`（显式路由）**：不进行哈希计算，直接读取文档中的 `_route_` 字段值（或请求参数）确定目标 Shard 名称，适用于按时间（如按月分片）或业务域手动管理分片的场景。

### 2.2 分布式写入流程

客户端可将索引请求（Update Request）发送至集群中的**任意** Solr 节点，该节点充当协调者（Coordinator）完成路由转发：

{% mermaid %}

sequenceDiagram
    participant C as Client
    participant Coord as 任意 Solr 节点 (Coordinator)
    participant Leader as 目标 Shard Leader
    participant Rep as 同 Shard Follower (NRT/TLOG)

    C->>+Coord: 1. 发送文档写入请求 (doc)
    Coord->>Coord: 2. 查询本地缓存的 ZK state.json 计算哈希路由
    Coord->>+Leader: 3. 转发请求至目标 Shard Leader
    Leader->>Leader: 4. 分配版本号 (_version_)，写入 UpdateLog (tlog) 与本地索引

    rect rgba(52, 211, 153, 0.08)
        par 并行同步至所有副本
            Leader->>+Rep: 5a. 转发带版本号的更新请求
            Rep->>Rep: 5b. 写入本地 tlog (NRT 同时构建索引)
            Rep-->>-Leader: 5c. 返回 ACK 确认
        end
    end

    Leader-->>-Coord: 6. 汇总写入结果
    Coord-->>-C: 7. 返回 HTTP 200 状态

{% endmermaid %}

### 2.3 近实时（NRT）与提交机制

* **UpdateLog (`tlog`)**：类似数据库的 WAL（Write-Ahead Log）。文档在写入内存索引前先追加到 `tlog`，确保节点异常崩溃重启后可通过重放日志恢复未落盘的数据。
* **Soft Commit（软提交）**：刷新内存中的 Lucene `IndexWriter` 并打开新的 `IndexSearcher`，使新写入的文档**立即可被检索**，但不执行 `fsync` 刷盘，也不截断 `tlog`。
* **Hard Commit（硬提交）**：触发底层 `fsync` 将内存段持久化到磁盘，更新 Lucene `segments_N` 提交点，并截断旧的 `tlog` 文件以释放磁盘空间。

------

## 三、分布式检索机制（Read Path）

当客户端向任意 Solr 节点发起查询请求时，SolrCloud 采用经典的 **Scatter-Gather（分散-聚合）两阶段检索协议**：

1. **第一阶段（Query Phase / 分散查询）**：
   * 协调节点从每个 Shard 的所有健康副本（`NRT`、`TLOG` 或 `PULL`）中，通过负载均衡算法各选取一个副本。
   * 协调节点向这些选中的副本并行发送查询请求，仅要求返回匹配文档的唯一标识 `id` 与相关性得分 `score`（即 `fl=id,score`），以及聚合统计信息（如 Facet 计数）。
   * 协调节点收集所有分片返回的 Top $K$ 列表，在内存中进行全局归并排序，确定最终胜出的全局 Top $K$ 文档 ID 集合。
2. **第二阶段（Fetch Phase / 聚合取回）**：
   * 协调节点根据全局 Top $K$ 文档所属的分片，仅向对应的分片副本发送精确 ID 查询，拉取完整的存储字段（Stored Fields）。
   * 组装最终的 JSON/XML 响应体返回给客户端。

{% note info %}
分布式 IDF 偏差问题：默认情况下，各分片仅使用本地索引的词频统计（Local TF-IDF）计算得分。若各分片文档分布不均，可能导致评分偏差。在严谨的排序场景下，可在 `solrconfig.xml` 中配置 `<statsCache class="org.apache.solr.search.stats.ExactStatsCache"/>` 以启用全局词频统计同步。
{% endnote %}

------

## 四、高可用与故障转移（Failover）

SolrCloud 依赖 ZooKeeper 的 **临时节点（Ephemeral Node）** 与 **Watcher 回调机制** 实现自动化故障感知与恢复：

1. **节点下线感知**：每个在线 Solr 节点都会在 ZooKeeper 的 `/live_nodes` 路径下创建临时节点并维持心跳。当某节点宕机或网络分区超时（超过 `zkClientTimeout`）时，ZooKeeper 自动删除该临时节点，并通知集群更新路由视图，停止向失效副本分发读请求。
2. **Leader 自动选举**：若宕机节点包含某个 Shard 的 Leader，同 Shard 下具备选举资格的存活副本（`NRT` 或 `TLOG`）会立即利用 ZooKeeper 的**临时顺序节点（Sequential Ephemeral Node）**抢占选举权，序号最小的副本晋升为新 Leader。
3. **副本恢复机制（Recovery）**：当故障节点重启并重新加入集群时，新副本会向当前 Leader 发起同步：
   * **PeerSync**：若离线期间写入量较小且差距仍在 Leader 的 `tlog` 保留窗口内（默认最近 100 条更新），则仅通过 `tlog` 增量重放即可完成追平。
   * **Replication（全量复制）**：若差距过大，则直接从 Leader 节点拉取完整的 Lucene 索引快照文件，完成后将状态标记为 `ACTIVE` 对外提供服务。

------

## 五、编程实践：ZooKeeper 感知客户端连接

在生产环境中，业务应用**不应**直接硬编码单个 Solr 节点的 HTTP 地址（否则会丧失负载均衡与节点容灾能力），而应使用具备 ZooKeeper 感知能力的客户端（如 Java 的 `CloudSolrClient` 或 Python 的 `pysolr.SolrCloud`）。客户端会直连 ZooKeeper 获取 `state.json`，在本地完成路由计算与节点健康检查。

以下为使用 Python `pysolr` 连接 SolrCloud 集群的示例：

```python
import pysolr

# 1. 配置 ZooKeeper 集群地址列表，而非单个 Solr HTTP 地址
ZK_HOSTS = "10.0.1.11:2181,10.0.1.12:2181,10.0.1.13:2181"
COLLECTION_NAME = "orders_collection"

# 2. 初始化 ZooKeeper 感知的客户端实例
zookeeper = pysolr.ZooKeeper(ZK_HOSTS)
solr_cloud = pysolr.SolrCloud(zookeeper, COLLECTION_NAME, timeout=10)

# 3. 写入文档：客户端会自动依据路由规则优先路由或通过健康节点转发
docs = [
    {"id": "tenantA!1001", "title": "分布式搜索引擎实战", "price": 89.0},
    {"id": "tenantB!1002", "title": "ZooKeeper 核心原理", "price": 75.5},
]
# commit=False 交由服务端 solrconfig.xml 中的 autoCommit/autoSoftCommit 策略控制
solr_cloud.add(docs, commit=False)

# 4. 执行分布式检索：客户端自动从健康副本中负载均衡发起请求
results = solr_cloud.search("title:分布式", **{
    "rows": 10,
    "fl": "id,title,price,score",
    "sort": "score desc"
})

print(f"命中文档总数: {results.hits}")
for doc in results:
    print(f"ID: {doc['id']} | 标题: {doc['title']} | 得分: {doc['score']}")
```

------

## 六、生产环境调优与最佳实践

1. **独立部署 ZooKeeper 集群**：严禁在生产环境中使用 Solr 内置的 Embedded ZooKeeper；应部署独立的 3 节点或 5 节点 ZooKeeper Ensemble，并为其配置独立的 SSD 磁盘以保证 `txlog` 写入低延迟。
2. **合理规划分片数（Shard Count）**：Shard 数量在 Collection 创建后无法直接缩减（扩容需使用 `SPLITSHARD` API）。应根据单分片建议容量（通常控制单 Shard 索引体积在 20GB–50GB 或文档数千万级以内）提前规划，避免过度分片（Oversharding）导致分散-聚合阶段的网络开销激增。
3. **控制内存分配与 OS Page Cache**：Lucene 底层重度依赖操作系统的 `MMapDirectory` 内存映射机制。生产环境应**避免将全部物理内存分配给 Solr JVM Heap**，建议 JVM 堆内存不超过物理内存的 50%（通常控制在 8GB–31GB 之间以保留指针压缩特性），将剩余内存留给 OS Page Cache 缓存倒排索引文件。
4. **善用 `autoSoftCommit` 与 `autoCommit`**：禁止客户端在每次 `add` 请求时携带 `commit=true`（频繁触发 Hard Commit 会导致严重的磁盘 I/O 抖动与 Segment 碎片化）。应统一在 `solrconfig.xml` 中配置合理的 `autoSoftCommit`（如 1000ms）与 `autoCommit`（如 15000ms，`openSearcher=false`）。