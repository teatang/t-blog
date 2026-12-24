---
title: Chroma（ChromaDB）使用与架构详解
date: 2026-07-19 06:24:00
tags:
  - 2026
  - AI
  - RAG
  - 向量
categories:
  - AI
  - 向量
mathjax: true
---

> **Chroma（ChromaDB）** 是一款开源的 AI 原生向量/嵌入数据库（Embedding Database），专为大模型应用（RAG、语义检索、Agent 记忆）设计。它的核心特点是**极简的开发者接口与渐进式架构**：既可以在单个 Python 进程内以嵌入式方式零依赖持久化运行（SQLite + HNSWlib），也可以部署为独立 HTTP 服务，或在分布式场景下演进为基于 Rust 与对象存储的云原生架构。

{% note info %}
核心定位：在向量数据库选型光谱中，Chroma 位于**低心智负担与 AI 原生工作流**一侧——它屏蔽了复杂的集群运维与多表建模，默认将“向量 + 原文 + 元数据 + 嵌入函数”打包为统一抽象。
{% endnote %}

------

## 一、关键概念定义

* **Tenant（租户）与 Database（数据库）**：Chroma 的顶层逻辑隔离层级遵循 `Tenant -> Database -> Collection -> Record`。默认存在 `default_tenant` 与 `default_database`，可在多项目或多客户场景下实现命名空间隔离。
* **Collection（集合）**：逻辑上等价于关系型数据库中的“表”。每个 Collection 内部的所有向量必须拥有**一致的维度**与**相同的距离空间（Distance Space）**。
* **Record（记录）**：写入 Collection 的最小数据单元，包含：
  * `ids`：唯一字符串主键（必填）；
  * `embeddings`：浮点数向量数组（可选；省略时由绑定在集合上的嵌入函数自动计算）；
  * `documents`：原始文本内容（用于自动向量化及 `where_document` 全文过滤）；
  * `metadatas`：单层扁平键值字典，值类型支持 `str`、`int`、`float`、`bool`（用于 `where` 标量过滤）；
  * `uris`：可选字段，指向图像等外部多模态资源地址。
* **Embedding Function（嵌入函数）**：将文本列表批量转换为向量列表的回调接口。若创建集合时既未显式传入 `embeddings` 也未指定 `embedding_function`，Chroma 会默认下载并通过 ONNX Runtime 运行本地模型 **`all-MiniLM-L6-v2`**（384 维）。
* **Segment（段）**：Chroma 内部将存储与检索拆分为两类独立段：
  * **Metadata Segment**：存储主键、文档原文、元数据索引与全文检索结构；
  * **Vector Segment**：维护近似最近邻（ANN）向量索引。
* **Distance Space（距离空间）**：决定向量间相似度/距离的计算方式，支持 `l2`（默认）、`cosine` 与 `ip`。**Chroma 始终返回距离值（Distance），数值越小表示越相似**。
* **WAL / `embeddings_queue`**：单机持久化模式下写入 `chroma.sqlite3` 的预写队列，用于保障崩溃恢复，并按阈值批量刷入 HNSW 磁盘索引。

------

## 二、存储架构与部署模式

### 2.1 单机嵌入式架构（SQLite + HNSWlib）

在本地持久化模式（`PersistentClient`）及单机服务端（`chroma run`）下，Chroma 采用**元数据落盘 SQLite + 向量落盘 HNSWlib 二进制段**的混合存储结构：

{% mermaid %}
flowchart TB
    Client["应用进程 / HttpClient"] --> Server["Chroma API 层"]

    subgraph LocalEngine["单机存储与检索内核"]
        SQL[("chroma.sqlite3<br/>• 租户/数据库/集合元信息<br/>• documents 与 metadatas KV<br/>• FTS5 全文索引<br/>• embeddings_queue (WAL)")]
        MemBuf["内存写入缓冲区<br/>(Brute-force 扫描)"]
        HNSW["HNSWlib 向量段<br/>&lt;segment-uuid&gt;/<br/>• header.bin / data_level0.bin<br/>• link_lists.bin / length.bin"]
    end

    Server -->|1. 事务持久化记录与 WAL| SQL
    SQL -->|2. 增量加载未建图向量| MemBuf
    MemBuf -->|3. 达到 sync_threshold 刷盘| HNSW
    Server -->|where / where_document| SQL
    SQL -->|允许 ID 集合 (Allow List)| HNSW
    HNSW --> Merge["结果归并 Top-K 与距离排序"]
    MemBuf --> Merge
{% endmermaid %}

磁盘目录结构如下：

```text
chroma_data/
├── chroma.sqlite3                     # 元数据、文档原文、FTS5 全文索引、WAL 队列
└── <vector-segment-uuid>/             # 集合对应的 HNSW 向量段持久化目录
    ├── header.bin                     # 维度、元素容量上限、图参数等头信息
    ├── data_level0.bin                # 第 0 层原始向量数据与邻居表
    ├── length.bin                     # 向量长度/附加元信息
    ├── link_lists.bin                 # 高层跳跃表连边关系
    └── index_metadata.pickle          # 外部字符串 ID 与内部整型 Label 映射
```

### 2.2 分布式云原生架构（Chroma 1.0+ Rust 内核）

为突破单机 SQLite 锁竞争与 HNSW 全内存驻留瓶颈，Chroma 1.0+ 使用 **Rust** 重写核心服务端并引入存算分离架构：

{% mermaid %}
flowchart LR
    SDK["Client SDK"] --> FE["Query Frontend<br/>(无状态接入 / 路由)"]
    FE -->|写入| Log["Log Service<br/>(持久化追加日志)"]
    FE -->|元信息| SysDB["SysDB<br/>(Tenant/Collection/Segment 元数据)"]
    FE -->|检索| Query["Query Service<br/>(无状态查询节点)"]
    Log --> Compactor["Compactor<br/>(异步压缩 / 构建索引)"]
    Compactor --> OSS[("对象存储 S3 / GCS<br/>• Blockfile (元数据)<br/>• SPANN 索引 (向量分片)")]
    Compactor --> SysDB
    OSS --> Query
{% endmermaid %}

* **Blockfile**：面向云对象存储设计的不可变列式/B+树风格数据块，替代单机 SQLite 承担分布式元数据与全文倒排存储。
* **SPANN 变体索引**：将海量向量聚类切分为大量倒排 posting list 存放在对象存储中，查询节点仅常驻轻量聚类中心索引并按需拉取热点分片，显著降低内存成本。

### 2.3 四种运行模式选型

| 模式 | 初始化方式 | 外部依赖 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **内存模式** | `chromadb.EphemeralClient()` | 无 | 单元测试、临时脚本 |
| **本地持久化** | `chromadb.PersistentClient(path=...)` | 无 | 单进程 CLI、桌面应用、原型验证 |
| **独立 C/S 模式** | `chroma run` + `HttpClient` | 独立 Chroma 进程 | **多 Worker Web 后端**、跨语言共享 |
| **分布式集群** | K8s 部署 / Chroma Cloud | 对象存储 + 服务组件 | 大规模多租户、高可用存算分离 |

------

## 三、距离度量与过滤机制

### 3.1 三种距离函数与换算公式

Chroma 底层 HNSWlib 统一遵循 **“距离越小越相似”** 的语义：

| 配置值 (`space`) | 计算公式 | 值域 | 使用提示 |
| :--- | :--- | :--- | :--- |
| **`l2`**（默认） | $d_{\text{L2}}(\mathbf{u}, \mathbf{v}) = \sum_{i=1}^{d} (u_i - v_i)^2$ | $[0, +\infty)$ | **平方欧氏距离**（未开平方）；完全相同为 `0` |
| **`cosine`** | $d_{\text{cos}}(\mathbf{u}, \mathbf{v}) = 1 - \dfrac{\mathbf{u} \cdot \mathbf{v}}{\|\mathbf{u}\|_2 \|\mathbf{v}\|_2}$ | $[0, 2]$ | `0` 为同向完全一致，`1` 为正交，`2` 为反向 |
| **`ip`** | $d_{\text{ip}}(\mathbf{u}, \mathbf{v}) = 1 - \mathbf{u} \cdot \mathbf{v}$ | $(-\infty, +\infty)$ | 向量**已做 $L_2$ 归一化**时，排序结果与 `cosine` 等价 |

将 `cosine` 距离转换为常见的余弦相似度（Cosine Similarity）：

$$\text{similarity}_{\text{cos}}(\mathbf{u}, \mathbf{v}) = 1 - d_{\text{cos}}(\mathbf{u}, \mathbf{v})$$

因此，若业务设定“仅保留余弦相似度 $\ge 0.75$ 的召回片段”，过滤条件应写为 **`distance <= 0.25`**。

### 3.2 查询过滤表达式

Chroma 区分两套过滤参数：

1. **元数据过滤（`where`）**：
   * 比较：`$eq`、`$ne`、`$gt`、`$gte`、`$lt`、`$lte`；
   * 集合：`$in`、`$nin`；
   * 逻辑：`$and`、`$or`（**多个条件必须用 `$and` / `$or` 列表显式包裹**）。
2. **文档文本过滤（`where_document`）**：
   * 子串：`$contains`、`$not_contains`（借助底层 FTS5 / 倒排加速）；
   * 正则：`$regex`、`$not_regex`（Chroma 1.0+ 支持）；
   * 逻辑：`$and`、`$or`。

> **低选择性过滤警告**：Chroma 会先从 Metadata Segment 取出满足过滤条件的允许 ID 集合，再约束 HNSW 搜索。如果过滤比例极高（例如仅保留全局 $0.1\%$ 的数据），图遍历容易因为大量邻居被过滤标记而损失召回或变慢；此类强隔离维度（如租户）应优先拆分为独立的 Collection 或 Database。

------

## 四、Python 编程实践（`chromadb`）

### 4.1 生产推荐写法：显式传入 `embeddings`

相比将 Embedding HTTP 调用隐藏在 `EmbeddingFunction` 回调内部，生产 RAG 服务通常更推荐**在业务层显式完成批量向量化（便于做限流、重试、缓存与异步并发）**，再直接将 `embeddings` 写入和查询 Chroma：

```bash
pip install -U chromadb
```

```python
from __future__ import annotations

import chromadb


def create_collection_example(path: str = "./chroma_data") -> None:
    client = chromadb.PersistentClient(path=path)

    # Chroma 1.0+ 推荐使用 configuration={"hnsw": {...}}；
    # 若使用旧版 0.4/0.5，对应写法为 metadata={"hnsw:space": "cosine", "hnsw:M": 16}
    collection = client.get_or_create_collection(
        name="knowledge_chunks",
        configuration={
            "hnsw": {
                "space": "cosine",
                "ef_construction": 200,
                "max_neighbors": 16,  # 等价于 HNSW 的 M
                "ef_search": 100,
            }
        },
    )

    # 1. 幂等批量写入（upsert: id 存在则覆盖更新，不存在则新增）
    collection.upsert(
        ids=["c1", "c2", "c3"],
        embeddings=[
            [0.90, 0.10, 0.05, 0.00],
            [0.10, 0.92, 0.08, 0.01],
            [0.88, 0.12, 0.06, 0.02],
        ],
        documents=[
            "Milvus 采用存算分离与 Sealed Segment 架构",
            "PostgreSQL 配合 pgvector 适合强事务一致性场景",
            "Chroma 单机模式使用 SQLite 与 HNSWlib 持久化",
        ],
        metadatas=[
            {"topic": "vector_db", "year": 2024, "published": True},
            {"topic": "rdbms", "year": 2025, "published": True},
            {"topic": "vector_db", "year": 2025, "published": True},
        ],
    )

    # 2. 向量近邻检索 + 元数据复合过滤 + 文档子串过滤
    res = collection.query(
        query_embeddings=[[0.89, 0.11, 0.04, 0.01]],
        n_results=2,
        where={
            "$and": [
                {"topic": {"$eq": "vector_db"}},
                {"year": {"$gte": 2024}},
                {"published": True},
            ]
        },
        where_document={"$contains": "架构"},
        include=["documents", "metadatas", "distances"],  # ids 始终自动返回
    )

    for doc_id, doc, meta, dist in zip(
        res["ids"][0],
        res["documents"][0],
        res["metadatas"][0],
        res["distances"][0],
    ):
        sim = 1.0 - dist  # cosine 距离转换为余弦相似度
        print(f"id={doc_id} | sim={sim:.4f} | dist={dist:.4f} | meta={meta} | doc={doc}")

    # 3. 纯标量查询与分页遍历（不触发向量索引计算）
    rows = collection.get(
        where={"year": {"$eq": 2025}},
        limit=50,
        offset=0,
        include=["documents", "metadatas"],
    )
    print(f"2025 records: {len(rows['ids'])}")

    # 4. 仅更新文档或元数据（未传字段保持原样）
    collection.update(
        ids=["c3"],
        metadatas=[{"topic": "vector_db", "year": 2025, "published": False}],
    )

    # 5. 按 ID 或条件删除
    collection.delete(ids=["c2"])


if __name__ == "__main__":
    create_collection_example()
```

### 4.2 独立服务端与异步客户端（Web 生产部署）

对于 FastAPI / Gunicorn 等多进程服务，必须将 Chroma 作为独立进程运行，通过 HTTP 协议访问，彻底规避 SQLite 多进程文件锁冲突：

```bash
chroma run --path /var/lib/chroma --host 0.0.0.0 --port 8000
```

```python
import asyncio
import chromadb


async def async_ping() -> None:
    client = await chromadb.AsyncHttpClient(
        host="127.0.0.1",
        port=8000,
        tenant="default_tenant",
        database="default_database",
    )
    # 返回服务端纳秒级时间戳，适合用于健康检查
    print("heartbeat:", await client.heartbeat())


asyncio.run(async_ping())
```

------

## 五、HNSW 参数调优与容量规划

| 参数（1.0+ `configuration.hnsw` / 旧版 `metadata`） | 典型默认值 | 调优作用与权衡 |
| :--- | :--- | :--- |
| **`space`** / `hnsw:space` | `l2` | **创建后不可修改**；归一化语义 Embedding 推荐 `cosine` |
| **`max_neighbors`** / `hnsw:M` | `16` | 每个节点最大双向边数；增大可提升高维 Recall，同时线性增加内存与图体积 |
| **`ef_construction`** / `hnsw:construction_ef` | `100` | 构建期候选队列大小；越大索引质量越高，但写入吞吐越低 |
| **`ef_search`** / `hnsw:search_ef` | `100` | 查询期搜索宽度；直接决定 Recall@K 与 P99 延迟（需 $\ge$ `n_results`） |
| **`sync_threshold`** / `hnsw:sync_threshold` | `1000` | 未建图增量缓冲达到该条数后刷盘同步到 HNSW 索引 |

**单机内存粗略估算**：对于 $N$ 条维度为 $d$ 的 `float32` 向量与 `max_neighbors = M` 的 HNSW 图，仅向量本体与图邻接表的常驻内存下界约为：

$$\text{Memory}_{\text{HNSW}} \approx N \times \big(4d + 8 \cdot 2M\big)$$

例如 100 万条 1536 维 `float32` 向量（$M = 16$），原始向量约 $6.14\text{ GB}$，加上图边、元数据映射与运行期缓冲，单机至少需规划 **$10 \sim 12\text{ GB}$** RAM。超过千万级向量时，应评估分布式 Chroma 或其他支持量化/磁盘索引的向量数据库（如 Qdrant、Milvus）。

------

## 六、备份恢复与常见工程陷阱

### 6.1 一致性备份要点

单机 Chroma 的状态**同时分布在 `chroma.sqlite3`（含 SQLite WAL 文件）和各 `<uuid>/` HNSW 目录**中：
* **切忌在持续写入期间直接 `cp` 目录**，否则 SQLite 记录数与 HNSW 磁盘索引状态可能错位，重启后导致索引损坏或数据丢失；
* 安全做法是**先停服务/停写**确保完成落盘同步，或依赖底层支持原子性的文件系统快照（如 ZFS / EBS Snapshot）；
* 在 RAG 系统中，始终将原始文档库或业务数据库视为唯一真值源（Source of Truth），确保向量库可随时按批重建。

### 6.2 高频工程陷阱（Pitfalls）

{% note warning %}
1. **误把 `distances` 当成相似度分数**：`cosine` 距离为 `0.15` 代表相似度高达 `0.85`；若误按 `dist > 0.7` 做相关性阈值过滤，会把全部高质量召回结果丢弃。
2. **多 Worker 进程共享同一个 `PersistentClient` 目录**：如 `uvicorn --workers 4` 直接各自打开 `./chroma_data`，会立即触发 **`database is locked`** 异常甚至损坏 HNSW segment 文件。多进程架构务必改用 `chroma run` + `HttpClient` / `AsyncHttpClient`。
3. **未显式传 `embeddings` 也未指定 `embedding_function`**：会静默尝试联网下载默认 `all-MiniLM-L6-v2`（约 80 MB），在离线/受限网络容器内会启动失败，且极易在后续切换 1024/1536 维模型时触发维度不匹配错误。
4. **多条件 `where` 省略 `$and`**：如 `where={"topic": "vector_db", "year": 2025}` 会抛出参数校验错误，必须包裹为 `where={"$and": [{"topic": "vector_db"}, {"year": 2025}]}`。
5. **在 `metadatas` 中写入列表或嵌套字典**：Chroma 标量元数据仅接受扁平的基础类型（`str`、`int`、`float`、`bool`），嵌套 JSON 应提前拆平或序列化为字符串。
6. **试图原地修改已创建集合的 `space`**：距离度量决定了 HNSW 建图的底层几何拓扑，一旦创建不可变更；更换度量必须新建集合并重新写入。
7. **高频删除导致 Tombstone 膨胀**：HNSWlib 对删除记录主要做标记而非立即释放图节点空间，高频删改场景长期运行会出现检索变慢与磁盘/内存碎片增长，需要定期重建集合或评估针对更新优化的方案。
{% endnote %}

------

## 七、总结

Chroma 的核心竞争力在于**以极低的工程门槛覆盖 AI 应用的完整检索闭环**：本地开发期用 `PersistentClient` 即可快速验证语义检索与过滤逻辑，进入多进程 Web 生产环境后切换至独立 `chroma run` + `HttpClient` / `AsyncHttpClient`，并严格遵循**显式向量化与绑定模型、正确换算 Distance 与 Similarity、规范扁平元数据与 `$and` 过滤、原子停写备份**这几条工程红线。当数据规模或混合检索复杂度超越单机边界时，再结合分布式 Chroma、Qdrant 或 Milvus 做平滑演进。