---
title: LLM 推理与工程实践：Prompt Cache（前缀缓存）原理、架构与优化详解
date: 2026-03-27 06:24:00
tags:
  - 2026
  - AI
  - LLM
categories:
  - AI
  - LLM
mathjax: true
---

> **Prompt Cache（提示词缓存，在推理引擎中常称为 Prefix Caching / Context Caching）** 是一种**跨请求（Cross-Request）复用 Prefill 阶段 KV 状态**的推理加速与降本机制。当多个请求共享完全相同的前缀词元（Token）序列时，系统跳过对该前缀的重复前向计算，直接从缓存中读取已生成的 **KV Cache**，仅对新增后缀执行 Prefill 并继续 Decode。

{% note info %}
与 **KV Cache** 的层次关系：**KV Cache** 解决的是**单个请求内部**从 Prefill 到 Decode 各生成步之间的复用；**Prompt Cache** 则建立在 KV Cache 之上，解决的是**多个请求之间**（如多轮对话、Agent 循环、共享系统提示词/长文档 RAG）对相同前缀 Prefill 计算的复用。二者均**不改变模型在精确匹配条件下的理论数学输出**。
{% endnote %}
------

## 一、核心概念与边界澄清

### 1.1 关键概念定义

- **Exact Prefix Match（严格前缀匹配）**：Prompt Cache 生效的充要条件。只有从序列第 $0$ 个词元起**逐 Token 完全一致**的连续前缀（通常还需满足缓存块对齐或最小长度阈值）才能命中缓存；前缀中哪怕修改一个空格、标点或 JSON 键顺序，都会导致该位置及其后的所有缓存全部失效。
- **Cache Block / Chunk（缓存块）**：推理引擎管理前缀缓存的最小物理粒度（常见如 $16$、$32$ 或 $64$ 个 Token），用于配合 PagedAttention 实现按块索引、引用计数与 LRU 驱逐。
- **Cache Breakpoint（缓存断点）**：显式缓存协议中由调用方标注的边界位置，指示服务端将从请求开头至该断点为止的上下文前缀持久化，供后续请求命中。
- **TTL（Time To Live，生存时间）**：缓存条目在未被访问或写入后允许驻留的最长有效时长；超期后自动回收，避免冷数据长期占据高成本显存/内存。
- **TTFT（Time To First Token，首字延迟）**：从请求发起至返回首个输出词元的延迟。在长上下文场景下，Prefill 计算主导 TTFT，而 Prompt Cache 直接压缩的正是这部分耗时。
- **Implicit Caching vs. Explicit Caching**：
  - **隐式缓存（Implicit / Automatic）**：服务端自动识别并复用公共前缀（如 vLLM APC、SGLang RadixAttention、部分云端 API 的自动前缀缓存），调用方无需修改请求结构；
  - **显式缓存（Explicit）**：调用方通过 `cache_control` 断点或独立缓存资源句柄显式声明“缓存哪些前缀、保留多久”。

### 1.2 易混淆概念对比：Prompt Cache vs. KV Cache vs. Semantic Cache

| 对比维度 | KV Cache | Prompt Cache (Prefix Cache) | Semantic Cache (语义缓存) |
| :--- | :--- | :--- | :--- |
| **复用粒度** | 单请求内（Decode 步间） | 跨请求（相同前缀 KV 状态） | 跨请求（相似提问的最终文本答案） |
| **匹配机制** | 无需匹配（同请求顺序追加） | **逐 Token 严格前缀匹配** | 向量嵌入相似度（$cosine > \theta$） |
| **缓存内容** | 当前请求各层历史 $K, V$ 张量 | 公共前缀各层 $K, V$ 张量 | LLM 最终生成的完整响应文本 |
| **输出一致性** | 完全一致（无损） | 基本完全一致（浮点微差内） | **可能失真**（误命中相似但不同语义的问题） |
| **适用场景** | 所有自回归生成请求 | 多轮对话、Agent 循环、固定长文档问答 | 高频重复 FAQ、客服标准问答 |

------

## 二、底层工作原理：从 Token 序列到 KV 复用

### 2.1 跨请求前缀复用流程

{% mermaid %}
flowchart TB
    subgraph Req1["请求 1：写入前缀"]
        R1["[System + Tools + Doc] + Q₁"] --> M1{"前缀索引查找"}
        M1 -->|"未命中 (Cold)"| P1["完整 Prefill<br/>计算前缀 + Q₁ 的 KV"]
        P1 --> Store[("Prefix KV Store<br/>保存前缀 KV 状态")]
        P1 --> D1["Decode → Answer₁"]
    end

    subgraph Req2["请求 2：命中共享前缀"]
        R2["[System + Tools + Doc] + Q₂"] --> M2{"前缀索引查找"}
        M2 -->|"命中前缀! (Warm)"| Load["直接挂载已缓存的<br/>前缀 KV Blocks"]
        Store --> Load
        Load --> P2["增量 Prefill<br/>仅计算后缀 Q₂"]
        P2 --> D2["Decode → Answer₂"]
    end
{% endmermaid %}

在标准自回归解码器中，因果掩码（Causal Mask）保证任意位置 $i$ 的隐藏状态与 $K_i, V_i$ **严格只依赖 $0 \dots i$ 的前缀**，不受后续 $i+1 \dots n$ 后缀内容的影响。因此只要两个请求的开头 $0 \dots p-1$ 完全相同，这段前缀在每一层的 $K, V$ 矩阵都是可以直接跨请求复用的纯函数结果。

### 2.2 两种主流索引数据结构

1. **链式块哈希表（Chained Block Hashing，以 vLLM APC 为代表）**
   将 Token 序列按固定块大小（如 $B = 16$）切分，每个完整块的索引键不仅依赖**本块 Token**，还必须混入**上一块的哈希值**：
   $$H_0 = \text{Hash}(\text{Salt},\; T_{0:B})$$
   $$H_k = \text{Hash}(H_{k-1},\; T_{kB:(k+1)B}), \qquad k \ge 1$$
   其中 $\text{Salt}$ 通常包含模型版本、量化配置或租户命名空间标识。**引入 $H_{k-1}$ 是数学上的关键**：即使两个不同请求在各自中部恰好出现同一段 16 个词元（内容相同但上文不同），因前缀哈希 $H_{k-1}$ 不同，最终计算出的 $H_k$ 截然不同，从而**严格杜绝上文错配的 KV 污染**。
   - **优点**：$O(1)$ 哈希查找，结构简单，与 PagedAttention 物理块天然一一对应；
   - **局限**：通常只对**已填满的整块**建索引，末尾不足一块的零碎 Token 需重新计算。

2. **基数树（Radix Tree，以 SGLang RadixAttention 为代表）**
   将所有历史请求的 Token 序列及其对应的 KV 物理索引组织成一棵压缩前缀树（Radix Tree）：每条边代表一段连续的 Token 子序列，节点指向对应的 KV 显存槽位。
   - 新请求到来时沿树执行最长公共前缀匹配（Longest Prefix Match）；
   - 当分叉发生在一整条边的中间位置时，自动**分裂节点（Edge Split）**；
   - 显存紧张时，优先按 LRU 策略从**引用计数为 0 的叶子节点**逐级向上驱逐（Evict）。
   - **优点**：支持任意粒度（非固定块边界）的细粒度前缀共享，天然契合树状搜索（ToT）、多分支 Agent 探索与多轮对话。

### 2.3 链式块哈希匹配示例（Python）

以下最小示例展示确定性链式块哈希前缀索引的核心逻辑，清晰体现“**任意一个 Token 改动，会使该块及其后全部块失配**”的性质：

```python
import hashlib
import struct
from dataclasses import dataclass


def hash_block(parent_hash: bytes, tokens: tuple[int, ...], namespace: str = "") -> bytes:
    """使用确定性 SHA-256（跨进程稳定，切勿使用 Python 内置 randomized hash()）。"""
    h = hashlib.sha256()
    if not parent_hash and namespace:
        # 仅在根块注入模型版本/租户命名空间隔离，防止跨租户或跨模型误命中
        h.update(namespace.encode("utf-8"))
        h.update(b"|")
    h.update(parent_hash)
    h.update(struct.pack(f"<{len(tokens)}I", *tokens))
    return h.digest()


@dataclass
class CachedBlock:
    kv_block_id: int
    tokens: tuple[int, ...]


class PrefixBlockIndex:
    def __init__(self, block_size: int = 16, namespace: str = "default"):
        self.block_size = block_size
        self.namespace = namespace
        self._table: dict[bytes, CachedBlock] = {}
        self._next_block_id = 0

    def match_and_register(self, token_ids: list[int]) -> tuple[list[int], int]:
        """
        返回 (命中的物理块 ID 列表, 命中前缀覆盖的 Token 数量)。
        遇到首个未命中块即停止匹配（后续块必然也无法复用），并为新整块分配缓存槽位。
        """
        hit_block_ids: list[int] = []
        hit_tokens = 0
        still_matching = True
        parent_hash = b""

        # 仅索引完整块，末尾不足 block_size 的尾部保留给本次 Prefill 计算
        num_full_blocks = len(token_ids) // self.block_size
        for i in range(num_full_blocks):
            start = i * self.block_size
            chunk = tuple(token_ids[start : start + self.block_size])
            key = hash_block(parent_hash, chunk, self.namespace)

            if still_matching and key in self._table:
                hit_block_ids.append(self._table[key].kv_block_id)
                hit_tokens += self.block_size
            else:
                still_matching = False
                if key not in self._table:
                    self._table[key] = CachedBlock(
                        kv_block_id=self._next_block_id, tokens=chunk
                    )
                    self._next_block_id += 1
            parent_hash = key

        return hit_block_ids, hit_tokens


if __name__ == "__main__":
    index = PrefixBlockIndex(block_size=4, namespace="model-v1:tenant-a")
    req_1 = [10, 20, 30, 40, 50, 60, 70, 80, 91, 92]
    req_2 = [10, 20, 30, 40, 50, 60, 70, 80, 99, 98]  # 第 3 块（末尾未满）变化
    req_3 = [10, 20, 30, 99, 50, 60, 70, 80, 91, 92]  # 第 1 块末尾改动，级联失效

    print("req_1:", index.match_and_register(req_1))  # 命中 0 tokens
    print("req_2:", index.match_and_register(req_2))  # 命中 8 tokens（前 2 块）
    print("req_3:", index.match_and_register(req_3))  # 命中 0 tokens（链式哈希级联失效）
```

------

## 三、隐式缓存 vs. 显式缓存

不同推理引擎与 LLM API 提供商在缓存控制面上形成了两种典型范式：

| 对比维度 | 隐式前缀缓存（Implicit / Automatic） | 显式断点 / 上下文缓存（Explicit） |
| :--- | :--- | :--- |
| **接入方式** | 零代码侵入，服务端自动检测公共前缀 | 调用方显式标记断点（如 `cache_control`）或创建缓存对象 |
| **代表实现** | vLLM APC、SGLang RadixAttention、OpenAI / DeepSeek 自动缓存 | Anthropic Prompt Caching、Google Gemini Explicit Context Caching |
| **计费特征** | 通常无额外写入溢价，命中时按折价读取（具体依平台策略而定） | 通常包含**写入溢价**（如 $1.25\times$ / 更长 TTL 更高）+ **读取低折价**（如 $0.1\times$） |
| **可控性** | 依赖服务端内部 LRU 与路由调度，命中率受并发压力影响 | 断点位置与 TTL 明确可控，适合精细化编排多层前缀 |
| **典型适用场景** | 通用多轮对话、自建推理集群、快速接入降本 | 超长固定文档/代码库、高频复杂 Agent、严格成本预算系统 |

{% note info %}
工程细节：**缓存并非“写了就一定立省”**。绝大多数平台都设有**最小前缀长度门槛**（短于阈值的系统提示词不会被缓存），并且显式缓存存在有限 TTL（每次命中通常刷新计时）以及可能的**缓存写入溢价**。同时，Tokenizer 的**边界合并效应**（例如前一段末尾字符与下一段开头字符拼接后被 BPE 合并成新 Token）也会悄然破坏前缀边界匹配。
{% endnote %}

------

## 四、经济学与延迟模型（TTFT 与盈亏平衡）

### 4.1 成本盈亏平衡推导

假设一段静态前缀包含 $P$ 个 Token，标准输入单价为 $c$（元/Token）。启用 Prompt Cache 后：
- **首次写入单价系数**为 $w \ge 1$（无写入溢价的隐式缓存取 $w = 1$）；
- **后续命中读取单价系数**为 $0 \le r < 1$。

在 TTL 有效窗口内，若该前缀共被 $N$ 个请求使用（1 次写入 + $N - 1$ 次读取命中）：

- **无缓存总成本**：$C_{\text{raw}} = N \cdot P \cdot c$
- **有缓存总成本**：$C_{\text{cache}} = \big(w + (N - 1)\, r\big) \cdot P \cdot c$

当 $C_{\text{cache}} < C_{\text{raw}}$ 时开始产生净收益，解得**盈亏平衡最小复用次数**：

$$N > 1 + \frac{w - 1}{1 - r}$$

**典型参数代入示例**（仅作模型说明，具体系数以实际平台为准）：
- 若 $w = 1.0,\ r = 0.1$（无写入溢价）：只要出现第 $1$ 次命中（$N \ge 2$），立刻节省 $45\%$ 前缀费用；
- 若 $w = 1.25,\ r = 0.1$：临界点 $N > 1 + \frac{0.25}{0.9} \approx 1.28$，即 **$N = 2$（写 1 次 + 读 1 次）即回本**（总计 $1.35$ vs. $2.0$，净省 $32.5\%$）；若命中 $10$ 次（$N = 10$），总成本仅 $2.15$ vs. $10.0$，净省 **$78.5\%$**；
- 若长 TTL 档位 $w = 2.0,\ r = 0.1$：临界点 $N > 1 + \frac{1}{0.9} \approx 2.11$，**至少需要 $N = 3$ 次使用才回本**。如果每个请求前缀只用一次就过期失效，开启高写入溢价缓存反而会增加成本！

### 4.2 缓存命中率与 TTFT 加速比

生产观测中最核心的指标是 **Token 级前缀缓存命中率（Cache Hit Rate, CHR）**：

$$\text{CHR} = \frac{\sum_{i} P_{\text{hit}, i}}{\sum_{i} P_{\text{total}, i}}$$

由于 Prefill 阶段中注意力的自注意力计算具有随序列长度超线性的趋势（且长文本计算开销高），当请求总输入为 $S = S_{\text{hit}} + S_{\text{miss}}$ 时，TTFT 近似由“缓存加载时间 + 增量后缀 Prefill 时间”构成：

$$\text{TTFT}_{\text{cached}} \approx T_{\text{load}}(S_{\text{hit}}) + T_{\text{compute}}(S_{\text{miss}} \mid S_{\text{hit}})$$

只要 $S_{\text{hit}}$ 驻留在 GPU HBM（或高带宽主机内存 PCIe/NVLink 直传）中，$T_{\text{load}}$ 远低于重新执行完整 $L$ 层 Transformer 前向计算的 $T_{\text{compute}}(S_{\text{hit}})$，TTFT 通常可下降 **$50\%\text{–}90\%$**。

------

## 五、生产级架构：多级存储与前缀感知路由

### 5.1 多级 KV Cache 池化（Tiered KV Offloading）

GPU HBM 容量昂贵且有限，高并发下热门 Prompt Cache 容易被新请求频繁驱逐导致“缓存抖动（Cache Thrashing）”。现代推理基础设施（如 LMCache、Mooncake、vLLM/SGLang 集成扩展）普遍构建三级存储层次：

1. **L1（GPU HBM）**：纳秒/微秒级延迟，存放当前活跃及最高频前缀；
2. **L2（CPU Host DRAM）**：数十至数百 GB 甚至 TB 级容量，经 PCIe/NVLink 高速换入换出，承接被 HBM 驱逐的温前缀；
3. **L3（本地 NVMe SSD / 分布式共享存储）**：用于存放超长静态语料（如全仓库代码、法规手册）的冷前缀 KV 块，配合 **PD 分离（Prefill–Decode Disaggregation）** 架构跨节点传输复用。

{% note info %}
权衡边界：将 KV Cache 从 L2/L3 加载回 GPU 的代价是否划算，取决于**传输带宽与重算 FLOPs 的比值**。对于极短前缀（如几百 Token），网络/PCIe 传输开销可能大于直接在 GPU 上重算；因此分层卸荷主要在**长上下文（数千至数十万 Token）**与**多副本共享**时显现显著净收益。
{% endnote %}

### 5.2 前缀感知负载均衡（Prefix-Aware Routing）

在多副本部署的 LLM 服务集群中，**传统的轮询（Round-Robin）或纯随机负载均衡是 Prompt Cache 的头号杀手**——同一会话或同系统前缀的连续请求被均匀打散到 $M$ 个副本上，各副本各自重复 Prefill，全局命中率瞬间暴跌至 $1/M$。

解决方案是在网关层引入**前缀感知路由器（Prefix-Aware / Cache-Aware Router）**：

{% mermaid %}
flowchart LR
    Req["并发请求<br/>(前缀 Hash / Session ID)"] --> Router{"前缀感知路由器<br/>(一致性哈希 / 全局 Radix 索引)"}
    Router -->|"优先路由至已命中节点<br/>(负载未过载时)"| W1["推理副本 #1<br/>持有 Prefix A 的 KV"]
    Router -->|"Prefix B"| W2["推理副本 #2<br/>持有 Prefix B 的 KV"]
    Router -->|"过载兜底 / 新前缀"| W3["推理副本 #3<br/>(空闲)"]
{% endmermaid %}

优秀的路由策略需在**缓存局部性（Locality）**与**副本负载均衡（Load Balance）**之间动态权衡：只有当目标缓存副本的队列深度未超过阈值时才粘性路由；一旦发生严重热点倾斜（如某个爆款 Agent 前缀打满单卡），立即溢出转发到次优空闲副本或触发跨节点 KV 复制。

------

## 六、Agent 与 RAG 场景工程最佳实践（及常见陷阱）

Prompt Cache 对请求构造细节极为敏感，工程上最容易出现“代码看似没变，命中率却只有 10%”的情况。

### 6.1 黄金布局原则：“静态置顶，动态置尾”

严格按照**变化频率从低到高**组织 Prompt 分段（如使用显式断点，优先将断点置于高复用层的边界）：

1. **最稳定层**：核心 System Prompt 与全局安全规则；
2. **工具定义层**：完整 MCP / Function Calling Tool Schema（务必固定列表顺序）；
3. **长背景资料层**：共享知识库文档、项目代码索引或固定 Few-Shot 示例；
4. **对话/执行轨迹层**：严格**只追加（Append-Only）**的历史消息与工具返回结果；
5. **最易变层**：当前用户最新提问、动态时间戳、请求 Trace ID、临时 RAG 召回片段。

### 6.2 高频失效陷阱与排查清单

| 现象 / 陷阱 | 根因解析 | 修复措施 |
| :--- | :--- | :--- |
| **每轮请求命中率几乎为 0** | 在 System Prompt 开头注入了 `当前时间: 2026-04-07 14:23:05` 或随机 `request_id` | 将动态时间/ID 移至最末尾的 User 消息或元数据尾块，或将时间按天/小时截断 |
| **Tool Schema 微小抖动导致全盘失效** | Python `dict` / Go `map` 序列化顺序不固定，或每轮根据意图动态增删工具子集 | 序列化 JSON 时开启确定性键排序（`sort_keys=True`）；**宁可保留固定全量工具集**，也不要在多轮循环中频繁增删前置工具列表 |
| **Agent 压缩上下文后 TTFT 突然飙升** | 采用“每轮删掉最早 1 条旧消息”的逐条滑动窗口，导致每轮前缀起点都前移并完全失效 | 改为**批量分阶段压缩（Batch Compaction）**：达到高水位阈值时再一次性摘要压缩并重设断点，让压缩前的数十轮保持高命中 |
| **中间修改旧消息破坏 KV 复用** | 为了“节省 Token”而在新轮次中就地改写/裁剪某条历史 Tool 输出 | 历史已发消息视为**不可变（Immutable）**；超长工具输出在**首次写入前**就先做摘要或落盘句柄化 |
| **显式缓存成本不降反升** | 在频繁变化的一次性请求或短文本上开启高写入溢价缓存，复用次数低于盈亏平衡点 $N$ | 按业务场景统计实际 Reuse Count，仅在满足 $N > 1 + \frac{w-1}{1-r}$ 的稳定前缀上打断点 |
| **跨租户数据安全与侧信道风险** | 多租户共用缓存命名空间时，攻击者可通过观测 TTFT 差异探测他人是否发送过特定前缀（Timing Side-Channel） | 对多租户严格将 `tenant_id` / 权限域纳入缓存隔离键（Salt），**禁止跨敏感权限边界共享前缀缓存** |

{% note info %}
与模型更新的兼容性：**任何模型权重切换、LoRA 适配器切换、Tokenizer 升级或量化精度变更，都会使历史 KV Cache 数学失效**。在灰度发布或滚动更新推理服务时，务必在缓存键中携带不可变的 `model_revision` / `adapter_id` 标识，防止错配造成灾难性幻觉输出。
{% endnote %}

------

## 七、总结

**Prompt Cache** 本质上是将 LLM 推理从“无状态反复阅读”升级为“**前缀状态可寻址复用**”的关键桥梁：在底层，它依托**链式块哈希**或 **Radix Tree** 实现严格 Token 级匹配与 KV 复用；在系统层，它通过**多级存储卸载**与**前缀感知路由**应对集群扩容与热点压力；在应用层，它要求开发者践行**“静态置顶、动态置尾、确定性序列化、历史只追加”**的 Prompt 工程纪律。只要命中率与盈亏平衡模型设计得当，Prompt Cache 往往是 LLM 与 Agent 系统投入产出比最高的延迟与成本优化手段。