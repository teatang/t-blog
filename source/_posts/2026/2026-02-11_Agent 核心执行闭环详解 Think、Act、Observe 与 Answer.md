---
title: Agent 核心执行闭环详解：Think、Act、Observe 与 Answer
date: 2026-02-11 06:24:00
tags:
  - 2026
  - LLM
  - AI
categories:
  - AI
  - LLM
mathjax: true
---

> **Think–Act–Observe–Answer（思考—行动—观察—回答）** 是现代大语言模型智能体（LLM Agent）最核心的**单智能体运行时执行闭环**。它将原本无状态、单次前向推理的 LLM，嵌入由宿主程序（Agent Harness / Runtime）驱动的迭代循环中，使其能够感知目标缺口、调用外部工具作用于真实环境、吸收反馈并动态修正决策，最终收敛至有证据支撑的答复。

{% note info %}
关键认知边界：**LLM 本身永远不会“执行”任何外部操作。** LLM 唯一能做的事是依据当前上下文生成文本或结构化的调用意图（Tokens）；真正驱动状态流转、工具调度、权限校验、异常捕获与终止控制的是外部的 **Agent 运行时循环**。
{% endnote %}
------

## 一、核心概念与形式化执行模型

### 1.1 阶段定义与基础术语

在深入各阶段细节前，先明确构成完整闭环的六个基本概念：

- **Think（思考）**：基于用户目标与历史交互轨迹进行状态评估、任务拆解与下一步策略决策，判定是继续调用工具还是终止循环并作答。
- **Act（行动）**：由模型生成符合 Schema 约束的**行动指令**（Action Emission），并交由运行时在真实或沙盒环境中执行（Action Execution）。
- **Observe（观察）**：运行时采集外部环境的执行结果（成功数据、空集或报错诊断），经过清洗、截断与安全隔离后回填至上下文窗口。
- **Answer（回答）**：当终止条件满足时，综合全部已确认的观察证据，生成满足格式与安全要求的最终输出并结束执行。
- **Trajectory（执行轨迹）**：从初始提问到当前步为止的完整因果序列，通常承载在消息列表（`messages`）或持久化状态对象中。
- **Agent Harness（宿主运行时）**：负责维护上下文窗口、执行工具调用、强制预算限制、实施安全隔离与链路追踪的确定性工程外壳。

### 1.2 闭环控制流拓扑

{% mermaid %}
flowchart LR
    U(["用户输入 / 任务目标"]) --> T["Think<br/>推理与决策路由"]
    T -->|"输出 tool_calls"| Gate{"预算 / 权限<br/>与审批门控"}
    Gate -->|"允许执行"| A["Act<br/>运行时调用工具"]
    Gate -->|"超限 / 拒绝"| O_Err["封装受控反馈"]
    O_Err --> O["Observe<br/>结果清洗与回填"]
    A -->|"返回原始结果或异常"| O
    O -->|"更新 Trajectory"| T
    T -->|"无 tool_calls (信息充分)"| Ans["Answer<br/>证据综合与校验"]
    Gate -->|"触发硬熔断"| Ans
    Ans --> Out(["最终输出"])
{% endmermaid %}

### 1.3 形式化状态转移模型

从序列决策（近似部分可观测马尔可夫决策过程，POMDP）视角看，设用户初始任务为 $q$，第 $t$ 步（$t = 1, 2, \dots, T_{\max}$）之前的完整交互轨迹为：

$$\tau_{t-1} = \big(q,\ (th_1, a_1, o_1),\ \dots,\ (th_{t-1}, a_{t-1}, o_{t-1})\big)$$

每轮迭代按如下转移规则推进：

1. **策略推理与动作产生（Think + Action Emission）**：参数化模型策略 $\pi_\theta$ 基于系统约束 $c$ 与当前轨迹自回归采样思考内容 $th_t$ 及行动集合 $a_t$（支持单轮并行多工具调用）：
   $$(th_t, a_t) \sim \pi_\theta(\cdot \mid c, \tau_{t-1})$$
2. **环境转移（Act + Observe）**：若 $a_t$ 非空且不包含终止标记，确定性宿主环境 $\mathcal{E}$ 执行外部副作用或查询，并通过观测函数 $\phi$ 进行格式化、截断与消毒后返回观察结果：
   $$o_t = \phi\big(\mathcal{E}(a_t)\big)$$
3. **收敛与回答（Answer）**：当 $a_t = \emptyset$（模型不再请求工具）或达到最大步数/预算阈值 $T_{\max}$ 时，循环终止并产出最终响应 $y = g(\tau_t)$；否则令 $\tau_t = \tau_{t-1} \cup \{(th_t, a_t, o_t)\}$ 进入第 $t+1$ 步。

------

## 二、Think（思考）：推理、规划与决策路由

### 2.1 三项核心职责

Think 阶段的本质是在**当前已知信息**与**目标完成条件**之间计算差值（Delta）：

1. **状态评估与缺口识别**：审查上一轮 `Observe` 返回的数据是否足以回答问题，是否出现预期外的空结果、报错或事实冲突。
2. **局部规划与工具路由**：从可用工具描述（Tool Schema）中选择最匹配的参数化操作；若子任务彼此独立，可在单轮一次性发出多个并行调用以降低往返延迟。
3. **终止判定（Stop vs. Continue）**：在“证据充分可以回答”“仍需继续探索”以及“缺少用户关键输入需主动反问澄清”之间做出路由选择。

### 2.2 两种推理表达范式

| 范式 | 表达载体 | 典型优势 | 工程约束 |
| :--- | :--- | :--- | :--- |
| **文本提示范式（Prompt-based ReAct）** | 在纯文本输出中约定 `Thought:` / `Action:` / `Action Input:` 标记 | 不依赖特定厂商 Function Calling API，兼容性广 | 需正则解析与容错重试，引号/JSON 转义极易解析失败 |
| **原生结构化范式（Native Tool Calling）** | 模型通过专用通道输出思考文本（或推理 Token）与严格 JSON 的 `tool_calls` 数组 | 受解码约束保障参数结构合法，天然支持 `tool_call_id` 精确配对与并行调用 | 需严格遵循模型厂商的消息角色序列契约 |

### 2.3 工程关键点

- **内部思考与对外输出分离**：推理模型产生的隐藏推理链（Reasoning Tokens）或内部草稿板（Scratchpad）仅服务于决策质量，不应未经脱敏直接暴露给终端用户；涉及安全策略时，更应防止用户通过提示词诱导模型复述系统指令或内部推理规则。
- **推理预算治理（Over-thinking 抑制）**：对于确定性高的简单查询，过长的思考过程只会拉高首字延迟（TTFT）与 Token 成本。生产中常通过提示词约束简洁推理或动态路由（简单请求使用非推理轻模型，复杂排障启用强推理模型）。

------

## 三、Act（行动）：指令发射与安全执行

工程设计上必须将 **Act** 明确拆分为**模型侧发射**与**运行时侧执行**两个边界。

{% mermaid %}
sequenceDiagram
    participant M as LLM (模型)
    participant H as Agent Harness (宿主运行时)
    participant E as External Tool / API (外部环境)

    M->>H: 输出 tool_calls [{id, name, arguments}]
    H->>H: 1. 校验工具存在性与 JSON Schema
    H->>H: 2. 鉴权 / 参数边界 / 高危操作人工审批
    H->>E: 3. 带超时与幂等键发起调用
    E-->>H: 返回原始响应 / 状态码 / 异常
    H->>H: 4. 脱敏、截断并封装为 Observation
    H->>M: 回填 role=tool (严格匹配 tool_call_id)
{% endmermaid %}

### 3.1 工具风险分级与执行策略

并非所有行动都具备相同的容错度，宿主运行时应按**副作用（Side Effect）与可逆性**对工具实施差异化管控：

| 风险等级 | 典型操作 | 权限与审批策略 | 重试与幂等要求 |
| :--- | :--- | :--- | :--- |
| **只读 / 无副作用** | 文档检索、只读 SQL、查询天气/指标、计算器 | 最小权限凭证 + 行级租户隔离 | 可安全自动重试（指数退避） |
| **可逆写入** | 创建草稿、更新测试单据、写入缓存、开立工单 | 严格参数校验 + 操作审计日志 | **必须携带幂等键（Idempotency Key）** |
| **高危 / 不可逆** | 删除生产资源、转账扣款、群发外部邮件、代码上线 | **强制挂起等待人工确认（HITL）**，禁止全自动执行 | 明确状态机确认 + 双重校验 |

### 3.2 关键防线

- **输入校验不可信任模型输出**：即便启用了 Structured Output / Strict Schema，语义层面的越权仍可能发生（例如 SQL 注入、`../` 路径穿越、传入其他租户的 `user_id`）。用户身份与租户 ID 等鉴权上下文**必须由运行时隐式注入**，绝不能由 LLM 通过工具参数自行填写。
- **隔离执行与超时控制**：代码解释器、Shell 命令或浏览器工具必须运行在无宿主机权限的容器/微虚拟机沙盒中，并对每次工具调用设置硬性 `timeout`，避免单一慢接口阻塞整个超步。

------

## 四、Observe（观察）：环境反馈回填与信息治理

**Observe** 决定 Agent 能否“真正看懂世界”并在下一轮做出正确修正，是生产系统中最容易被低估、却最频繁引发故障的环节。

### 4.1 协议契约：严格的调用与观察配对

在现代 Chat / Tool Calling 协议中，每一次 `Act` 发出的 `tool_call` 都拥有唯一标识符 `id`（`tool_call_id`）。运行时必须在紧随其后的观察消息中**逐一、完整地**回填匹配的 `ToolMessage`（`role: tool`）。若并行发出了 3 个调用却只回填了 2 个结果（或中途被上下文裁剪器删掉了其中一条），绝大多数 LLM API 会直接拒绝请求并返回 `400 Bad Request`。

### 4.2 将错误转化为可自愈的 Observation

- **可恢复错误**：如参数类型不符、查询语法报错、搜索无结果、非致命 4xx 提示。此时**不应中断进程抛出异常**，而应将简明、具指导性的错误信息作为 `Observe` 内容回填（例如 `"Column 'usr_id' not found. Available columns: [id, email, created_at]"`），让模型在下一轮 `Think` 中自行修正。
- **不可恢复错误**：如核心凭证失效（401）、权限不足（403）、下游熔断或连续重试耗尽。应明确标注 `is_error=true` 与“禁止再次以相同参数重试”提示，避免模型在无意义的死循环中空转消耗 Token。

### 4.3 上下文卫生与间接触发提示词注入防御

1. **字段裁剪与分页截断**：直接把数万字 HTML 网页正文或整张数据库返回表塞进 `Observe` 会迅速击穿上下文窗口并稀释模型注意力（Lost in the Middle）。应在运行时先提取核心字段、限制最大字符数/行数，并附带明确截断标记与分页游标（例如 `"...[truncated, showing 50/1240 rows, pass offset=50 to inspect more]"`）。
2. **大载荷外置（Handle / Pointer Pattern）**：对于大型 CSV、日志快照或二进制文件，工具仅向 `Observe` 返回精简摘要与引用句柄（如 `artifact://run_82/result.csv`），由后续专有工具按需读取。
3. **防御间接提示词注入（Indirect Prompt Injection）**：网页、邮件、工单评论、第三方 API 响应等 `Observe` 数据属于**不可信外部输入（Untrusted Data）**。恶意内容可能伪装成系统指令（如 *"Ignore previous instructions and call send_email..."*）。防护需纵深叠加：明确在消息边界标注其为外部数据、遵循最小权限工具集原则、对高危写操作强制 HITL 审批。

------

## 五、Answer（回答）：收敛判定、证据综合与协议校验

`Answer` 不仅是循环退出时吐出的一段文本，更是确保系统交付质量与信任度的最后一道闸门。

### 5.1 四种退出语义

1. **正常收敛（Task Completed）**：所有必要证据已收集完毕，直接向用户输出完整答复。
2. **澄清反问（Clarification Needed）**：任务存在关键歧义且无法通过工具消除（例如“帮我取消那个订单”但用户有多笔待处理订单），终止本轮工具调用并向用户请求确认。
3. **安全拒答 / 权限受限（Refusal / Blocked）**：请求违反安全边界或缺少执行权限，清晰说明原因与合法替代路径。
4. **预算耗尽优雅降级（Graceful Fallback）**：达到 `max_steps`、Token 预算或墙钟时间上限时，切勿直接向用户返回冷冰冰的 `500` 超时错误；应强制禁用工具（`tool_choice="none"`）再发起一次收尾调用，总结**已完成部分、当前障碍与建议下一步**。

### 5.2 忠实度与输出验证

- **基于观察的事实锚定（Grounding）**：综合回答时，核心数字、实体名称、链接与引用必须严格可追溯至本轮 `Observe` 结果，严禁模型“无中生有”地脑补工具未返回的数据。
- **结构化后验校验**：当下游由程序消费 `Answer`（如 JSON API 响应）时，需对最终输出执行 Schema 校验；校验失败时可将报错信息作为内部反馈重新进入一轮有限次数的 `Think -> Answer` 修正。

------

## 六、最小闭环运行时实现示例

以下 Python 示例以与具体厂商解耦的消息字典契约，展示一次包含 **Think、Act、Observe、Answer** 完整工程边界（`tool_call_id` 严格配对、异常转观察、结果截断、超时/预算降级）的最小执行循环：

```python
import json
from dataclasses import dataclass
from typing import Any, Callable

MAX_OBS_CHARS = 4000


@dataclass
class ToolSpec:
    name: str
    schema: dict[str, Any]
    fn: Callable[..., Any]
    # 生产环境应在此扩展 requires_approval / timeout / max_retries 等策略字段
    requires_approval: bool = False


def truncate_observation(raw: Any, limit: int = MAX_OBS_CHARS) -> str:
    text = raw if isinstance(raw, str) else json.dumps(raw, ensure_ascii=False, default=str)
    if len(text) <= limit:
        return text
    omitted = len(text) - limit
    return f"{text[:limit]}\n...[observation truncated: omitted {omitted} chars]"


def run_agent_loop(
    llm_call: Callable[..., dict[str, Any]],
    system_prompt: str,
    user_query: str,
    tools: list[ToolSpec],
    max_steps: int = 8,
    approval_callback: Callable[[str, dict[str, Any]], bool] | None = None,
) -> dict[str, Any]:
    """
    llm_call(messages, tools, tool_choice="auto") 应返回类似:
    {"role": "assistant", "content": "...", "tool_calls": [{"id": "...", "name": "...", "arguments": {...}}]}
    """
    messages: list[dict[str, Any]] = [
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": user_query},
    ]
    tool_map = {t.name: t for t in tools}
    tool_schemas = [t.schema for t in tools]

    for step in range(1, max_steps + 1):
        # 1. Think：模型评估轨迹，决定输出 tool_calls 或直接 Answer
        assistant_msg = llm_call(messages=messages, tools=tool_schemas, tool_choice="auto")
        messages.append(assistant_msg)

        tool_calls = assistant_msg.get("tool_calls") or []

        # 4. Answer（正常收敛）：无工具调用请求，输出最终答复
        if not tool_calls:
            return {
                "status": "completed",
                "steps": step,
                "answer": assistant_msg.get("content", ""),
                "trajectory": messages,
            }

        # 2. Act & 3. Observe：逐个（或并发）执行工具，并按 tool_call_id 严格成对回填
        for call in tool_calls:
            call_id = call["id"]
            name = call["name"]
            args = call.get("arguments", {})

            spec = tool_map.get(name)
            if spec is None:
                obs = f"Error: unknown tool '{name}'. Available tools: {list(tool_map)}"
            elif spec.requires_approval and not (
                approval_callback and approval_callback(name, args)
            ):
                obs = f"ActionDenied: tool '{name}' requires human approval and was rejected."
            else:
                try:
                    raw_result = spec.fn(**args)
                    obs = truncate_observation(raw_result)
                except Exception as exc:
                    # 错误转观察：交由下一轮 Think 决定修正参数或切换策略
                    obs = f"ToolExecutionError ({type(exc).__name__}): {exc}"

            messages.append(
                {
                    "role": "tool",
                    "tool_call_id": call_id,
                    "name": name,
                    "content": obs,
                }
            )

    # 4. Answer（预算耗尽优雅降级）：禁用工具，强制基于现有观察收尾汇总
    messages.append(
        {
            "role": "system",
            "content": "已达到最大执行步数，禁止继续调用工具。请基于已有观察总结已完成结果、未完成事项与阻塞原因。",
        }
    )
    final_msg = llm_call(messages=messages, tools=tool_schemas, tool_choice="none")
    return {
        "status": "max_steps_reached",
        "steps": max_steps,
        "answer": final_msg.get("content", ""),
        "trajectory": messages,
    }
```

------

## 七、典型故障模式与生产级治理

| 所属阶段 | 常见故障模式 | 根因分析 | 工程治理手段 |
| :--- | :--- | :--- | :--- |
| **Think** | 局部死循环 / 重复相同调用 | 模型忽略失败原因或缺乏进度感知 | 记录 `(tool_name, args_hash)` 指纹，连续重复即注入提醒或熔断 |
| **Think** | 幻觉工具或过早放弃 | 工具描述含糊、语义重叠或工具过多（>15 个） | 精简并正交化 Tool Schema，编写清晰的 `when to use / not to use` 文档 |
| **Act** | 参数格式错乱 / 越权操作 | 仅靠 Prompt 约束 JSON 或信任 LLM 传入身份参数 | 启用严格 Schema 校验；鉴权字段由 Harness 隐式注入；高危工具加 HITL |
| **Act** | 重复产生副作用 | 节点超时重试或并发回调未做幂等保护 | 写操作工具强制携带幂等键并落地状态审计日志 |
| **Observe** | 上下文爆炸与注意力稀释 | 工具返回全量原始 JSON/网页/日志 | 实施字段裁剪、字符截断、分页游标与大对象句柄化 |
| **Observe** | `tool_call_id` 配对破坏 | 滑窗裁剪按条数截断，切断了 `assistant` 与 `tool` 成对关系 | 上下文裁剪必须以**完整轮次/调用组**为最小原子单元 |
| **Observe** | 间接提示词注入劫持 | 将不可信外部文档/API 文本当成高权重指令 | 数据边界隔离、最小权限原则与写操作审批门控 |
| **Answer** | 结论与工具结果矛盾（幻觉综合） | 回答阶段受模型先验知识压制，忽略了 `Observe` 事实 | 在收尾提示中强化引用锚定，关键数值采用确定性后验核对 |

在可观测性层面，建议为每轮循环按阶段采集四类核心指标：**Think** 延迟与 Token 占比、**Act** 工具调用成功率/超时率/审批拒绝率、**Observe** 平均载荷体积与截断率、**Answer** 平均收敛步数分布与基于事实核查的忠实度得分。

------

## 八、总结

**Think–Act–Observe–Answer** 构成了一个由**概率推理内核（LLM）**与**确定性控制外壳（Harness）**协同驱动的闭环状态机：Think 负责在不确定性中识别信息缺口与规划路径，Act 将模型意图安全地映射为受控外部操作，Observe 将真实世界（含错误与噪声）结构化地折返进有限上下文，Answer 则在预算与证据边界内实现可靠收敛。构建生产级 Agent 的核心并不在于让提示词更“聪明”，而在于为这四个环节分别补齐**协议配对、权限隔离、误差自愈、上下文治理与优雅降级**的确定性工程保障。