---
title: Transformer 注意力机制中 Q、K、V 原理与工程实现详解
date: 2026-03-19 06:24:00
tags:
  - 2026
  - AI
  - LLM
  - Transformer
categories:
  - AI
  - LLM
mathjax: true
---

> 在 Transformer 架构中，**Q（Query，查询）、K（Key，键）、V（Value，值）** 是驱动**缩放点积注意力（Scaled Dot-Product Attention）**的三个线性投影表示。它们将一个离散的词元序列映射为**可微分的软内容寻址（Soft Content-Based Addressing）**过程：每个位置发出 Query 表达“需要什么信息”，序列中所有位置通过 Key 宣告“拥有什么特征”，二者相似度经归一化后作为权重，对 Value 承载的实际语义内容进行加权聚合。

{% note info %}
核心认知澄清：**Q、K、V 并非预先手工定义的语义标签（如“主语/谓语”），也不是数据库中的硬哈希键值。** 它们是输入隐藏状态经过三组可学习权重矩阵 $W_Q, W_K, W_V$ 线性变换后得到的连续向量；其分工完全由反向传播在训练过程中自发涌现，而注意力打分只依赖 $Q$ 与 $K$ 的内积，不直接涉及 $V$。
{% endnote %}
------

## 一、核心概念与设计动机

### 1.1 关键概念定义

- **输入表示 $X$**：当前层接收的隐藏状态矩阵（底层为词元嵌入与位置编码之和），形状为 $X \in \mathbb{R}^{n \times d_{\text{model}}}$，其中 $n$ 为序列长度，$d_{\text{model}}$ 为模型隐藏维度。
- **投影矩阵 $W_Q, W_K, W_V$**：三组独立的可学习参数矩阵，分别将输入映射至查询空间、键空间与值空间：
  $$W_Q \in \mathbb{R}^{d_{\text{model}} \times d_k}, \quad W_K \in \mathbb{R}^{d_{\text{model}} \times d_k}, \quad W_V \in \mathbb{R}^{d_{\text{model}} \times d_v}$$
- **Query（查询矩阵 $Q$）**：$Q = X W_Q \in \mathbb{R}^{n \times d_k}$。第 $i$ 行 $q_i$ 表示位置 $i$ 当前上下文所主动检索的特征需求。
- **Key（键矩阵 $K$）**：$K = X W_K \in \mathbb{R}^{n \times d_k}$。第 $j$ 行 $k_j$ 表示位置 $j$ 对外暴露的、用于被匹配检索的索引特征。
- **Value（值矩阵 $V$）**：$V = X W_V \in \mathbb{R}^{n \times d_v}$。第 $j$ 行 $v_j$ 表示一旦位置 $j$ 被匹配命中后，实际向外传递的信息载荷。
- **Attention Score / Weight（注意力分数 / 权重）**：
  - 未归一化相似度分数矩阵 $S = \frac{Q K^\top}{\sqrt{d_k}} + M \in \mathbb{R}^{n \times n}$；
  - 经逐行 Softmax 归一化后的概率分布矩阵 $A = \text{softmax}(S) \in \mathbb{R}^{n \times n}$，满足 $A_{ij} \ge 0$ 且 $\sum_{j=1}^{n} A_{ij} = 1$。
- **输出表示 $Z$**：$Z = A V \in \mathbb{R}^{n \times d_v}$，即每个位置依据注意力权重对全部候选 Value 向量做凸组合（Convex Combination）后的新表示。

### 1.2 为什么不直接计算 $X X^\top$，而要拆出 $Q, K, V$？

假设省略投影矩阵，直接令 $A = \text{softmax}(X X^\top / \sqrt{d})$ 并输出 $A X$，会带来三个本质缺陷：

1. **打破对称性，解耦“查找”与“被查找”**：$X X^\top$ 是严格对称矩阵，意味着“$i$ 对 $j$ 的关注度”被迫等于“$j$ 对 $i$ 的关注度”。但自然语言与程序结构具有强非对称性（例如代词“它”需要强烈关注前文名词“服务器”，而“服务器”未必需要回看“它”）。独立的 $W_Q$ 与 $W_K$ 允许相似度矩阵非对称。
2. **解耦“匹配特征”与“传递内容”**：用于判断是否相关的特征（如句法角色、实体指代线索）与真正需要向后传递的语义内容（如实体的状态、属性）并不相同。分离 $W_V$ 后，模型无需在同一个几何方向上同时迎合内积匹配与信息聚合两个目标。
3. **支持跨模态与跨序列对齐**：在交叉注意力（Cross-Attention）中，查询与键值来自完全不同的序列（甚至不同模态），显式分离 $Q$ 与 $(K, V)$ 是建立异构信息桥接的前提。

------

## 二、数学推导：Scaled Dot-Product Attention

### 2.1 完整计算公式与张量维度流

标准缩放点积注意力定义为：

$$\text{Attention}(Q, K, V) = \text{softmax}\!\left(\frac{Q K^\top}{\sqrt{d_k}} + M\right) V$$

其中 $\text{softmax}$ 沿最后一维（即键维度 $j$）独立计算：

$$A_{ij} = \frac{\exp(S_{ij})}{\sum_{t=1}^{n_k} \exp(S_{it})}, \qquad z_i = \sum_{j=1}^{n_k} A_{ij} v_j$$

{% mermaid %}
flowchart LR
    XQ["Query 源输入<br/>[n_q, d_model]"] -->|"× W_Q"| Q["Q<br/>[n_q, d_k]"]
    XK["Key/Value 源输入<br/>[n_k, d_model]"] -->|"× W_K"| K["K<br/>[n_k, d_k]"]
    XK -->|"× W_V"| V["V<br/>[n_k, d_v]"]

    Q --> Mat1["Q Kᵀ<br/>[n_q, n_k]"]
    K --> Mat1
    Mat1 --> Scale["÷ √d_k"]
    Scale --> Mask["+ Mask M<br/>(可选因果/填充掩码)"]
    Mask --> SM["Row-wise Softmax<br/>权重矩阵 A [n_q, n_k]"]
    SM --> Mat2["A V<br/>[n_q, d_v]"]
    V --> Mat2
    Mat2 --> Z["输出 Z<br/>[n_q, d_v]"]
{% endmermaid %}

### 2.2 为什么必须除以 $\sqrt{d_k}$？（方差稳定化证明）

设单个查询向量 $q \in \mathbb{R}^{d_k}$ 与单个键向量 $k \in \mathbb{R}^{d_k}$ 的各分量近似独立同分布，且满足均值为 $0$、方差为 $1$：

$$\mathbb{E}[q_r] = \mathbb{E}[k_r] = 0, \qquad \text{Var}(q_r) = \text{Var}(k_r) = 1 \quad (r = 1, \dots, d_k)$$

逐项乘积 $q_r k_r$ 的均值与方差分别为：

$$\mathbb{E}[q_r k_r] = \mathbb{E}[q_r]\mathbb{E}[k_r] = 0$$

$$\text{Var}(q_r k_r) = \mathbb{E}[q_r^2 k_r^2] - \big(\mathbb{E}[q_r k_r]\big)^2 = \mathbb{E}[q_r^2]\mathbb{E}[k_r^2] = 1$$

由于各维度相互独立，点积 $q^\top k = \sum_{r=1}^{d_k} q_r k_r$ 的统计特性为：

$$\mathbb{E}[q^\top k] = 0, \qquad \text{Var}(q^\top k) = \sum_{r=1}^{d_k} \text{Var}(q_r k_r) = d_k$$

若不进行缩放，当 $d_k$ 较大（如 $64$、$128$）时，点积结果的标准差会膨胀至 $\sqrt{d_k}$，大量 logits 落入极端正负区间。此时 $\text{softmax}$ 会退化为近似 **one-hot 尖峰分布**，其雅可比矩阵元素：

$$\frac{\partial A_{ij}}{\partial S_{it}} = A_{ij}(\delta_{jt} - A_{it}) \approx 0$$

从而引发严重的**梯度消失**，导致注意力权重在训练早期被冻结。除以 $\sqrt{d_k}$ 后：

$$\text{Var}\!\left(\frac{q^\top k}{\sqrt{d_k}}\right) = \frac{d_k}{(\sqrt{d_k})^2} = 1$$

这使得无论投影维度 $d_k$ 如何变化，输入 $\text{softmax}$ 前的数值尺度始终稳定在单位方差附近，保障反向传播梯度通畅。

### 2.3 掩码矩阵 $M$ 的作用机制

通过将非法位置的分数设为 $-\infty$，由于 $\exp(-\infty) = 0$，可使其注意力权重严格归零，且剩余合法位置的概率和仍保持为 $1$：

- **因果掩码（Causal Mask）**：用于自回归解码器（Decoder-only LLM），防止位置 $i$ 看到未来位置 $j > i$ 的信息（防止信息泄露）：
  $$M_{ij} = \begin{cases} 0, & j \le i \\ -\infty, & j > i \end{cases}$$
- **填充掩码（Padding Mask）**：用于变长序列批处理，将 `<PAD>` 键位置对应的列设为 $-\infty$，避免无效占位词元污染 Value 加权结果。

------

## 三、Q、K、V 的三种典型拓扑结构

同一套 Q/K/V 计算公式，根据输入来源与掩码配置不同，衍生出 Transformer 中三类基础注意力模块：

| 注意力类型 | $Q$ 来源 | $K, V$ 来源 | 分数矩阵形状 | 掩码策略 | 典型应用场景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **双向自注意力（Self-Attention）** | $X$ | $X$ | $n \times n$ | 仅 Padding Mask | BERT / ViT 编码器、语义理解 |
| **因果自注意力（Masked Self-Attention）** | $X$ | $X$ | $n \times n$ | Causal Mask + Padding Mask | GPT / Llama / Qwen 等自回归 LLM |
| **交叉注意力（Cross-Attention）** | 目标序列 $X_q$ | 源序列 $X_{kv}$ | $n_q \times n_k$ | 源序列 Padding Mask | Encoder–Decoder 翻译、Diffusion 文本条件注入、多模态对齐 |

{% note info %}
维度直觉：无论 $K$ 和 $V$ 的序列长度 $n_k$ 有多长，**输出矩阵 $Z$ 的行数永远由 $Q$ 的长度 $n_q$ 决定**（$(n_q \times n_k)(n_k \times d_v) \to (n_q \times d_v)$）。这一性质使 Cross-Attention 能够将任意长度的图像 Patch 或参考文档“重采样”为固定数量的目标槽位表示。
{% endnote %}

------

## 四、多头注意力（MHA）与现代 KV 共享演进

### 4.1 Multi-Head Attention（MHA）

单一注意力头即使维度很大，也只能产生一套注意力权重分布，容易在“同时关注语法依存、指代消解与语义主题”时发生折中稀释。**多头注意力**将模型维度切分到 $h$ 个独立的表示子空间并行计算：

$$\text{head}_m = \text{Attention}\!\left(X W_Q^{(m)},\; X W_K^{(m)},\; X W_V^{(m)}\right), \qquad m = 1, \dots, h$$

$$\text{MHA}(X) = \text{Concat}(\text{head}_1, \dots, \text{head}_h)\, W_O$$

其中 $d_k = d_v = d_{\text{model}} / h$，输出投影矩阵 $W_O \in \mathbb{R}^{h d_v \times d_{\text{model}}}$ 负责融合跨子空间信息。由于总投影维度与单头方案一致，MHA 在**几乎不增加总浮点计算量**的前提下，显著提升了关系建模的表达多样性。

### 4.2 自回归推理瓶颈：KV Cache

在 Decoder-only LLM 逐词生成（Decode 阶段）第 $t$ 个词元时：
- **仅需计算当前最新词元的 $q_t, k_t, v_t$**；
- 由于因果掩码的存在，历史位置 $1 \dots t-1$ 的 $k_j, v_j$ **永远不会被新词元修改**，而历史位置的 $q_j$ 也**再也不会被后续步骤访问**。

因此，推理引擎只需把每一层计算过的历史 $K$ 和 $V$ 保存在显存中（即 **KV Cache**），每步 Decode 仅计算 $q_t$ 与缓存的 $K_{1:t}$、$V_{1:t}$ 做交互，将单步计算复杂度从 $O(t^2)$ 降至 $O(t)$。

设模型层数为 $L$、序列长度为 $n$、单层 KV 头数为 $h_{kv}$、单头维度为 $d_h$、数据类型字节数为 $b$（如 BF16/FP16 取 $b = 2$），则单个请求（Batch Size = 1）的 KV Cache 显存占用为：

$$\text{Memory}_{\text{KV}} = 2 \times L \times n \times h_{kv} \times d_h \times b \quad \text{(Bytes)}$$

公式表明，长上下文与高并发下，Decode 阶段迅速从**计算受限（Compute-Bound）**转为**显存容量与带宽受限（Memory-Bound）**，且显存开销与 $h_{kv}$ 呈严格线性正比。

### 4.3 MHA、GQA、MQA 与 MLA 对比

为压减 KV Cache 占用，现代大模型演化出了一系列针对 $K, V$ 头数的结构压缩方案：

{% mermaid %}
flowchart TB
    subgraph MHA["MHA (多头注意力: h_q = h_kv)"]
        direction LR
        MQ1["Q₁"] --- MK1["K₁, V₁"]
        MQ2["Q₂"] --- MK2["K₂, V₂"]
        MQ3["Q₃"] --- MK3["K₃, V₃"]
        MQ4["Q₄"] --- MK4["K₄, V₄"]
    end

    subgraph GQA["GQA (分组查询注意力: h_q > h_kv > 1)"]
        direction LR
        GQ1["Q₁, Q₂"] --- GK1["K₁, V₁ (共享)"]
        GQ2["Q₃, Q₄"] --- GK2["K₂, V₂ (共享)"]
    end

    subgraph MQA["MQA (多查询注意力: h_kv = 1)"]
        direction LR
        QQ["Q₁, Q₂, Q₃, Q₄"] --- QK["K₁, V₁ (全局共享)"]
    end
{% endmermaid %}

| 架构方案 | $h_{kv}$ 配置 | KV Cache 相对大小 | 代表模型 | 质量与速度权衡 |
| :--- | :--- | :--- | :--- | :--- |
| **MHA**（Multi-Head） | $h_{kv} = h_q$ | $1\times$（基准） | GPT-2/3、Llama-2 7B/13B | 表达能力最完整，但长上下文显存带宽开销最大 |
| **GQA**（Grouped-Query） | $1 < h_{kv} < h_q$ | $\frac{h_{kv}}{h_q}\times$（通常 $1/4 \sim 1/8$） | Llama-3、Qwen2.5/3、Mistral | **当前工业界主流平衡点**，精度近乎无损且大幅提速 |
| **MQA**（Multi-Query） | $h_{kv} = 1$ | $\frac{1}{h_q}\times$ | PaLM、Falcon、StarCoder | 显存压缩极致，但极端任务下可能出现轻微质量退化 |
| **MLA**（Multi-Head Latent） | 联合低秩压缩潜在向量 $c_{KV}$ | 显著低于常规 GQA | DeepSeek-V2 / V3 / R1 | 通过矩阵吸收技巧兼顾极致 KV 压缩与多头表达力 |

------

## 五、PyTorch 最小工程实现（支持 GQA）

以下示例展示包含 $Q, K, V$ 投影、分组键值广播（GQA）、缩放点积、因果掩码与输出投影的完整前向逻辑，并在关键位置标明张量形状：

```python
import math
import torch
import torch.nn as nn
import torch.nn.functional as F


class GroupedQueryAttention(nn.Module):
    def __init__(self, d_model: int, n_heads: int, n_kv_heads: int | None = None):
        super().__init__()
        self.n_heads = n_heads
        self.n_kv_heads = n_kv_heads if n_kv_heads is not None else n_heads
        assert d_model % n_heads == 0, "d_model 必须能被 n_heads 整除"
        assert n_heads % self.n_kv_heads == 0, "n_heads 必须能被 n_kv_heads 整除"

        self.head_dim = d_model // n_heads
        self.n_rep = self.n_heads // self.n_kv_heads

        # Q 投影保留完整头数；K、V 投影按 n_kv_heads 缩减参数与后续 KV Cache 体积
        self.w_q = nn.Linear(d_model, self.n_heads * self.head_dim, bias=False)
        self.w_k = nn.Linear(d_model, self.n_kv_heads * self.head_dim, bias=False)
        self.w_v = nn.Linear(d_model, self.n_kv_heads * self.head_dim, bias=False)
        self.w_o = nn.Linear(self.n_heads * self.head_dim, d_model, bias=False)

    def forward(self, x: torch.Tensor, is_causal: bool = True) -> torch.Tensor:
        # x: [B, T, d_model]
        bsz, seq_len, _ = x.shape

        # 1. 线性投影并拆分为多头: [B, H, T, D]
        q = self.w_q(x).view(bsz, seq_len, self.n_heads, self.head_dim).transpose(1, 2)
        k = self.w_k(x).view(bsz, seq_len, self.n_kv_heads, self.head_dim).transpose(1, 2)
        v = self.w_v(x).view(bsz, seq_len, self.n_kv_heads, self.head_dim).transpose(1, 2)

        # (在完整 LLM 实现中，此处对 q、k 施加 RoPE 位置旋转，并读写 KV Cache)

        # 2. GQA 键值头复制对齐至 n_heads（实际推理引擎可避免显式拷贝）
        if self.n_rep > 1:
            k = k.repeat_interleave(self.n_rep, dim=1)
            v = v.repeat_interleave(self.n_rep, dim=1)

        # 3. 缩放点积相似度: [B, H, T, T]
        scores = torch.matmul(q, k.transpose(-2, -1)) / math.sqrt(self.head_dim)

        # 4. 因果掩码：屏蔽未来列 j > i
        if is_causal:
            causal_mask = torch.triu(
                torch.ones(seq_len, seq_len, device=x.device, dtype=torch.bool),
                diagonal=1,
            )
            scores = scores.masked_fill(causal_mask, float("-inf"))

        # 5. Softmax 归一化并加权聚合 Value: [B, H, T, D]
        attn_weights = F.softmax(scores, dim=-1)
        out = torch.matmul(attn_weights, v)

        # 6. 合并多头并经 W_O 投影回 d_model: [B, T, d_model]
        out = out.transpose(1, 2).contiguous().view(bsz, seq_len, -1)
        return self.w_o(out)
```

{% note info %}
生产优化提示：上述手工展开 `scores` 的实现仅用于直观展示数学语义，其显存复杂度为 $O(n^2)$。在 PyTorch 2.x 生产环境中应优先调用 **`F.scaled_dot_product_attention(q, k, v, is_causal=True, enable_gqa=...)`**，底层会自动调度 **FlashAttention** 或 cuDNN 融合算子，利用片上 SRAM 分块计算与 Online Softmax，**全程不将 $n \times n$ 注意力矩阵落盘至 HBM 显存**，从而实现线性显存开销与数倍吞吐加速。
{% endnote %}

------

## 六、高频误区与关键工程细节

1. **误区：必须要求 $d_v = d_k$**
   点积运算 $Q K^\top$ 仅要求 $Q$ 与 $K$ 的最后一维严格相等（$d_q = d_k$）；$V$ 的特征维度 $d_v$ 在数学上完全可以独立取值（例如部分变体或 MLA 中对 $V$ 投影维度做差异化配置），只需最终通过 $W_O$ 映射回 $d_{\text{model}}$ 即可。
2. **误区：注意力权重 $A_{ij}$ 越高的词元，对预测结果的因果贡献就一定越大**
   输出是 $z_i = \sum_j A_{ij} v_j$，不仅取决于权重标量 $A_{ij}$，还取决于对应值向量的模长 $\|v_j\|$、输出投影 $W_O$ 的方向以及残差连接与后续 FFN 的非线性变换。部分无实义词元（如句首 BOS 或标点）常作为 **Attention Sink** 吸收大量无害权重以平衡 Softmax 概率和，并不代表它们承载核心语义。
3. **为什么 RoPE（旋转位置编码）只作用于 $Q$ 和 $K$，而不作用于 $V$？**
   RoPE 对位置 $m$ 的 $q_m$ 和位置 $n$ 的 $k_n$ 分别施加正交旋转矩阵 $R_m, R_n$，借助正交矩阵性质 $R_m^\top R_n = R_{n-m}$，可使相似度内积严格只依赖相对距离：
   $$(R_m q_m)^\top (R_n k_n) = q_m^\top R_{n-m} k_n$$
   若对 $V$ 也施加位置旋转，由于 $V$ 的职责是内容聚合而非成对位置打分，反而会破坏语义向量空间的对齐一致性并引入无谓的绝对位置噪声。
4. **QK-Norm 稳定深层训练**：在超大参数量或长上下文训练中，即便除以 $\sqrt{d_k}$，$W_Q$ 和 $W_K$ 的参数范数仍可能持续增长导致 Attention Logits 爆炸。现代模型（如 Qwen3、Gemma-2/3）普遍在点积前对 $q$ 和 $k$ 独立施加 `RMSNorm`（即 **QK-Norm**），将内积边界严格控制在可控范围内。

------

## 七、总结

Transformer 中的 **Q、K、V** 本质上是将序列交互抽象为**可学习的非对称软检索**：$W_Q$ 与 $W_K$ 在缩放因子 $\frac{1}{\sqrt{d_k}}$（及位置旋转 RoPE / QK-Norm）的约束下稳健地刻画“相关性分布”，$W_V$ 则独立负责“语义载荷传递”。围绕这三个矩阵的结构演进——从 **MHA** 的多子空间解耦，到 **GQA / MQA / MLA** 对 KV Cache 的显存压缩，再到 **FlashAttention** 对 $Q K^\top$ 中间矩阵的算子级消除——构成了现代大语言模型高效训练与长上下文推理的核心工程基石。