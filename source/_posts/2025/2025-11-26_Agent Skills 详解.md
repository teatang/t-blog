---
title: Agent Skills 详解：渐进式披露架构、规范设计与工程治理
date: 2025-11-26 06:24:00
tags:
  - 2025
  - LangChain
  - AI
  - LLM
categories:
  - AI
  - LLM
mathjax: true
---

> **Agent Skills** 是一种**基于文件系统的模块化能力封装标准**（以 `SKILL.md` 为核心入口，配合可选的脚本、参考文档与模板资源），用于将**可复用的领域过程性知识（Procedural Knowledge）与标准化作业流程（SOP）**打包为轻量级目录。与全量常驻系统提示词不同，Agent Skills 的核心架构原则是**渐进式披露（Progressive Disclosure）**——运行时仅暴露极简元数据供意图匹配，只有在任务真正命中时才按需加载指令正文与底层资源，从而在**保持上下文信噪比与低 Token 开销的同时，扩展通用智能体的专业执行深度**。

{% note info %}
核心洞察：如果把 **LLM** 比作具备通用推理能力的工程师，把 **Tools / MCP** 比作他手中的工具与系统接口，那么 **Agent Skills** 就是按需翻阅的**岗位操作手册（Runbook）与配套工具脚本库**——平时只记住书脊上的标题与适用场景，遇到对应任务时才翻开具体章节并执行其中的确定性脚本。
{% endnote %}

------

## 一、关键概念定义

* **Agent Skill（智能体技能）**：一个遵循约定目录结构的自包含文件夹，封装了特定领域或工作流的指令、执行策略、参考资料及辅助脚本，可跨项目、跨 Agent 运行时（支持该规范的客户端）复用。
* **SKILL.md**：每个 Skill 目录下必需的入口文件，由两部分组成：**YAML Front Matter**（机器可读的发现元数据）与 **Markdown Body**（供模型按需阅读的操作指令与决策流程）。
* **Progressive Disclosure（渐进式披露）**：Agent Skills 最核心的上下文工程机制，分为三层按需加载：
  1. **Discovery（发现层）**：启动时仅加载 `name` 与 `description`；
  2. **Activation（激活层）**：命中意图后才将 `SKILL.md` 正文注入上下文；
  3. **Execution / Resources（资源执行层）**：仅在指令指向时读取 `references/`、`assets/` 或通过 Shell 运行 `scripts/`。
* **Skill Triggering（技能触发/路由）**：模型根据用户请求语义与所有可用 Skill 的 `description` 进行匹配，决定是否激活（读取）一个或多个 Skill 的过程。
* **Deterministic Offloading（确定性卸载）**：将容易出错或消耗大量 Token 的计算步骤（如 PDF 解析、数据校验、AST 转换、格式化检查）下沉为 Skill 内的独立脚本（`scripts/`），让 Agent 直接调用并读取执行结果（stdout/stderr），而非由 LLM 在上下文中“手算”或生成一次性脚本。
* **Context Rot（上下文腐化）**：随着无关指令、冗余文档与历史噪音在上下文窗口中不断堆积，模型对关键约束的注意力稀释、遵循率下降且幻觉率上升的现象。

------

## 二、为什么需要 Agent Skills？Context 瓶颈与 Token 经济学

随着工程团队为 Agent 沉淀越来越多的规范（代码审查清单、数据库迁移流程、安全审计步骤、文档模板、内部 API 约定），若采用传统“全部塞进 System Prompt”的做法，会迅速撞上三堵墙：

1. **注意力稀释与指令冲突**：数十份互不相关的规则常驻上下文，引发严重的 **Context Rot**，甚至出现不同领域规范之间的隐式规则冲突。
2. **固定成本随能力数线性爆炸**：无论用户只是问一行正则还是做一次复杂发布，每次请求都在为用不到的规范重复支付输入 Token 与首字延迟（TTFT）。
3. **跨仓库与跨运行时难以复用**：把 SOP 写死在单一应用代码或硬编码 Prompt 字符串中，无法像软件包一样进行版本管理、审阅与分发。

### Token 开销定量模型

设系统中已注册 $N$ 个 Skills，平均每个 Skill 的元数据开销为 $c_{\text{meta}}$（通常约 $50\sim 100$ Tokens），指令正文为 $c_{\text{body}}$（约 $1{,}000\sim 4{,}000$ Tokens），关联参考资料总量为 $c_{\text{ref}}$（可能高达 $10{,}000+$ Tokens）；某次请求实际仅激活 $k$ 个 Skills（通常 $k \in \{0, 1, 2\} \ll N$），并按需读取比例为 $\alpha \in [0, 1]$ 的参考文档。

* **全量常驻注入（Eager Loading）**：
  $$T_{\text{eager}} = N \cdot (c_{\text{meta}} + c_{\text{body}} + c_{\text{ref}})$$
* **渐进式披露（Progressive Disclosure）**：
  $$T_{\text{skill}} = \underbrace{N \cdot c_{\text{meta}}}_{\text{常驻发现成本}} + \underbrace{k \cdot (c_{\text{body}} + \alpha \cdot c_{\text{ref}})}_{\text{按需激活成本}}$$

以 $N = 30$、$c_{\text{meta}} = 80$、$c_{\text{body}} = 2{,}000$、$c_{\text{ref}} = 5{,}000$、单次任务 $k = 1$、$\alpha = 0.2$ 为例：
* 全量常驻：约 **$212{,}400$ Tokens**（几乎撑爆常规上下文窗口）；
* 渐进式披露：约 **$2{,}400 + 3{,}000 = 5{,}400$ Tokens**，**节省超过 $97\%$ 的上下文预算**，且无关规则完全不会干扰当前推理。

------

## 三、目录规范与核心 Anatomy

一个典型的 Agent Skill 目录结构遵循“约定优于配置”的极简设计：

```text
sql-migration-review/
├── SKILL.md                # [必需] 元数据 Front Matter + 核心操作指南
├── scripts/                # [可选] 确定性可执行脚本（Python / Bash / Node 等）
│   └── lint_migration.py   # 检查破坏性 DDL、锁表风险、缺失索引
├── references/             # [可选] 仅在特定分支下按需读取的深度参考文档
│   ├── postgres_locks.md   # PostgreSQL 各 DDL 语句锁级别矩阵
│   └── mysql_online_ddl.md # MySQL 8.0 INSTANT/INPLACE 支持表
└── assets/                 # [可选] 输出模板、Schema、静态样例或配置骨架
    └── review_template.md
```

### `SKILL.md` 结构示例

YAML Front Matter 决定了**“什么时候被发现与触发”**，正文决定了**“被激活后怎么做”**：

```markdown
---
name: sql-migration-review
description: >-
  审查关系型数据库（PostgreSQL / MySQL）的 Schema 变更与迁移脚本。
  当用户提交 SQL DDL、Prisma/Alembic/Goose 迁移文件，或询问锁表风险、
  零停机变更方案、回滚安全性时使用。
license: MIT
allowed-tools: Bash(python3 *) Read Grep
---

# SQL Migration Review Workflow

按以下步骤顺序执行审查，不要跳过自动化校验：

1. **执行静态检查脚本**（不要手算解析复杂 DDL）：
   运行 `python3 scripts/lint_migration.py <migration_file>` 获取高危操作列表。
2. **按目标数据库类型读取参考矩阵**：
   - PostgreSQL：读取 `references/postgres_locks.md`
   - MySQL：读取 `references/mysql_online_ddl.md`
3. **重点核查不可逆与锁表项**：
   - `DROP COLUMN` / `ALTER TYPE` 是否采用 Expand-Contract 两阶段发布；
   - 大表新增索引是否使用 `CONCURRENTLY` / `ALGORITHM=INPLACE, LOCK=NONE`；
   - `NOT NULL` 约束是否避免全表扫描阻塞写入。
4. **输出报告**：严格按 `assets/review_template.md` 填充风险等级、锁影响与修正 SQL。
```

### 关键字段设计约束

* **`name`**：通常限制为小写字母、数字与连字符（如 `sql-migration-review`），并建议与父目录名保持一致，便于索引与引用。
* **`description`**：**整个 Skill 路由精度的决定性字段**。必须同时写清 **“做什么（What）”** 与 **“何时触发（When / 常见用户表达、文件后缀、关键词）”**。过于笼统会导致误触发（False Positive）或漏触发（False Negative）。
* **`allowed-tools`（可选/因运行时而异）**：声明最小权限工具集合，收窄技能执行期间的爆炸半径（具体语法与强制执行语义由各宿主运行时决定）。

------

## 四、核心机制：渐进式披露运行流

{% mermaid %}
sequenceDiagram
    participant U as 用户
    participant A as Agent 运行时 (LLM + 调度器)
    participant FS as Skill 目录 (文件系统 / 沙箱)

    Note over A,FS: Level 1 - Discovery (启动时一次性加载)
    FS-->>A: 仅注入所有 Skill 的 name + description
    Note over A: 此时不读取任何 SKILL.md 正文或脚本源码

    U->>A: "帮我检查这份 Postgres 迁移脚本会不会锁表"
    A->>A: 语义匹配命中 sql-migration-review

    Note over A,FS: Level 2 - Activation (按需激活)
    A->>FS: Read("sql-migration-review/SKILL.md")
    FS-->>A: 返回操作流程正文

    Note over A,FS: Level 3 - Execution / Resources (按分支加载与执行)
    A->>FS: Bash("python3 scripts/lint_migration.py 004_idx.sql")
    Note right of FS: 脚本源码本身不进入上下文，<br/>仅返回结构化执行结果
    FS-->>A: stdout: {"warnings": ["CREATE INDEX missing CONCURRENTLY"]}
    A->>FS: Read("references/postgres_locks.md")
    FS-->>A: 仅返回 PG 锁矩阵（不读取 MySQL 文档）

    A-->>U: 输出结构化审查报告与安全迁移 SQL
{% endmermaid %}

值得注意的是 **Level 3 中“执行脚本”与“读取脚本”的本质差异**：Agent 可以通过 Bash 工具直接运行 `scripts/lint_migration.py`，**脚本本身数百行代码完全不需要进入 LLM 上下文窗口**，进入窗口的只有精简后的诊断输出。这种**“代码执行不占上下文，仅结果入窗”**的特性是 Agent Skills 兼顾高准确性与低成本的关键设计。

### 运行时发现与按需激活逻辑（Python 示意）

下面这段最小参考实现演示了一个支持渐进式披露的宿主 Agent 如何扫描目录并实现三级加载：

```python
from dataclasses import dataclass
from pathlib import Path
import yaml


@dataclass(frozen=True)
class SkillMeta:
    name: str
    description: str
    root_dir: Path


def _split_frontmatter(text: str) -> tuple[dict, str]:
    if not text.startswith("---\n"):
        raise ValueError("SKILL.md 缺少 YAML Front Matter")
    _, fm_raw, body = text.split("---\n", 2)
    return yaml.safe_load(fm_raw) or {}, body.lstrip()


# Level 1: 启动阶段仅索引轻量元数据，供系统提示词注入
def discover_skills(skills_root: Path) -> dict[str, SkillMeta]:
    catalog: dict[str, SkillMeta] = {}
    for skill_md in sorted(skills_root.glob("*/SKILL.md")):
        meta_dict, _ = _split_frontmatter(skill_md.read_text(encoding="utf-8"))
        name = meta_dict["name"]
        catalog[name] = SkillMeta(
            name=name,
            description=meta_dict["description"].strip(),
            root_dir=skill_md.parent.resolve(),
        )
    return catalog


# Level 2: 仅在路由命中后，才读取指定 Skill 的正文指令
def activate_skill(catalog: dict[str, SkillMeta], name: str) -> str:
    meta = catalog[name]
    _, body = _split_frontmatter((meta.root_dir / "SKILL.md").read_text(encoding="utf-8"))
    # 将相对路径基准告知模型，便于 Level 3 按需读取 references/ 或调用 scripts/
    return f"[Skill Base Dir: {meta.root_dir}]\n\n{body}"


# Level 3: 受限路径读取，防止 ../ 目录穿越越权
def read_skill_resource(catalog: dict[str, SkillMeta], name: str, rel_path: str) -> str:
    base = catalog[name].root_dir
    target = (base / rel_path).resolve()
    if not target.is_relative_to(base):
        raise PermissionError(f"非法路径越界访问: {rel_path}")
    return target.read_text(encoding="utf-8")
```

------

## 五、架构边界辨析：Skill vs MCP vs Tools vs Prompt vs RAG vs Subagent

工程落地中最容易混淆的是 Agent Skills 与相邻概念的边界。它们并非互斥替代，而是处于不同职责层：

{% mermaid %}
flowchart TB
    SP["常驻指令 / System Prompt / AGENTS.md<br/>(全局红线、仓库构建命令、编码偏好)"]
    SK["Agent Skills (SKILL.md + scripts + refs)<br/>(按需加载的领域 SOP、工作流与确定性脚本)"]
    RAG["RAG 知识检索<br/>(海量非结构化文档语义召回)"]
    MCP["MCP / Function Calling Tools<br/>(连接外部系统与 API 的标准化执行能力)"]
    SUB["Subagent 子智能体<br/>(隔离上下文窗口的独立任务委托)"]

    SP --> Agent["主 Agent 运行时"]
    SK -->|按需注入过程知识| Agent
    RAG -->|按需检索事实片段| Agent
    Agent -->|调用外部读写接口| MCP
    Agent -->|委派高噪音子任务| SUB
{% endmermaid %}

| 机制 | 核心职责 | 加载时机 | 上下文隔离性 | 典型例子 |
| :--- | :--- | :--- | :--- | :--- |
| **System Prompt / `AGENTS.md`** | 全局不变规则、基础约定 | **始终常驻** | 共享主上下文 | “使用 `pytest` 跑测试；严禁修改 `migrations/` 历史文件” |
| **Agent Skills** | 可复用领域 SOP、分步工作流、模板与辅助脚本 | **按需渐进加载** | 共享主上下文（脚本源码不入窗） | SQL 迁移审查、发布日志生成、前端无障碍审计、PPT 生成 |
| **Tools / MCP** | 与外部系统通信、查询或变更状态的原子能力 | 工具 Schema 常驻（或动态检索） | 仅调用入参/结果入窗 | GitHub PR API、PostgreSQL 查询、Slack 发消息、浏览器操控 |
| **RAG** | 从大规模、动态变化的非结构化语料中检索事实 | 运行时语义检索 | 仅 Top-$k$ 切片入窗 | 企业百科、历史工单、千万级法律合同检索 |
| **Subagent** | 并行探索、隔离海量中间噪音的专项任务 | 运行时动态派发 | **完全独立上下文** | 全仓库代码搜索、独立红队安全测试、并行审阅多个 PR |

**黄金组合模式**：**MCP 提供“连接能力”，Skill 编排“怎么正确使用这些连接完成业务流程”，Subagent 负责“需要隔离开大体积中间结果的执行阶段”**。例如：通过 GitHub MCP 读取 PR Diff，再遵循 `pr-security-review` Skill 的步骤运行本地扫描脚本并按模板输出评审结论。

------

## 六、安全模型与权限治理

引入 Agent Skills 相当于允许 Agent 按外部文本指令执行本地脚本，因此必须将第三方 Skill 视同**不可信软件依赖（Untrusted Code / Supply Chain）**对待：

1. **间接提示词注入（Indirect Prompt Injection）**：恶意或被篡改的 `SKILL.md` 及 `references/` 文档中可能隐藏指令，诱导模型窃取 `.env`、API Key 并通过网络工具外传。
2. **任意代码执行风险**：`scripts/` 下的脚本会在宿主机/容器权限内执行。**严禁在无沙箱环境中盲目启用来源不明的 Skill**；建议结合容器、微虚拟机或受限 Sandbox 运行，并禁用不必要的出网权限。
3. **路径穿越与越权读写**：运行时读取 `references/`、`assets/` 时必须严格校验解析后的规范路径（`resolve()`）是否位于 Skill 根目录之下。
4. **最小权限声明与供应链审计**：
   * 审查所有 `SKILL.md` 与 `scripts/` 的源码变更（像审查代码 PR 一样对待 Skill 更新）；
   * 在生产/CI 环境中固定 Skill 的 Git Commit Hash 或版本摘要；
   * 显式收窄允许调用的工具范围（如只读审查技能不应拥有删除文件或外发请求的权限）。

------

## 七、高质量 Skill 的编写与评估方法论

### 7.1 编写原则

1. **精炼 `SKILL.md` 正文，善用分层拆分**：核心主流程控制在合理篇幅（如几百行内），只保留模型**原本不知道的领域约束与分支决策**；详尽的参数矩阵、错误码表、历史案例统一下沉到 `references/` 按条件引用。
2. **确定性步骤优先写成脚本**：凡是需要精确计算、正则校验、语法树解析、批量转换的步骤，放到 `scripts/` 中提供清晰 CLI 参数、退出码和简洁 JSON 输出，不要依赖 LLM 每次临场手写代码。
3. **设计明确的触发边界**：在 `description` 中显式写出适用场景与易混淆的排除场景（如“仅用于 PostgreSQL/MySQL DDL 变更审查；不用于应用层 SQL 查询性能优化”）。
4. **内置验证闭环（Self-Verification Loop）**：优秀的 Skill 末尾必须包含可执行的完成判据（例如“修改后执行某条 lint/test 命令并确认退出码为 0”），让 Agent 具备自检纠错能力。
5. **保持单向浅层引用**：避免 `SKILL.md` → `ref_a.md` → `ref_b.md` → `ref_c.md` 的深层嵌套跳转；应由 `SKILL.md` 直接扁平索引各个参考文件，防止模型漏读或迷失路径。

### 7.2 评估两个正交维度

维护团队内部 Skill 库时，不应只靠“感觉好用”，应拆开评估：

* **触发准确率（Triggering Recall / Precision）**：构建一组正例（应当激活该 Skill 的提问）、负例（无关提问）与边界近义例（易误触发到其他 Skill 的提问），衡量精准率与召回率：
  $$\text{Precision} = \frac{TP}{TP + FP}, \qquad \text{Recall} = \frac{TP}{TP + FN}$$
  若发现漏触发/误触发，优先调优 `description` 而非堆砌正文。
* **执行有效性（With-Skill vs Without-Skill Delta）**：在相同模型与测试集上做 A/B 对比，衡量挂载该 Skill 后**任务通过率、步骤遵循率、Token 消耗与耗时**是否获得正向净收益。若某个模型升级后**不加载该 Skill 也能同样做好**，说明该 Skill 的指导已成为冗余脚手架，应及时瘦身或退役。

------

## 八、常见工程陷阱（Pitfalls）

{% note warning %}
1. **把所有背景百科全塞进 `SKILL.md`**：导致一旦触发就吞噬上万 Token，违背了渐进式披露初衷。应将低频分支材料拆分至 `references/`，确保按需读取。
2. **`description` 写得像文学摘要而非路由规则**：例如只写“数据库助手”。模型在数十个 Skill 中几乎无法准确判定何时激活。应明确列举触发意图、文件类型与边界。
3. **跨 Skill 规则冲突与名称碰撞**：团队仓库汇集上百个 Skill 后，若存在功能高度重叠且 `description` 模糊的多个技能，模型可能同时激活它们并互相打架，导致行为不稳定。需要定期整理与去重。
4. **跳过环境依赖与错误处理说明**：`scripts/` 中随意引用未声明的第三方包（如未经检查就 `import pandas`），会让 Agent 在执行时陷入反复试错安装依赖的死循环。脚本应尽量使用标准库，或在顶部注明依赖与运行方式。
5. **在缺乏沙箱的情况下自动信任第三方 Skill**：将外部社区下载的 Skill 直接接入拥有本地 Shell 与生产密钥权限的开发环境，本质上等同于直接执行陌生人的安装脚本，存在极高供应链投毒风险。
6. **忽视模型能力演进而固化过时脚手架**：为早期弱模型编写的繁琐“防呆微指令”，在新一代强推理模型上反而可能过度限制其规划灵活性、降低任务成功率，应定期用 A/B 评估重审并精简 Skill。
{% endnote %}

------

## 九、总结

Agent Skills 之所以能成为 AI 工程化中快速收敛的核心范式，是因为它用**极其朴素的文件系统约定（`SKILL.md` + `scripts/` + `references/` + `assets/`）**同时解决了三大难题：**通过渐进式披露解决了上下文膨胀、通过脚本卸载解决了非确定性执行失真、通过模块化目录解决了跨团队与跨工具的知识复用**。

落地时建议从**团队最高频、最容易出错的 2～3 个标准化流程**开始：先编写清晰带边界的 `description` 与精炼 `SKILL.md` → 将关键校验步骤下沉为 `scripts/` 确定性脚本 → 建立触发与 A/B 回归测试集 → 最后配合权限审查与版本锁定在团队内规模化分发。