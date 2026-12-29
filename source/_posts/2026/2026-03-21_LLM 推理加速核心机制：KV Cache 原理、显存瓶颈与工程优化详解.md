---
title: LLM 推理加速核心机制：KV Cache 原理、显存瓶颈与工程优化详解
date: 2026-03-21 06:24:00
tags:
  - 2026
  - AI
  - LLM
categories:
  - AI
  - LLM
mathjax: true
---

> **KV Cache（Key–Value 缓存）** 是自回归（Autoregressive）Decoder-only Transformer 在推理阶段的核心状态复用机制。它利用**因果掩码（Causal Mask）的不变性**，将每一层已计算过的历史词元键向量（Key）与值向量（Value）缓存在显存中，避免在生成每个新词元时对完整前缀序列重复执行前向投影，从而以**显存空间换取计算时间**。

{% note info %}
本质权衡：**KV Cache 不改变模型的数学输出，也不减少单次生成的最终权重读取量**。它消除的是历史前缀的重复 $Q, K, V$ 投影、MLP 与层归一化计算，使推理引擎能够把单步 Decode 的注意力计算复杂度从 $O(t^2)$ 降至 $O(t)$——但代价是将 LLM 推理从**计算受限（Compute-Bound）**迅速推向**显存容量与带宽受限（Memory-Bound）**。
{% endnote %}
------

## 一、核心概念与问题背景

### 1.1 关键概念定义

- **自回归生成（Autoregressive Generation）**：模型每步仅预测一个新词元 $x_t$，再将其拼接至输入序列末尾继续预测 $x_{t+1}$，直至生成结束符 `<EOS>` 或达到最大长度上限。
- **Prefill（预填充阶段）**：对用户输入的完整 Prompt（长度 $S_p$）执行一次并行前向计算，生成首个输出词元并初始化全部层的 KV Cache。该阶段计算密度高，属于典型的 **Compute-Bound**。
- **Decode（解码阶段）**：自第 2 个输出词元开始，每次仅将上一步生成的单个词元送入模型，读取并追加更新 KV Cache。该阶段计算量极小但每步都需搬运全部模型权重与历史 KV Cache，属于典型的 **Memory-Bandwidth Bound**。
- **算术强度（Arithmetic Intensity）**：算法每搬运 1 Byte 显存数据所执行的浮点运算次数（单位：$\text{FLOPs/Byte}$）。当算术强度低于 GPU 的计算/带宽比（Ridge Point）时，算子性能完全由显存带宽（HBM Bandwidth）决定。
- **HBM / SRAM**：GPU 显存层次结构中，HBM（高带宽显存）容量大但带宽相对有限；片上 SRAM（Shared Memory / Register）速度极快但容量很小（每 SM 仅百 KB 级）。

### 1.2 为什么可以缓存 $K$、$V$，而不需要缓存 $Q$？

在因果自注意力（Causal Self-Attention）中，任意位置 $i$ 的输出严格只依赖位置 $j \le i$ 的信息：

$$z_i = \sum_{j=1}^{i} \frac{\exp\!\left(\frac{q_i^\top k_j}{\sqrt{d_k}}\right)}{\sum_{u=1}^{i} \exp\!\left(\frac{q_i^\top k_u}{\sqrt{d_k}}\right)}\, v_j$$

观察生成第 $t$ 个词元时的计算依赖关系，可以得出三条决定性性质：

1. **历史 $K, V$ 严格不变**：只要前缀词元 $x_1, \dots, x_{t-1}$ 已经确定，因果掩码保证后续新增词元 $x_t$ 不会影响任何历史隐藏状态 $h_1, \dots, h_{t-1}$，因此每一层对应的 $k_j, v_j$（$j < t$）**在后续所有解码步中恒定不变**，可直接复用。
2. **历史 $Q$ 永不再被访问**：计算第 $t$ 步的新隐藏状态只需要最新查询向量 $q_t$ 与所有键值 $K_{1:t}, V_{1:t}$ 交互；历史查询向量 $q_1, \dots, q_{t-1}$ 在各自生成完毕后即失去作用，无需缓存。
3. **无缓存的冗余爆炸**：若不使用 KV Cache，生成 $N$ 个输出词元需要执行 $N$ 次完整长度的矩阵乘法，总注意力计算量随序列长度呈三次方量级增长（$\sum_{t=1}^{N} t^2 \sim O(N^3)$）；启用 KV Cache 后，每次 Decode 仅执行向量-矩阵乘（GEMV），总注意力计算量降至 $O(N^2)$（单步 $O(t)$）。

------

## 二、KV Cache 运行机制与 Prefill / Decode 流程

{% mermaid %}
flowchart TB
    subgraph Prefill["Prefill 阶段（并行处理 Prompt x₁..xₚ）"]
        P_In["输入序列 [B, S_p, d_model]"] --> P_QKV["并行投影 Q, K, V"]
        P_QKV --> P_Attn["因果自注意力<br/>输出首词元 x_{p+1}"]
        P_QKV -->|"写入全部层"| Cache[("KV Cache (显存)<br/>K: [1..p], V: [1..p]")]
    end

    subgraph Decode["Decode 阶段（第 t 步，单词元 x_t）"]
        D_In["单词元 [B, 1, d_model]"] --> D_QKV["仅计算 q_t, k_t, v_t<br/>(并施加位置 t 的 RoPE)"]
        D_QKV -->|"追加 k_t, v_t"| Cache
        Cache -->|"读取 K_{1:t}, V_{1:t}"| D_Attn["单步 Attention<br/>q_t · K_{1:t}ᵀ → Softmax → · V_{1:t}"]
        D_QKV --> D_Attn
        D_Attn --> D_Out["预测下一词元 x_{t+1}"]
    end

    Prefill --> Decode
{% endmermaid %}

工程上，每一层（Layer $l = 1, \dots, L$）都维护独立的一对缓存张量，逻辑形状通常为：

$$K^{(l)}_{\text{cache}},\, V^{(l)}_{\text{cache}} \in \mathbb{R}^{B \times H_{kv} \times S_{\text{cur}} \times d_h}$$

其中 $B$ 为并发批大小（Batch Size），$H_{kv}$ 为 KV 头数，$S_{\text{cur}}$ 为当前已缓存序列长度，$d_h$ 为单头维度。

{% note info %}
**关于位置编码（RoPE）的关键细节**：在采用旋转位置编码（RoPE）的现代 LLM 中，标准 MHA/GQA 实现缓存的 $K$ 是**已经施加绝对位置旋转矩阵 $R_p$ 之后的 $k_p^{\text{rot}} = R_p k_p$**。因此在 Prefill 或 Decode 写入缓存前，必须传入正确的全局位置偏移量 `position_id`（`start_pos`），一旦写入后，后续步骤无需也不应再对历史 $K$ 重复施加 RoPE。
{% endnote %}

------

## 三、显存占用公式与硬件带宽瓶颈

### 3.1 KV Cache 显存计算公式

设模型共有 $L$ 个 Transformer 层、并发请求数为 $B$、单请求总序列长度（Prompt + Output）为 $S$、每层 KV 头数为 $H_{kv}$、单头维度为 $d_h$、元素数据类型字节数为 $b$（FP32 取 $4$，FP16/BF16 取 $2$，FP8/INT8 取 $1$），因需同时存储 $K$ 和 $V$ 两份张量，显存占用为：

$$\text{Memory}_{\text{KV}} = 2 \times B \times L \times S \times H_{kv} \times d_h \times b \quad \text{(Bytes)}$$

### 3.2 主流模型实算对照（BF16，$b = 2$）

| 模型规格 | $L$ | $H_q$ | $H_{kv}$ | $d_h$ | 单请求单 Token 开销 | 单请求 8K ($8192$) | 单请求 128K ($131072$) | $B=32,\ S=8\text{K}$ 总开销 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Llama-3 8B** (GQA 4:1) | 32 | 32 | 8 | 128 | $128\text{ KiB}$ | $1.0\text{ GiB}$ | $16.0\text{ GiB}$ | $32.0\text{ GiB}$ |
| **Llama-3 70B** (GQA 8:1) | 80 | 64 | 8 | 128 | $320\text{ KiB}$ | $2.5\text{ GiB}$ | $40.0\text{ GiB}$ | $80.0\text{ GiB}$ |
| **Llama-2 7B** (MHA 1:1) | 32 | 32 | 32 | 128 | $512\text{ KiB}$ | $4.0\text{ GiB}$ | $64.0\text{ GiB}$ | $128.0\text{ GiB}$ |

上表揭示了两个生产现实：
1. **长上下文下 KV Cache 可反超模型权重本身**：BF16 精度下 Llama-3 8B 权重约 $16\text{ GB}$，仅**单个** 128K 上下文请求的 KV Cache 就达 $16\text{ GiB}$。
2. **GQA 带来数倍容量收益**：Llama-3 8B 与 Llama-2 7B 同为 32 层、$d_h=128$，仅因 $H_{kv}$ 从 32 降至 8，单 Token KV Cache 直接缩减为原来的 $1/4$。

### 3.3 为什么 Decode 阶段受制于显存带宽？

在单个 Batch Size（$B=1$）的 Decode 步骤中，每次读取一层的 $K_{\text{cache}}, V_{\text{cache}}$（共 $2 \cdot S \cdot H_{kv} \cdot d_h \cdot b$ Bytes），执行的点积与加权求和浮点运算总数约为 $4 \cdot S \cdot H_q \cdot d_h$ FLOPs。其注意力算子算术强度约为：

$$\text{AI}_{\text{attn}} \approx \frac{4 \cdot S \cdot H_q \cdot d_h}{2 \cdot S \cdot H_{kv} \cdot d_h \cdot b} = \frac{2}{b} \cdot \frac{H_q}{H_{kv}} \quad (\text{FLOPs/Byte})$$

在 BF16（$b = 2$）下：
- 对于 MHA（$H_q / H_{kv} = 1$），$\text{AI}_{\text{attn}} \approx 1\text{ FLOP/Byte}$；
- 对于 8:1 的 GQA（$H_q / H_{kv} = 8$），$\text{AI}_{\text{attn}} \approx 8\text{ FLOPs/Byte}$。

而现代数据中心 GPU（如 H100 SXM5，BF16 算力约 $989\text{ TFLOPS}$，HBM3 带宽约 $3.35\text{ TB/s}$）的计算/带宽平衡点（Ridge Point）高达：

$$\text{Ridge Point}_{\text{H100}} \approx \frac{989\text{ TFLOPS}}{3.35\text{ TB/s}} \approx 295\text{ FLOPs/Byte}$$

算术强度远低于 $295$，意味着 **Decode 阶段绝大部分时间里 GPU 算力单元都在空闲等待数据从 HBM 搬运到片上 SRAM**。这也是为什么增大 Batch Size（Continuous Batching）与压缩 KV 体积能同时显著提升推理吞吐（tokens/s）。

------

## 四、PyTorch 最小 KV Cache 实现（预分配缓冲区 + GQA）

在手写推理代码时，应避免每步调用 `torch.cat` 反复分配并拷贝整段历史张量（会产生严重显存碎片与 $O(S^2)$ 拷贝开销）。以下示例展示更贴近工程实践的**静态预分配缓冲区（Static Cache）**写法，同时兼容 Prefill、Chunked Prefill 与单步 Decode：

```python
import math
import torch
import torch.nn as nn
import torch.nn.functional as F


class KVCache:
    """单层静态预分配 KV Cache，消除每步 torch.cat 的重复拷贝开销。"""

    def __init__(
        self,
        max_batch_size: int,
        n_kv_heads: int,
        max_seq_len: int,
        head_dim: int,
        device: torch.device | str = "cpu",
        dtype: torch.dtype = torch.bfloat16,
    ):
        shape = (max_batch_size, n_kv_heads, max_seq_len, head_dim)
        self.k = torch.zeros(shape, device=device, dtype=dtype)
        self.v = torch.zeros(shape, device=device, dtype=dtype)

    def update(
        self, start_pos: int, k_new: torch.Tensor, v_new: torch.Tensor
    ) -> tuple[torch.Tensor, torch.Tensor]:
        # k_new, v_new: [B, n_kv_heads, seq_len, head_dim]
        bsz, _, seq_len, _ = k_new.shape
        end_pos = start_pos + seq_len
        self.k[:bsz, :, start_pos:end_pos, :] = k_new
        self.v[:bsz, :, start_pos:end_pos, :] = v_new
        # 返回切片视图（零拷贝），包含从 0 到 end_pos 的完整有效历史
        return (
            self.k[:bsz, :, :end_pos, :],
            self.v[:bsz, :, :end_pos, :],
        )


class CachedGQAAttention(nn.Module):
    def __init__(self, d_model: int, n_heads: int, n_kv_heads: int):
        super().__init__()
        assert d_model % n_heads == 0 and n_heads % n_kv_heads == 0
        self.n_heads = n_heads
        self.n_kv_heads = n_kv_heads
        self.head_dim = d_model // n_heads
        self.n_rep = n_heads // n_kv_heads

        self.w_q = nn.Linear(d_model, n_heads * self.head_dim, bias=False)
        self.w_k = nn.Linear(d_model, n_kv_heads * self.head_dim, bias=False)
        self.w_v = nn.Linear(d_model, n_kv_heads * self.head_dim, bias=False)
        self.w_o = nn.Linear(n_heads * self.head_dim, d_model, bias=False)

    def forward(
        self,
        x: torch.Tensor,
        kv_cache: KVCache,
        start_pos: int,
    ) -> torch.Tensor:
        # Prefill 时 seq_len > 1, start_pos = 0
        # Decode 时 seq_len = 1, start_pos = 当前已生成总长度
        bsz, seq_len, _ = x.shape

        q = self.w_q(x).view(bsz, seq_len, self.n_heads, self.head_dim).transpose(1, 2)
        k = self.w_k(x).view(bsz, seq_len, self.n_kv_heads, self.head_dim).transpose(1, 2)
        v = self.w_v(x).view(bsz, seq_len, self.n_kv_heads, self.head_dim).transpose(1, 2)

        # (真实模型中，此处使用 position_ids = [start_pos .. start_pos+seq_len-1] 对 q, k 施加 RoPE)

        # 写入缓存并获取 [B, n_kv_heads, total_len, head_dim]
        k_full, v_full = kv_cache.update(start_pos, k, v)
        total_len = k_full.shape[2]

        # GQA 键值头扩展（实际 CUDA Kernel 中直接按索引广播读，无需显式 copy）
        if self.n_rep > 1:
            k_full = k_full.repeat_interleave(self.n_rep, dim=1)
            v_full = v_full.repeat_interleave(self.n_rep, dim=1)

        scores = torch.matmul(q, k_full.transpose(-2, -1)) / math.sqrt(self.head_dim)

        # Prefill 或 Chunked Prefill (seq_len > 1) 需要因果掩码：
        # 查询局部索引 i 对应全局位置 start_pos + i，只能看到列 j <= start_pos + i
        if seq_len > 1:
            q_pos = torch.arange(start_pos, start_pos + seq_len, device=x.device)[:, None]
            k_pos = torch.arange(total_len, device=x.device)[None, :]
            scores = scores.masked_fill(k_pos > q_pos, float("-inf"))

        # Decode (seq_len == 1) 时 q 位于最后，可合法访问全部 0..start_pos，无需掩码
        attn = F.softmax(scores, dim=-1)
        out = torch.matmul(attn, v_full)
        out = out.transpose(1, 2).contiguous().view(bsz, seq_len, -1)
        return self.w_o(out)
```

------

## 五、生产级 KV Cache 优化技术全景

面对高并发与百万级上下文需求，工业界推理引擎（vLLM、SGLang、TensorRT-LLM 等）围绕**压缩、分页、复用、量化与驱逐**构建了五层优化体系。

### 5.1 显存管理革命：PagedAttention

传统推理框架为每个请求一次性预留 `max_seq_len` 连续显存，导致严重的三类浪费：
- **内部碎片（Internal Fragmentation）**：实际生成远短于预留上限；
- **预留浪费（Over-reservation）**：未来可能用到的槽位提前独占显存，压低最大并发 Batch；
- **外部碎片（External Fragmentation）**：变长请求释放后留下无法拼合的小块空洞。

**PagedAttention**（vLLM 核心技术）借鉴操作系统虚拟内存分页思想，将每个请求的逻辑 KV Cache 切分为固定大小的 **Block（如每块 16 或 32 个 Token）**，通过 **Block Table** 动态映射到显存中**不连续的物理块**：

{% mermaid %}
flowchart LR
    subgraph ReqA["请求 A（逻辑连续）"]
        A0["Block 0<br/>(System Prompt)"]
        A1["Block 1<br/>(User Q_A)"]
        A2["Block 2<br/>(Answer A)"]
    end

    subgraph ReqB["请求 B（逻辑连续）"]
        B0["Block 0<br/>(System Prompt)"]
        B1["Block 1<br/>(User Q_B)"]
    end

    subgraph Phys["GPU 物理显存 Block Pool（按需分配，非连续）"]
        P0["Phys #0: System Prompt"]
        P1["Phys #1: Answer A"]
        P2["Phys #2: (空闲)"]
        P3["Phys #3: User Q_B"]
        P4["Phys #4: User Q_A"]
    end

    A0 -->|"引用计数=2"| P0
    B0 -->|"共享 (COW)"| P0
    A1 --> P4
    A2 --> P1
    B1 --> P3
{% endmermaid %}

PagedAttention 将 KV Cache 显存浪费从 $60\%\text{–}80\%$ 压低至 **$4\%$ 以下**，并且天然通过**引用计数 + 写时复制（Copy-on-Write）**支持 Beam Search、Parallel Sampling 以及跨请求共享前缀。

### 5.2 架构级压缩：GQA、MQA 与 MLA

在模型设计层面直接削减每 Token 的 KV 表示维度：
- **GQA（Grouped-Query Attention）**：将多个 Query 头分组共享同一组 KV 头（如 Llama-3 / Qwen 系列），是当前最通用的平衡方案。
- **MLA（Multi-Head Latent Attention，DeepSeek-V2/V3 等）**：不再直接缓存展开后的多头 $K, V$，而是通过低秩联合投影只缓存极紧凑的潜在向量 $c_t^{KV}$（以及一小段解耦的 RoPE 位置键 $k_t^R$）。在推理时利用矩阵乘法结合律，将解压缩矩阵吸收到 $W_Q$ 和 $W_O$ 中，在不牺牲多头表达力的前提下将 KV Cache 压缩至常规 GQA 的数分之一。

### 5.3 计算与缓存复用：Prefix Caching / RadixAttention

在多轮对话、长系统提示词（System Prompt）、RAG 共享参考文档与 Agent 循环执行中，大量请求共享完全相同的前缀词元序列。

- **Automatic Prefix Caching（APC / vLLM）** 与 **RadixAttention（SGLang）** 将已计算过的 KV Blocks 组织成哈希表或基数树（Radix Tree），并按 LRU 策略驻留显存。
- 新请求到来时直接复用命中前缀对应的 KV Cache，仅对新增后缀执行 Prefill，可成倍降低首字延迟（TTFT）并节省大量算力。

### 5.4 KV Cache 量化（Quantization）

将 KV Cache 从 BF16/FP16（16-bit）压缩至 **FP8 / INT8（8-bit）** 甚至 **INT4（4-bit）**：
- FP8 / INT8 KV Cache 通常即可将显存容量与带宽压力直接减半，且在大多数常规对话与代码任务中精度损失极小；
- 但 **Key 向量通常存在明显的通道级离群值（Outlier Channels）**，若使用粗糙的逐张量对称量化容易损伤长上下文“大海捞针（Needle-in-a-Haystack）”检索能力，因此生产中常采用**逐头/逐通道/分组非对称量化**（如 KIVI、FP8 E4M3 配合动态缩放因子）。

### 5.5 驱逐与窗口裁剪（Eviction & Hybrid Attention）

当上下文突破物理显存极限时，可按模型特性采用裁剪或混合结构：
- **Sliding Window Attention（SWA）**：模型训练时即规定每层只关注最近 $W$ 个 Token，此时物理 KV Cache 上限恒定为 $O(W)$（环形缓冲区覆盖）；
- **Attention Sink / StreamingLLM**：发现极少数起始词元（如 BOS）长期吸收大量 Softmax 概率质量，保留“最开头 $k$ 个 Sink Token + 最近 $W$ 个窗口 Token”即可在无微调条件下实现稳定流式生成（代价是丢弃中段精确记忆）；
- **混合线性/状态空间架构（如 Gated DeltaNet / Mamba + Attention 混合模型）**：仅在少数全局注意力层保留完整 KV Cache，其余层维护恒定大小 $O(1)$ 的循环状态，显著摊薄长序列显存斜率。

------

## 六、常见工程陷阱与调优清单

| 常见问题 | 根因分析 | 解决策略 |
| :--- | :--- | :--- |
| **多轮/并发推理吞吐骤降并频繁 OOM** | 采用静态最大长度预留，或 `torch.cat` 产生大量碎片；KV Cache 占满显存触发请求抢占/重算（Preemption） | 迁移至 vLLM/SGLang 等 PagedAttention 引擎，合理设置 `gpu_memory_utilization` 与 `max_num_batched_tokens` |
| **长上下文开启 KV 量化后召回/引用出错** | Key 矩阵的极端离群维度在粗粒度量化中被截断，打乱注意力分布 | 优先使用 BF16 或 FP8 per-head/per-token 缩放；避免对精确检索任务盲目启用 INT4 KV |
| **Prefix Caching 命中率极低** | 在 System Prompt 开头插入动态时间戳、随机 UUID、不同顺序的 Tool Schema，破坏前缀逐 Token 一致性 | **静态前缀置顶、动态变量置尾**；对工具列表/JSON 键执行确定性字典序序列化 |
| **Chunked Prefill / 自定义实现输出乱码** | 因果掩码偏移错误（漏加 `start_pos`），或对已缓存的历史 $K$ 重复施加了 RoPE | 严格单元测试“一次性 Prefill”与“分块 Prefill + 逐词 Decode”的 Logits 最大误差（应接近数值精度极限） |
| **Agent 多步循环 TTFT 居高不下** | 每轮 `Think–Act–Observe` 都向历史追加新消息并修改中间旧消息，导致缓存全部失效 | 遵循**只追加（Append-Only）**原则维护轨迹；长工具结果截断或句柄化，避免频繁重算全量上下文 |

{% note info %}
与 Agent 架构的联动提示：在现代 Agent 系统中，**Prompt / Prefix Caching 的命中率直接决定了单位任务的推理成本与延迟**。将固定指令、工具定义和稳定的知识文档放在上下文最前端，且绝不要在历史轮次中随意改动已发出的旧消息文本，是同时提升推理效率与降低 API 账单成本最立竿见影的工程手段。
{% endnote %}

------

## 七、总结

**KV Cache** 通过把“重复计算历史前缀”转化为“持久缓存与增量读写”，奠定了现代自回归大模型实时推理的可行性基础；与此同时，它也将系统核心瓶颈从 GPU 算力转移至 **HBM 容量与带宽**。从底层的 **GQA / MLA** 架构级压缩，到运行时的 **PagedAttention 分页管理、Prefix Caching 前缀复用、FP8/INT8 量化与 Chunked Prefill 调度**，整套 LLM 推理优化体系本质上都在围绕同一个目标演进：**用尽可能少的显存字节与带宽搬运，承载尽可能长的上下文与尽可能高的并发吞吐**。