---
title: LangGraph 常用编排模式详解：ReAct、Supervisor 与 Plan-Execute
date: 2025-11-21 06:24:00
tags:
  - 2025
  - LangChain
  - AI
  - LLM
categories:
  - AI
  - 开发框架
mathjax: true
---

> **LangGraph 编排模式（Orchestration Patterns）** 是指基于**有状态有向循环图（Stateful Directed Cyclic Graph）**构建大语言模型（LLM）应用时，对**控制流（由谁在何时执行）**与**数据流（状态如何合并与隔离）**的标准化架构抽象。与仅支持无环流水线（DAG）的传统调用链不同，LangGraph 借鉴 Pregel 批量同步并行（BSP）模型，原生支持循环迭代、条件路由、动态并发扇出、持久化检查点与人工中断（Human-in-the-Loop）。

{% note info %}
核心权衡：Agent 编排的本质是在**确定性（可预测、低延迟、易审计）**与**自主性（适应开放式任务与动态纠错）**之间定位工程平衡点。复杂度更高的多智能体拓扑并不自动带来更优效果——能用单节点或确定性工作流解决的问题，不应引入不必要的自治循环。
{% endnote %}
------

## 一、LangGraph 编排的形式化执行模型

### 1.1 核心概念定义

在深入具体模式前，先明确构成所有 LangGraph 编排拓扑的五个基础原语：

- **State（共享状态）**：贯穿整张图的结构化数据契约（通常定义为 `TypedDict`、`dataclass` 或 Pydantic 模型）。状态字段可绑定**归约函数（Reducer）**（如 `operator.add` 或 `add_messages`），否则默认采用覆写语义（Last-Write-Wins）。
- **Node（执行节点）**：接收当前状态并返回**局部状态增量（Partial State Update）**的纯 Python/异步函数，也可以是一张封装完成的子图（Subgraph）。
- **Edge 与 Conditional Edge（边与条件边）**：定义节点间的拓扑转移。普通边表达确定性顺序流转；条件边在运行时读取状态并动态返回下一跳节点名（或并发 `Send` 指令列表）。
- **`Command` 原语**：将**状态更新（`update`）**与**动态路由跳转（`goto`）**合二为一的返回值对象，避免为每个路由逻辑额外编写冗余的条件边函数，尤其适用于多智能体间的交接与跨子图跳转。
- **`Send` 原语**：用于在运行时动态发起**扇出（Fan-out）**并发任务，将主状态切片为多个独立子负载派发至同一 Worker 节点并行执行，再通过 Reducer 自动完成**扇入（Fan-in）**聚合。

### 1.2 超步（Superstep）状态转移模型

在 LangGraph 运行时中，图的执行按离散的**超步（Superstep）** $t = 0, 1, 2, \dots$ 推进。设第 $t$ 步的全局状态为 $S_t$，当前激活的节点集合为 $\mathcal{A}_t$。每个激活节点 $v \in \mathcal{A}_t$ 并行计算局部更新 $\Delta_v = f_v(S_t)$，随后系统在超步边界通过各字段对应的归约运算符 $\oplus$ 统一提交新状态：

$$S_{t+1} = S_t \oplus \big(\bigoplus_{v \in \mathcal{A}_t} \Delta_v\big)$$

当下一步待激活节点集合 $\mathcal{A}_{t+1} = \emptyset$（或显式到达 `END`）时，图执行终止。若超过预设的 `recursion_limit`（最大超步阈值），运行时抛出 `GraphRecursionError`，从框架层面兜底防止死循环。

------

## 二、闭环 ReAct 模式（Reasoning + Acting Loop）

### 2.1 定义与运行机制

**ReAct（Reasoning and Acting）** 是单智能体最经典的闭环编排模式。其核心思想是让 LLM 在**推理（生成思考与工具调用指令）**与**行动（在外部环境中执行工具并获取观察结果 Observation）**之间交替迭代，直到模型判定信息充分、不再发起工具调用并输出最终答复。

{% mermaid %}
flowchart LR
    S(["START"]) --> R["reason (LLM 决策)"]
    R -->|"AIMessage 含 tool_calls"| T["tools (执行工具)"]
    T -->|"回填 ToolMessage"| R
{% endmermaid %}

闭环 ReAct 依赖三个关键工程机制：
1. **消息归约器（`add_messages`）**：按消息 ID 追加或原地更新 `AIMessage` 与 `ToolMessage`，保证工具调用 ID（`tool_call_id`）与观察结果严格成对，满足模型 API 的上下文契约。
2. **并行工具调用（Parallel Tool Calling）**：单次 `AIMessage` 可包含多个 `tool_calls`，`tools` 节点并发执行后一次性将所有 `ToolMessage` 回填给下一轮推理，降低往返超步数。
3. **错误反馈而非进程崩溃**：外部 API 超时或参数校验失败时，不应让异常直接击穿图执行；应捕获异常并封装为带错误详情的 `ToolMessage` 回填给 LLM，使其有机会在下一闭环中修正参数或切换备选工具。

### 2.2 标准 `StateGraph` 实现

```python
from typing import Annotated, Literal, TypedDict

from langchain_core.messages import AnyMessage, ToolMessage
from langchain_core.tools import BaseTool
from langgraph.graph import END, START, StateGraph
from langgraph.graph.message import add_messages


class ReActState(TypedDict):
    messages: Annotated[list[AnyMessage], add_messages]
    step_count: int


def build_react_graph(llm, tools: list[BaseTool], max_steps: int = 12):
    llm_with_tools = llm.bind_tools(tools)
    tools_by_name = {tool.name: tool for tool in tools}

    def reason(state: ReActState) -> dict:
        response = llm_with_tools.invoke(state["messages"])
        return {
            "messages": [response],
            "step_count": state["step_count"] + 1,
        }

    def execute_tools(state: ReActState) -> dict:
        last_msg = state["messages"][-1]
        tool_messages: list[ToolMessage] = []
        for call in last_msg.tool_calls:
            tool = tools_by_name.get(call["name"])
            if tool is None:
                content = f"Error: unknown tool '{call['name']}'"
            else:
                try:
                    result = tool.invoke(call["args"])
                    content = str(result)
                except Exception as exc:
                    # 将错误作为 Observation 反馈给模型，支持闭环自愈
                    content = f"ToolExecutionError: {exc}"
            tool_messages.append(
                ToolMessage(content=content, tool_call_id=call["id"])
            )
        return {"messages": tool_messages}

    def should_continue(state: ReActState) -> Literal["tools", "__end__"]:
        if state["step_count"] >= max_steps:
            return END
        last_msg = state["messages"][-1]
        if getattr(last_msg, "tool_calls", None):
            return "tools"
        return END

    builder = StateGraph(ReActState)
    builder.add_node("reason", reason)
    builder.add_node("tools", execute_tools)

    builder.add_edge(START, "reason")
    builder.add_conditional_edges("reason", should_continue, ["tools", END])
    builder.add_edge("tools", "reason")
    return builder.compile()
```

### 2.3 适用边界与固有局限

- **优势**：结构极简、通用性强，适合工具数量可控（通常 ≤ 10–15 个）、任务路径高度依赖中间观察结果的开放式问答与排障场景。
- **局限**：
  - **短视决策（Greedy Horizon）**：每次只规划下一步动作，缺乏全局视角，面对多阶段长程任务容易偏航或重复调用。
  - **上下文线性膨胀**：每轮完整 `ToolMessage`（如网页正文、SQL 大结果集）持续堆积在 `messages` 中，拉高延迟、Token 成本并诱发注意力稀释（Lost in the Middle）。
  - **工具选择退化**：当单节点绑定的工具过多且语义重叠时，工具误选率显著上升——这正是拆分多智能体（如 Supervisor 模式）的核心动因。

------

## 三、Supervisor 模式（中心化主管多智能体）

### 3.1 定义与拓扑结构

**Supervisor 模式**是一种经典的**星型（Hub-and-Spoke）中心化编排架构**。系统由一个全局协调者 **Supervisor（主管节点）** 和若干职责单一的 **Worker（领域专精智能体/子图）** 组成：

- Supervisor **不直接执行具体领域工具**，仅负责理解全局目标、委派下一跳 Worker，以及在满足完成条件时汇总终止；
- 每个 Worker 仅挂载本领域的少量工具与专属提示词，执行完毕后**将控制权交回 Supervisor**，形成多智能体闭环。

{% mermaid %}
flowchart TD
    S(["START"]) --> Sup["Supervisor (路由与全局监控)"]
    Sup -->|"task: 检索指标"| W1["Researcher Agent"]
    Sup -->|"task: 编写并运行脚本"| W2["Coder Agent"]
    Sup -->|"task: 汇总撰写"| W3["Writer Agent"]
    W1 -->|"返回结果 / Command"| Sup
    W2 -->|"返回结果 / Command"| Sup
    W3 -->|"返回结果 / Command"| Sup
    Sup -->|"next = FINISH"| E(["END"])
{% endmermaid %}

### 3.2 关键架构设计决策

生产落地 Supervisor 模式时，以下三个工程决策直接决定系统质量：

1. **结构化路由输出（Structured Routing）**：不要让 Supervisor 输出自然语言再用正则提取下一跳；应通过 `with_structured_output(RouterDecision)` 强制返回枚举类型 `Literal["researcher", "coder", "FINISH"]`，确保路由决策在语法层 100% 合法。
2. **上下文隔离策略（Context Forwarding Policy）**：
   - *全量历史共享*：所有 Worker 读取同一份 `messages` 列表。实现简单、信息无损，但 Worker 容易受无关领域中间噪声干扰，且 Token 开销呈平方级增长。
   - *任务摘要委派*（推荐用于生产）：Supervisor 在路由决策中显式生成精炼的 `instruction` 仅传给目标 Worker；Worker 在私有状态中完成内部 ReAct 循环后，仅将**最终结论消息**回写至主图 `messages`。
3. **防止“乒乓死循环”（Ping-Pong Loop）**：常见故障是 `Supervisor -> Worker A -> Supervisor -> Worker A` 反复拉扯。缓解手段包括：在路由 Schema 中强制要求输出 `reasoning` 与当前缺口、在状态中维护 `visited_workers` 或 `delegation_count` 硬上限。

### 3.3 基于 `Command` 的现代实现

使用 `Command[Literal[...]]` 可以将路由状态更新与节点跳转内聚在节点内部，代码结构更清晰：

```python
from typing import Annotated, Literal, TypedDict

from langchain_core.messages import AIMessage, AnyMessage, HumanMessage, SystemMessage
from langgraph.graph import END, START, StateGraph
from langgraph.graph.message import add_messages
from langgraph.types import Command
from pydantic import BaseModel, Field

WorkerName = Literal["researcher", "coder", "FINISH"]


class SupervisorState(TypedDict):
    messages: Annotated[list[AnyMessage], add_messages]
    next_instruction: str
    delegations: int


class RouteDecision(BaseModel):
    reasoning: str = Field(description="当前进度评估与委派依据")
    next_worker: WorkerName = Field(description="下一跳执行者，任务完成时返回 FINISH")
    instruction: str = Field(default="", description="下发给目标 Worker 的精炼子任务指令")


def build_supervisor_graph(supervisor_llm, researcher_graph, coder_graph, max_delegations: int = 8):
    router_llm = supervisor_llm.with_structured_output(RouteDecision)

    def supervisor(
        state: SupervisorState,
    ) -> Command[Literal["researcher", "coder", "__end__"]]:
        if state["delegations"] >= max_delegations:
            return Command(
                update={"messages": [AIMessage(content="已达最大委派次数，基于现有结果结束。")]},
                goto=END,
            )

        sys_prompt = SystemMessage(
            content=(
                "你是多智能体主管。可选执行者：researcher（信息检索）、coder（代码分析与计算）。"
                "若已有足够信息回答用户问题，请返回 FINISH。"
            )
        )
        decision: RouteDecision = router_llm.invoke([sys_prompt, *state["messages"]])

        if decision.next_worker == "FINISH":
            return Command(goto=END)

        return Command(
            update={
                "next_instruction": decision.instruction,
                "delegations": state["delegations"] + 1,
            },
            goto=decision.next_worker,
        )

    def make_worker_node(name: str, worker_subgraph):
        def worker_node(state: SupervisorState) -> Command[Literal["supervisor"]]:
            # 上下文隔离：仅传入 Supervisor 提炼的当前子任务指令
            sub_result = worker_subgraph.invoke(
                {"messages": [HumanMessage(content=state["next_instruction"])]}
            )
            final_reply = sub_result["messages"][-1].content
            return Command(
                update={"messages": [AIMessage(content=final_reply, name=name)]},
                goto="supervisor",
            )
        return worker_node

    builder = StateGraph(SupervisorState)
    builder.add_node("supervisor", supervisor)
    builder.add_node("researcher", make_worker_node("researcher", researcher_graph))
    builder.add_node("coder", make_worker_node("coder", coder_graph))

    builder.add_edge(START, "supervisor")
    return builder.compile()
```

### 3.4 优缺点分析

- **优势**：职责边界清晰、工具集按领域解耦、控制流高度可观测与可审计（所有调度均收敛于主管节点）；便于独立测试和替换单个 Worker 子图。
- **劣势**：**所有子步骤必须经由 Supervisor 中转**，额外增加 LLM 调度延迟与 Token 消耗；随着 Worker 数量超过 6–8 个，Supervisor 本身也会面临路由混淆瓶颈（此时可演进为层级化团队结构）。

------

## 四、Plan-and-Execute 模式（规划-执行-重规划）

### 4.1 定义与核心动机

**Plan-and-Execute** 将智能体的认知过程显式解耦为三个独立阶段，形成**战略规划—战术执行—动态修正**的闭环：

1. **Planner（规划器）**：在任务开始时基于全局目标生成一份多步骤、有序的显式执行计划 $P = [p_1, p_2, \dots, p_k]$。
2. **Executor（执行器）**：严格围绕当前队首步骤 $p_1$ 执行（其本身通常是一个轻量化 ReAct 子图），产出的中间事实写入 `past_steps`。
3. **Replanner（重规划器）**：根据原始目标、已完成步骤结果及剩余计划，判定任务是**已可输出最终答复**，还是需要**更新剩余计划**以应对执行偏差或新发现的信息。

```mermaid
flowchart LR
    S(["START"]) --> P["planner (生成初始计划)"]
    P --> Ex["executor (执行队首步骤 p1)"]
    Ex -->|"追加 (p1, result) 至 past_steps"| RP["replanner (评估进度)"]
    RP -->|"仍有剩余/修正计划"| Ex
    RP -->|"已产出最终响应"| E(["END"])
```

### 4.2 与 ReAct 的本质区别

- **决策视野**：ReAct 是单步贪心决策，容易陷入局部循环；Plan-and-Execute 先构建全局蓝图，显著降低多步任务漏步与偏航风险。
- **模型分层与成本优化（Model Tiering）**：这是该模式在工程中最显著的经济优势——仅在低频的 `planner` / `replanner` 节点使用高推理能力、高单价的大模型，而在高频的 `executor` 节点使用低延迟、低成本的轻量模型。
- **动态鲁棒性**：相较于“一次规划、盲目执行到底”的静态计划（如基础版 Plan-only 流水线），引入 `replanner` 节点使其能够在某个步骤失败或检索出意外结论时动态改写后续步骤。

### 4.3 标准实现示例

```python
import operator
from typing import Annotated, Literal, TypedDict

from langchain_core.messages import HumanMessage
from langgraph.graph import END, START, StateGraph
from pydantic import BaseModel, Field


class PlanExecuteState(TypedDict):
    objective: str
    plan: list[str]
    # 跨重规划累积历史步骤结果 (step_desc, execution_output)
    past_steps: Annotated[list[tuple[str, str]], operator.add]
    response: str


class Plan(BaseModel):
    steps: list[str] = Field(description="按依赖顺序排列的待执行步骤列表")


class FinalResponse(BaseModel):
    answer: str = Field(description="面向用户的完整最终答复")


class ReplanAct(BaseModel):
    # 使用包裹模型确保各大模型厂商 structured_output 兼容性一致
    action: FinalResponse | Plan = Field(
        description="任务完成返回 FinalResponse；否则返回更新后的剩余 Plan"
    )


def build_plan_execute_graph(planner_llm, executor_agent, replanner_llm):
    structured_planner = planner_llm.with_structured_output(Plan)
    structured_replanner = replanner_llm.with_structured_output(ReplanAct)

    def plan_step(state: PlanExecuteState) -> dict:
        prompt = f"为以下目标制定最小且可验证的多步执行计划：\n{state['objective']}"
        plan: Plan = structured_planner.invoke([HumanMessage(content=prompt)])
        return {"plan": plan.steps}

    def execute_step(state: PlanExecuteState) -> dict:
        current_task = state["plan"][0]
        context = (
            f"总目标：{state['objective']}\n"
            f"已完成步骤及结果：{state['past_steps']}\n"
            f"当前唯一需要执行的步骤：{current_task}"
        )
        result = executor_agent.invoke({"messages": [HumanMessage(content=context)]})
        output = result["messages"][-1].content
        return {
            "past_steps": [(current_task, output)],
            "plan": state["plan"][1:],  # 出队当前已执行步骤
        }

    def replan_step(state: PlanExecuteState) -> dict:
        prompt = (
            f"总目标：{state['objective']}\n"
            f"已完成步骤及结果：{state['past_steps']}\n"
            f"当前剩余计划：{state['plan']}\n"
            "若信息已足以回答总目标，返回 FinalResponse；"
            "否则仅返回仍需执行的剩余 Plan（切勿重复已完成步骤）。"
        )
        act: ReplanAct = structured_replanner.invoke([HumanMessage(content=prompt)])
        if isinstance(act.action, FinalResponse):
            return {"response": act.action.answer}
        return {"plan": act.action.steps}

    def route_after_replan(state: PlanExecuteState) -> Literal["executor", "__end__"]:
        if state.get("response") or not state["plan"]:
            return END
        return "executor"

    builder = StateGraph(PlanExecuteState)
    builder.add_node("planner", plan_step)
    builder.add_node("executor", execute_step)
    builder.add_node("replanner", replan_step)

    builder.add_edge(START, "planner")
    builder.add_edge("planner", "executor")
    builder.add_edge("executor", "replanner")
    builder.add_conditional_edges("replanner", route_after_replan, ["executor", END])
    return builder.compile()
```

### 4.4 常见失败模式与变体

- **过重规划（Over-planning）**：对于简单问题强行经过 `planner -> executor -> replanner` 会造成数倍多余延迟。实践中常在入口前置轻量路由器，简单请求直连单步/ReAct，复杂任务才进入 Plan-and-Execute。
- **陈旧计划与重复执行**：`replanner` 若提示词约束不严，常把已完成步骤重新放回新 `plan`。除了在 Prompt 中强调外，还应在状态中维护明确的结果标识与硬性步数预算。
- **进阶变体 — ReWOO（Reasoning WithOut Observation）**：当子步骤依赖关系在规划期即可确定时，规划器一次性生成带占位符变量的 DAG（如 `#E1 = Search[...]`, `#E2 = Calc[#E1]`），无需每步回调 LLM 重规划，仅在全部工具并发执行完毕后由 Solver 节点汇总，大幅降低 LLM 调用次数。

------

## 五、其他常用编排模式

除上述三大核心模式外，LangGraph 在实际工程中还高频使用以下五类编排拓扑：

### 5.1 Reflection / Evaluator-Optimizer（反思与评估-优化闭环）

由 **Generator（生成者）** 与 **Evaluator/Critic（评估者）** 组成双节点迭代环路：评估者依据明确的 Rubric（或确定性单元测试/编译器/静态检查工具）给出打分与修改意见，未达阈值则回流生成者重写，直至通过或达到最大修订轮数。

{% mermaid %}
flowchart LR
    S(["START"]) --> G["generator (生成/修订草稿)"]
    G --> Ev["evaluator (规则校验 / Critic 打分)"]
    Ev -->|"未通过且轮次 < N (附反馈)"| G
    Ev -->|"通过或达轮次上限"| E(["END"])
{% endmermaid %}

{% note info %}
工程要点：纯 LLM 自我反思（让同一模型泛泛地“检查并改进”）容易产生无依据的自我推翻或无效改写。Reflection 模式只有在具备**外部客观信号**（如代码执行报错、SQL 语法校验、JSON Schema 断言、检索引用核验）或**独立评估标准**时，才会稳定带来正向收益。
{% endnote %}

### 5.2 Handoffs / Network（去中心化交接模式）

与 Supervisor 的中心化调度不同，**Handoffs** 模式允许每个专精 Agent 直接通过 `Command(goto="other_agent")` 将会话控制权**点对点移交**给最合适的同伴（例如客服场景中“导购 Agent → 售后退款 Agent → 人工坐席”），省去了每一步回传主管节点的额外 RTT 与 Token 开销。缺点是拓扑边数随节点增加呈 $O(N^2)$ 增长，缺乏全局监控者，仅适合角色数量少且转移关系直观的场景。

### 5.3 Orchestrator-Workers / Map-Reduce（`Send` 动态扇出）

当任务可被拆解为数量**仅在运行时才能确定**、且彼此独立的子任务（如并行调研 N 个主题、分章撰写报告、批量审查变更文件）时，利用 LangGraph 的 **`Send` 原语**实现动态并发 Map-Reduce：

```python
import operator
from typing import Annotated, TypedDict

from langgraph.graph import END, START, StateGraph
from langgraph.types import Send


class ReportState(TypedDict):
    topic: str
    sections: list[str]
    # 关键：并发写入必须绑定可交换/追加的 Reducer（如 operator.add）
    drafts: Annotated[list[str], operator.add]
    final_report: str


class SectionTask(TypedDict):
    section: str


def orchestrator(state: ReportState) -> dict:
    # 假设由 LLM 动态规划出任意数量的章节标题
    return {"sections": ["背景", "架构设计", "风险评估"]}


def fan_out_sections(state: ReportState) -> list[Send]:
    return [Send("write_section", {"section": s}) for s in state["sections"]]


def write_section(task: SectionTask) -> dict:
    return {"drafts": [f"## {task['section']}\n(章节内容...)"]}


def synthesize(state: ReportState) -> dict:
    return {"final_report": "\n\n".join(state["drafts"])}


builder = StateGraph(ReportState)
builder.add_node("orchestrator", orchestrator)
builder.add_node("write_section", write_section)
builder.add_node("synthesize", synthesize)

builder.add_edge(START, "orchestrator")
builder.add_conditional_edges("orchestrator", fan_out_sections, ["write_section"])
builder.add_edge("write_section", "synthesize")
builder.add_edge("synthesize", END)
graph = builder.compile()
```

### 5.4 Hierarchical Teams（层级化多智能体）

当单个 Supervisor 管辖的 Worker 数量过多导致路由准确率下降时，可将若干相关 Worker 及其专属局部 Supervisor **封装为子图（Subgraph）**，再由顶层 Supervisor 统一调度各团队子图。该模式利用了 LangGraph 中“编译后的图本身即是一个 Node”的可组合特性，天然实现**作用域隔离与层级抽象**。

### 5.5 Routing 与 Prompt Chaining（路由与确定性提示链）

- **Prompt Chaining**：纯 DAG 流水线（`A -> B -> C`），中间可插入确定性校验门（Gate），适合步骤固定、低延迟、高可控的文档提取、翻译校对与 ETL 任务。
- **Routing**：入口分类节点（LLM 或轻量分类器/规则）将请求分流至若干彼此独立的处理分支，每分支仅处理单一意图（如 SQL 查询 vs RAG 问答 vs 直接闲聊），避免将所有系统指令塞入同一条巨型 Prompt。

------

## 六、模式对比与架构选型指南

### 6.1 多维特征对比

| 编排模式 | 确定性 | 自主规划能力 | 并发潜力 | 延迟 / Token 开销 | 典型适用场景 | 核心风险 |
| :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **Chaining / Routing** | 高 | 无 | 低 | 极低 | 固定流程 ETL、客服意图分流 | 难以处理计划外异常 |
| **闭环 ReAct** | 中低 | 局部（单步） | 单轮并行工具 | 中 | 通用问答、轻量排障、少量工具调用 | 上下文膨胀、局部死循环 |
| **Reflection** | 中 | 局部（质检） | 低 | 中高（随轮次线性增长） | 代码生成+单测、报告审校、合规审查 | 无客观信号时产生无效改写 |
| **Map-Reduce (`Send`)** | 高 | 仅拆解阶段 | 极高（动态并行） | 吞吐优、总量按任务数线性 | 深度研究报告、批量文档分析 | Reducer 冲突、单分支失败拖累 |
| **Plan-and-Execute** | 中 | 强（全局） | 可结合 `Send` | 中高（支持大小模型分层） | 长程复杂分析、多阶段调研与工程任务 | 计划陈旧、简单问题过度规划 |
| **Supervisor** | 中 | 中强 | 较弱（中心串行） | 高（主管反复中转） | 跨领域异构工具协同（搜索+代码+文档） | 主管瓶颈、乒乓委派死循环 |
| **Handoffs** | 低中 | 中 | 弱 | 中（无主管中转） | 角色鲜明的连续对话（销售→售后） | 转移网复杂、难以全局追踪 |

### 6.2 选型决策路径

{% mermaid %}
flowchart TD
    Q1{"任务步骤能否在运行前确定?"}
    Q1 -- "是" --> A1["Prompt Chaining / Routing<br/>(若含动态数量子任务则用 Send Map-Reduce)"]
    Q1 -- "否" --> Q2{"是否有明确的质量校验或单测反馈?"}
    Q2 -- "是 (需反复打磨产出)" --> A2["Reflection / Evaluator-Optimizer"]
    Q2 -- "否" --> Q3{"单个智能体工具数量是否可控 (≤12)?"}
    Q3 -- "是" --> Q4{"是否属于长程多阶段任务?"}
    Q4 -- "否" --> A3["闭环 ReAct"]
    Q4 -- "是" --> A4["Plan-and-Execute<br/>(Planner 用强模型 + Executor 用轻模型)"]
    Q3 -- "否 (多领域异构工具)" --> Q5{"需要全局集中审计与汇总吗?"}
    Q5 -- "是" --> A5["Supervisor (节点过多时升级为 Hierarchical)"]
    Q5 -- "否 (角色间线性切换)" --> A6["Handoffs (去中心化交接)"]
{% endmermaid %}

------

## 七、生产级可靠性与工程约束

无论选择哪种编排模式，将其投入生产环境前都必须补齐以下工程防线：

1. **硬性预算与熔断边界**：同时配置框架级 `recursion_limit` 与业务级计数器（`max_steps`、`max_delegations`、`max_revisions`），并在超限时走**优雅降级分支**（输出已完成部分与未完成原因）而非直接抛出 500 错误。
2. **持久化检查点与人工确认（HITL）**：对于含副作用的写操作节点（发送邮件、执行付款、修改数据库），通过编译时挂载 `Checkpointer`（如 PostgresSaver）并在节点内部调用 `interrupt(...)` 暂停挂起，待人工审批通过后再以 `Command(resume=...)` 无损恢复执行。同时确保副作用工具本身具备**幂等性（Idempotency）**，防止节点重试导致重复提交。
3. **状态体积治理**：在 `ReAct` 与 `Supervisor` 的长会话中定期触发上下文裁剪、滑动窗口或摘要压缩节点；体积较大的中间产物（PDF 原文、大表 CSV、执行日志）应仅在状态中保存对象存储引用（URI/Handle），按需读取。
4. **轨迹级评估（Trajectory Evaluation）**：传统单轮文本打分无法评估编排质量。应对 Agent 图开展**轨迹评估**——分别验证路由准确率（是否派给正确 Worker）、工具调用序列合理性、平均超步数及终止条件达成率，并在版本变更时进行回归比对。
5. **可观测性（Tracing）**：为每个节点与子图赋予清晰的语义名称，结合链路追踪（如 LangSmith / OpenTelemetry）监控各节点耗时分位值、Token 消耗占比与重试/报错热力图，精准识别编排瓶颈。

------

## 八、总结

LangGraph 通过 `StateGraph`、Reducer、`Command` 与 `Send` 将复杂的 Agent 协作统一建模为可控的有状态循环图。**闭环 ReAct** 以极简结构解决局部自适应工具调用，**Supervisor** 通过中心化路由实现跨领域工具解耦与职责隔离，**Plan-and-Execute** 则以“全局规划 + 分层模型执行 + 动态重规划”攻克长程多阶段任务；辅以 Reflection、Handoffs、Map-Reduce 与层级化团队，工程团队可以按**确定性要求、任务视野、工具规模与延迟预算**自底向上渐进演化，而非盲目堆叠复杂的多智能体架构。