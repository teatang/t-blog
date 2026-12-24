---
title: Cross-Encoder 模型详解：架构原理、注意力交互、损失函数与工程实践
date: 2026-07-11 06:24:00
tags:
  - 2026
  - RAG
  - 向量
categories:
  - AI
  - 向量
mathjax: true
---

> **Cross-Encoder（交叉编码器）** 是一种将成对输入文本（如查询 $Q$ 与文档 $D$，或前提与假设）**拼接为单一序列**送入 Transformer 编码器的神经网络架构。它允许两个文本中的每一个 Token 在编码器的**所有网络层**中通过全自注意力机制（Full Self-Attention）直接进行细粒度交互，最终输出衡量二者相关性、匹配度或语义关系的标量得分（或分类 Logits）。在现代信息检索与 RAG 系统中，Cross-Encoder 是第二阶段**重排序（Reranking）**的核心模型。

{% note info %}
核心权衡：**Bi-Encoder（双编码器）** 通过“各自独立编码 + 向量内积”换取了毫秒级百万规模召回能力，但受限于单向量的信息瓶颈；**Cross-Encoder** 放弃了文档离线预编码能力，换取了查询与文档之间无瓶颈的全层词级交互，从而在精度上实现压倒性优势。
{% endnote %}

------

## 一、关键概念定义

* **信息瓶颈（Information Bottleneck）**：Bi-Encoder 必须将长度、主题各异的整篇文档提前压缩进一个固定维度 $d$ 的稠密向量（且压缩时**不知道**未来的查询是什么），不可避免地丢失局部细节、否定逻辑与精确词项关系。
* **全层交叉注意力（Full Cross-Pair Attention）**：Cross-Encoder 将 `[CLS] Q [SEP] D [SEP]` 作为统一序列处理，使 $Q$ 的每个 Token 与 $D$ 的每个 Token 在第 $1 \sim L$ 层的注意力矩阵中均发生双向对齐与上下文调制。
* **Segment Embedding（`token_type_ids`）**：用于区分拼接序列中第一段文本（通常标记为 `0`）与第二段文本（通常标记为 `1`）的位置辅助向量。BERT、DeBERTa 等架构原生使用，而 RoBERTa、XLM-RoBERTa（如 BGE-Reranker-v2-m3）等架构通常不使用该字段。
* **难负样本（Hard Negatives）**：与正样本高度相似、或包含大量重叠关键词（容易欺骗 BM25 或 Bi-Encoder）但实际上不回答查询的负样本。难负样本是训练高性能 Cross-Encoder 的关键燃料。
* **知识蒸馏（Knowledge Distillation）**：利用高精度的 Cross-Encoder 作为教师模型（Teacher），输出连续相关性分数或分布来指导轻量的 Bi-Encoder 学生模型（Student）训练，将交互知识迁移至可离线索引的双编码器中。
* **晚交互模型（Late Interaction，如 ColBERT）**：介于 Bi-Encoder 与 Cross-Encoder 之间的折中架构——离线为文档的每个 Token 保留向量，在线阶段通过轻量 `MaxSim` 算子完成 Token 级交互，兼顾可索引性与细粒度匹配。
* **Logit 与概率校准（Calibration）**：Cross-Encoder 回归头直接输出的未归一化实数称为 Logit（范围 $(-\infty, +\infty)$），经 Sigmoid 映射后变为 $(0, 1)$ 区间。Sigmoid 为严格单调函数，**不改变排序名次**，但决定了能否设定稳定的相关性拒答阈值。

------

## 二、架构对比：Bi-Encoder vs ColBERT vs Cross-Encoder

{% mermaid %}
flowchart LR
    subgraph Bi["1. Bi-Encoder (双编码器)"]
        direction LR
        BQ["Query Q"] --> BE1["Encoder"] --> QV["向量 v_q ∈ R^d"]
        BD["Doc D (可离线预编码)"] --> BE2["Encoder"] --> DV["向量 v_d ∈ R^d"]
        QV --> Cos["Cosine / 内积"]
        DV --> Cos
    end

    subgraph Late["2. Late Interaction (如 ColBERT)"]
        direction LR
        LQ["Query Q"] --> LE1["Encoder"] --> QM["Token 矩阵 M_q"]
        LD["Doc D (可离线预编码)"] --> LE2["Encoder"] --> DM["Token 矩阵 M_d"]
        QM --> MaxSim["MaxSim 聚合"]
        DM --> MaxSim
    end

    subgraph Cross["3. Cross-Encoder (交叉编码器)"]
        direction LR
        CI["[CLS] Q [SEP] D [SEP]<br/>(必须在线联合编码)"] --> CE["Transformer<br/>全层双向交互"] --> CLS["[CLS] / Pooling<br/>+ 线性分类头"] --> S["相关性得分 Logit"]
    end
{% endmermaid %}

| 对比维度 | Bi-Encoder | Late Interaction（ColBERT） | Cross-Encoder |
| :--- | :--- | :--- | :--- |
| **输入形态** | $Q$ 与 $D$ 独立输入 | $Q$ 与 $D$ 独立输入 | `[CLS] Q [SEP] D [SEP]` 联合输入 |
| **词级交互时机** | 无交互（仅最终单向量点积） | 仅在最后一层做 `MaxSim` | **第 $1 \sim L$ 层的全自注意力** |
| **文档离线预编码** | 支持（单向量，存储小） | 支持（多向量，存储大 $O(|D|)$） | **不支持**（与具体 $Q$ 强耦合） |
| **在线检索复杂度（候选数 $N$）** | ANN $O(\log N \cdot d)$ | 向量检索 + 局部 `MaxSim` | **完整前向推理 $N$ 次** |
| **典型精度** | 基准（粗排够用） | 高 | **最高**（精排标杆） |
| **适用阶段** | 第一阶段全库召回（百万～亿级） | 一阶段或轻量二阶段 | 第二阶段重排 / 语义判定（Top-20～200） |
| **典型代表模型** | BGE-M3 / E5 / OpenAI Embeddings | ColBERTv2 / Jina-ColBERT | BGE-Reranker / ms-marco-MiniLM / Qwen3-Reranker |

------

## 三、工作原理与数学本质

### 3.1 前向计算与得分头

给定查询序列 $Q = (q_1, \dots, q_m)$ 与文档序列 $D = (d_1, \dots, d_n)$，拼接后的总序列长度 $L = m + n + 3$（含特殊 Token `[CLS]` 与两个 `[SEP]`；部分模型如 RoBERTa 为 `<s> Q </s></s> D </s>`，共 4 个特殊 Token）：

$$\mathbf{X} = \big[\text{[CLS]}, q_1, \dots, q_m, \text{[SEP]}, d_1, \dots, d_n, \text{[SEP]}\big]$$

经过 $L_{\text{layer}}$ 层 Transformer 编码后，取聚合表示 $\mathbf{h}_{\text{[CLS]}} \in \mathbb{R}^{h}$（或特定架构的最后一个非填充 Token 表示），通过线性映射头输出标量得分：

$$s(Q, D) = \mathbf{w}^\top \mathbf{h}_{\text{[CLS]}} + b \in \mathbb{R}$$

对于二元相关性排序（Relevant / Irrelevant），需要概率输出时再施加 Sigmoid：

$$P(\text{rel}=1 \mid Q, D) = \sigma\!\big(s(Q, D)\big) = \frac{1}{1 + e^{-s(Q, D)}}$$

对于**自然语言推理（NLI）**等多分类任务，输出维度变为类别数 $C$（如蕴含/中立/矛盾），最后接 Softmax。

### 3.2 为什么 Cross-Encoder 的注意力机制显著更强？

观察单头自注意力矩阵 $\mathbf{A} \in \mathbb{R}^{L \times L}$ 的分块结构：

$$\mathbf{A} = \text{Softmax}\!\left(\frac{\mathbf{Q}_{\text{proj}} \mathbf{K}_{\text{proj}}^\top}{\sqrt{d_k}}\right) = \begin{pmatrix} \mathbf{A}_{Q \to Q} & \mathbf{A}_{Q \to D} \\ \mathbf{A}_{D \to Q} & \mathbf{A}_{D \to D} \end{pmatrix}$$

其中非对角分块 $\mathbf{A}_{Q \to D}$ 与 $\mathbf{A}_{D \to Q}$ 正是**交叉交互项**。这带来了三个 Bi-Encoder 无法企及的表达优势：

1. **逐层条件化消歧**：底层注意力先识别词形与实体对应，中高层结合周围语境逐层修正——例如查询“**不**支持 SSL 的版本”与文档“所有 3.x 版本**均强制启用** SSL”之间，否定词与修饰词会直接互相调制语义表示。
2. **精确与模糊混合对齐**：同一模型内部既能对齐精确错误码/版本数字，又能对齐“宕机”与“503 服务不可用”等语义同义词。
3. **无固定维度压缩损失**：不需要提前猜测“哪些信息对未来未知的查询有用”，查询本身直接充当提取文档关键证据的动态探针。

### 3.3 计算复杂度量化分析

设隐藏层维度为 $h$，模型层数为 $L_{\text{layer}}$，查询长度 $L_q$，文档长度 $L_d$，待排序候选文档数为 $N$：

* **Bi-Encoder 在线开销**（文档向量离线计算）：
  仅编码 1 次查询 + $N$ 次内积（若用 HNSW 则更低）：
  $$\mathcal{C}_{\text{bi}} = O\!\left(L_{\text{layer}}(L_q^2 h + L_q h^2) + N \cdot h\right)$$

* **Cross-Encoder 在线开销**（无离线缓存）：
  必须对全部 $N$ 个 $(Q, D_i)$ 对执行完整 Transformer 前向传播：
  $$\mathcal{C}_{\text{cross}} = O\!\left(N \cdot L_{\text{layer}}\!\left((L_q + L_d)^2 h + (L_q + L_d) h^2\right)\right)$$

> **数量级直觉**：假设 $L_q = 20,\; L_d = 400$，$N = 100$ 个候选。Cross-Encoder 仅自注意力项 $(L_q+L_d)^2$ 的总计算量，就比对百万文档做内积或 HNSW 检索高出数个数量级。因此工程上**绝不会**用 Cross-Encoder 全库扫描，而是严格部署在“粗排漏斗”后端（典型的 **Retrieve-then-Rerank** 架构）。

------

## 四、训练范式与损失函数

Cross-Encoder 的架构本身非常简洁，模型效果的上限高度取决于**损失函数设计**与**负样本构造质量**。

### 4.1 三类经典排序损失

1. **Pointwise（逐点损失）**
   将每个 $(Q, D)$ 对视为独立的二分类或回归样本（标签 $y \in \{0, 1\}$ 或相关性等级 $y \in [0, 1]$），使用二元交叉熵（BCE）：
   $$\mathcal{L}_{\text{BCE}} = -\big[y \log \sigma(s) + (1 - y) \log(1 - \sigma(s))\big]$$
   * 特点：训练实现简单、输出天然具备可校准的概率含义；但优化目标是绝对打分而非相对排序顺序，排序指标（MRR/NDCG）通常弱于 Pairwise 与 Listwise。

2. **Pairwise（成对损失，如 RankNet / Margin Ranking）**
   对同一查询构造成对样本 $(Q, D^+, D^-)$，迫使正样本得分显著高于负样本：
   $$\mathcal{L}_{\text{RankNet}} = \log\!\left(1 + \exp\!\big(-(s(Q, D^+) - s(Q, D^-))\big)\right)$$
   $$\mathcal{L}_{\text{Margin}} = \max\!\big(0,\; m - s(Q, D^+) + s(Q, D^-)\big)$$

3. **Listwise（列表/对比损失，如 ListNet / InfoNCE）**
   现代高性能 Reranker 的主流选择。对一个查询同时输入 1 个正样本 $D^+$ 和 $M$ 个难负样本 $\{D^-_1, \dots, D^-_M\}$（组大小通常为 $8 \sim 16$），在组内做温度缩放的 Softmax 交叉熵：
   $$\mathcal{L}_{\text{list}} = -\log \frac{\exp\!\big(s(Q, D^+) / \tau\big)}{\exp\!\big(s(Q, D^+) / \tau\big) + \sum_{j=1}^{M} \exp\!\big(s(Q, D^-_j) / \tau\big)}$$
   * 特点：直接联合对比组内最难混淆的多个负样本，梯度集中在“最容易排错的 Top 候选”上，与 NDCG@K / MRR 高度一致。

### 4.2 知识蒸馏损失（Teacher $\to$ Student）

当拥有更强的教师模型（如百亿参数 LLM Reranker 或模型集成）提供的连续软标签 $t_i$ 时，常用 **KL 散度** 或 **MarginMSE** 蒸馏：

$$\mathcal{L}_{\text{MarginMSE}} = \Big[\big(s(Q, D^+) - s(Q, D^-)\big) - \big(t(Q, D^+) - t(Q, D^-)\big)\Big]^2$$

MarginMSE 仅对齐正负样本的**分差（Margin）**而非绝对值，对不同教师模型之间的偏置差异极度鲁棒，在 IR 领域（如 MS MARCO）被广泛验证有效。

### 4.3 难负样本挖掘（Hard Negative Mining）

如果负样本全部随机采样自语料库，模型只需学到粗浅的主题词匹配就能使损失趋近于零，线上精排时面对 BM25/向量召回的“高度相似干扰项”会立刻失效。标准做法是：
* 使用 **BM25 + Bi-Encoder** 召回 Top-100 候选中排除正样本后的高分文档作为难负样本；
* **去伪负样本（False Negative Filtering）**：检索召回的 Top-5 非标注文档极可能是漏标的真实正样本，直接当作负样本会严重污染梯度。工业界通常先用现有强教师模型过滤得分异常高的“疑似正样本”，再用于训练。

------

## 五、现代演进：Encoder-only vs Decoder-only Reranker

近年来 Cross-Encoder 演化出两大主流技术路线：

{% mermaid %}
flowchart LR
    subgraph Enc["经典 Encoder-only Reranker"]
        E1["BERT / DeBERTa / XLM-R<br/>参数量: 22M ~ 568M"] --> E2["双向全注意力<br/>[CLS] + 线性回归头"] --> E3["延迟极低 (10~80ms)<br/>上下文: 512~8192"]
    end

    subgraph Dec["现代 Decoder-only Reranker (LLM-based)"]
        D1["Gemma / Qwen / Llama<br/>参数量: 0.6B ~ 8B+"] --> D2["指令化 Prompt 输入 Q/D<br/>读取输出词 'Yes'/'No' 的 Logit"] --> D3["语义与指令跟随极强<br/>支持多语言/长文本/任务指令"]
    end
{% endmermaid %}

1. **Encoder-only 路线**（如 `cross-encoder/ms-marco-MiniLM-L-6-v2`、`BAAI/bge-reranker-v2-m3`）：参数小、吞吐高、部署成本极低，仍是绝大多数在线低延迟生产系统的首选。
2. **Decoder-only 路线**（如 `BAAI/bge-reranker-v2-gemma`、`Qwen3-Reranker`）：通过微调使模型在读完 `"Query: ... Document: ... Relevant?"` 提示后，直接取最后一个位置上 `"Yes"`（或对照 `"Yes"` vs `"No"` 的 Logit 差值）作为相关性分数。优势在于可直接通过 **Instruction** 动态改变相关性定义（如“优先匹配最新 API 规范”），且受益于 LLM 底座强大的长文本与跨语言世界知识；代价是显存占用与单对延迟更高。
3. **Listwise 生成式重排（如 RankGPT）**：将多篇候选文档编号一次性塞进 LLM 上下文窗口，直接输出重排后的编号序列（如 `[3] > [1] > [5]`）。虽能感知**文档间相互关系与去重**，但延迟与成本远高于逐对打分的 Cross-Encoder，更适合离线评估、蒸馏标注或超高价值慢查询。

------

## 六、工程实现与避坑细节

### 6.1 生产级推理实现（Python / PyTorch）

以下示例展示了安全处理 `truncation="only_second"`、无 `token_type_ids` 模型兼容性、按长度排序减少无效 Padding，以及 Logit 归一化选项的 Cross-Encoder 推理器：

```python
from __future__ import annotations

import torch
from transformers import AutoModelForSequenceClassification, AutoTokenizer


class CrossEncoderReranker:
    def __init__(
        self,
        model_name: str,
        device: str | None = None,
        max_length: int = 512,
        use_fp16: bool = True,
    ) -> None:
        self.device = device or ("cuda" if torch.cuda.is_available() else "cpu")
        self.max_length = max_length
        self.tokenizer = AutoTokenizer.from_pretrained(model_name)

        dtype = (
            torch.float16
            if use_fp16 and self.device.startswith("cuda")
            else torch.float32
        )
        self.model = AutoModelForSequenceClassification.from_pretrained(
            model_name, torch_dtype=dtype
        ).to(self.device)
        self.model.eval()

    @torch.inference_mode()
    def rerank(
        self,
        query: str,
        documents: list[str],
        batch_size: int = 32,
        normalize: bool = False,
        top_k: int | None = None,
    ) -> list[tuple[int, float]]:
        """返回按相关性降序排列的 (原始文档索引, 分数) 列表。"""
        if not documents:
            return []

        # 按文档字符长度排序后再分批，显著减少 batch 内无效 padding 计算
        order = sorted(range(len(documents)), key=lambda i: len(documents[i]))
        scores: list[float] = [0.0] * len(documents)

        for start in range(0, len(order), batch_size):
            batch_indices = order[start : start + batch_size]
            pairs = [(query, documents[i]) for i in batch_indices]

            encoded = self.tokenizer(
                pairs,
                padding=True,
                # 关键：仅截断第二段文档，绝不截断用户的 query
                truncation="only_second",
                max_length=self.max_length,
                return_tensors="pt",
            ).to(self.device)

            outputs = self.model(**encoded)
            logits = outputs.logits
            # 兼容单输出回归头 (B, 1) 与二分类头 (B, 2)（取正类索引 1）
            if logits.shape[-1] == 1:
                batch_scores = logits.view(-1)
            elif logits.shape[-1] == 2:
                batch_scores = logits[:, 1] - logits[:, 0]
            else:
                raise ValueError(f"Unsupported num_labels={logits.shape[-1]}")

            if normalize:
                batch_scores = torch.sigmoid(batch_scores)

            for idx, val in zip(batch_indices, batch_scores.float().cpu().tolist()):
                scores[idx] = val

        ranked = sorted(enumerate(scores), key=lambda x: x[1], reverse=True)
        return ranked[:top_k] if top_k is not None else ranked
```

### 6.2 Listwise Softmax 损失函数实现（训练侧）

```python
import torch
import torch.nn.functional as F


def listwise_infonce_loss(
    logits: torch.Tensor,
    temperature: float = 1.0,
) -> torch.Tensor:
    """
    logits 形状: (batch_size, group_size)
    约定每个 query 组的第 0 列为正样本，其余列为难负样本。
    """
    if temperature <= 0:
        raise ValueError("temperature must be positive.")
    scaled = logits / temperature
    targets = torch.zeros(scaled.size(0), dtype=torch.long, device=scaled.device)
    return F.cross_entropy(scaled, targets)
```

### 6.3 高频工程陷阱（Pitfalls）

{% note warning %}
1. **错误截断 Query**：若使用默认 `truncation=True`（`longest_first`），遇到超短文档尚可，但在特殊拼写或长查询场景下应显式设置 `truncation="only_second"`，确保查询意图完整保留。
2. **超长文档直接丢弃尾部**：许多 Encoder 模型上限为 `512` Tokens。若直接截断长文档，关键答案可能位于后半段。工程解法包括：① 选用长上下文 Reranker（如 8K）；② 对文档做带重叠的滑动窗口切片并分别与 Query 组成 Pair 打分，最后取 **Max-Pooling**（最高分切片代表该文档相关性）。
3. **跨模型/跨查询硬编码阈值**：不同模型训练损失不同（BCE 输出 logit 近似概率分布，而 Margin/Listwise 输出的 logit 是相对分差，可能整体平移到 `[-8, -2]` 或 `[2, 10]`）。**绝不能在未用验证集校准前直接套用 `sigmoid(score) > 0.5`**。
4. **忽略 `token_type_ids` 差异**：手工拼接序列并硬塞 `token_type_ids` 给不支持该向量的模型（如部分 RoBERTa / DistilBERT 变体）会引发维度或键名错误，优先交由对应 `AutoTokenizer` 自动生成。
5. **未做对称批处理导致的尾延迟毛刺**：将 1 篇 2000 字文档与 31 篇 50 字文档放进同一个 Batch，会导致全部 32 条样本都被补齐至最大长度，白白放大数倍自注意力计算开销。按长度分桶排序后再 Batching 可白捡 30%～60% 的吞吐提升。
{% endnote %}

------

## 七、典型应用场景与推理性能优化

### 7.1 核心应用场景

* **Hybrid RAG / 搜索精排**：对 BM25 + 向量融合后的 Top-50～100 候选文档重排序，筛选出 Top-5～10 高信噪比证据送入 LLM。
* **相关性拒答守门员（Guardrail / Thresholding）**：在客服、医疗或法务问答中，通过校准后的 Cross-Encoder 最高分判断是否真正存在依据；低分直接拒答或转人工，大幅压制 LLM 幻觉。
* **实体对齐与重复问题检测（Deduplication / Linking）**：判断两张工单、两篇新闻或两个 FAQ 是否指向同一问题。
* **自动标注与蒸馏教师**：离线批量为无标注的 `(Q, D)` 候选池生成高质量软标签，反哺训练更快的 Bi-Encoder 召回模型。

### 7.2 线上延迟优化矩阵

| 优化手段 | 原理与收益 | 注意事项 |
| :--- | :--- | :--- |
| **动态分桶 Batching** | 按序列长度排序分组，大幅减少无效 Padding | 保持返回分数按原始索引回填 |
| **半精度与量化（FP16 / BF16 / INT8）** | GPU 上 FP16/BF16 加速 $1.5\times \sim 3\times$；CPU 上 INT8（ONNX）效果显著 | 需回归测试 NDCG，防止 INT8 造成精度明显下滑 |
| **ONNX Runtime / TensorRT** | 算子融合与图优化，消除 Python 调度开销 | 动态长度需正确配置 Dynamic Axes |
| **FlashAttention / SDPA** | 降低自注意力显存带宽瓶颈与长序列耗时 | 依赖对应硬件与 PyTorch/模型实现支持 |
| **级联重排（Cascading Rerank）** | 先用轻量 22M 模型将 Top-200 筛至 Top-30，再用 568M/LLM 模型精排至 Top-5 | 需监控第一级截断造成的 Recall 损失 |

------

## 八、评估指标

评估 Cross-Encoder 必须覆盖**排序质量、阈值判别力与系统延迟**三个维度：

* **NDCG@K**：衡量 Top-$K$ 中高相关文档是否排在最靠前位置（支持多级相关性标注）；
* **MRR@K**：衡量首个正确答案出现的平均倒数排名，最贴近单答案 QA 场景；
* **Recall@N（上界校验）**：评估上一阶段粗排是否把正确答案送进了 Cross-Encoder 候选池——Cross-Encoder 只能重排已有候选，无法无中生有；
* **PR-AUC / ROC-AUC 与 ECE（Expected Calibration Error）**：若将 Reranker 用于拒答阈值判定，需单独评估其绝对分数的分类区分度与概率校准误差；
* **P50 / P95 / P99 Latency & QPS**：按真实查询长度分布压测，重点关注候选文档全长满载时的尾延迟。

------

## 九、总结

Cross-Encoder 以**放弃文档离线预编码**为代价，换取了查询与文档在 Transformer **全层双向注意力中的无瓶颈交互**，确立了其在检索重排序、细粒度语义判别与模型蒸馏教师角色中的不可替代地位。工程落地的关键闭环在于：**粗排保证高召回池（Retrieve） $\to$ 选对输入架构与 Listwise/蒸馏训练的高质量 Reranker（Rerank） $\to$ 做好 `only_second` 截断、按长度分桶与阈值校准（Serve） $\to$ 用 NDCG / MRR / P99 延迟持续闭环迭代。**