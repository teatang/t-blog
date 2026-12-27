---
title: LangGraph 库核心组件与调用方法详解
date: 2025-11-15 06:24:00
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

> **LangGraph** 是一个基于**有状态图计算模型（Stateful Graph Computation）**的 LLM 应用编排框架，用于构建支持**循环执行（Cycles）**、**持久化状态（Persistence）**、**细粒度控制流**以及**多智能体协作（Multi-Agent）**的复杂工作流。其底层执行引擎借鉴了 Google Pregel 的 **BSP（Bulk Synchronous Parallel，整体同步并行）** 模型，允许开发者在“确定性工程流程”与“模型自主决策”之间实现精确权衡。

{% note info %}
核心思想：将智能体（Agent）建模为**可持久化、可中断、可回溯的图状态机**——节点负责执行计算并产出状态增量，边负责决定控制流向，状态通过归约函数在超步（Superstep）边界上原子更新。
{% endnote %}
------

## 一、为什么需要 LangGraph？

在早期的 LLM 应用开发中，主流编排范式是**有向无环图（DAG）**或线性链（Chain，如 LCEL）。这类范式适用于“输入 $\rightarrow$ 检索 $\rightarrow$ 提示词组装 $\rightarrow$ 模型生成”等单向流水线任务，但在构建生产级 Agent 时面临以下结构性限制：

1. **缺乏原生循环控制**：Agent 的典型范式（如 ReAct、Reflexion、Plan-and-Execute）本质上是“思考 $\rightarrow$ 工具调用 $\rightarrow$ 观察 $\rightarrow$ 再思考”的反馈闭环。DAG 无法原生表达状态驱动的条件回边与终止判定。
2. **状态管理脆弱**：长流程任务需要跨多轮迭代维护上下文、工具调用结果、中间产物及重试计数；线性链往往只能通过不断拼接 prompt 或隐式闭包传递数据，难以追踪状态演进。
3. **缺少执行级持久化与恢复能力**：当工作流在外部 API 调用失败、进程重启或需要等待人工审批时，纯内存驱动的链条无法从断点处精确恢复。
4. **可观测性与控制粒度不足**：高封装度的自主 Agent 黑盒（如早期 `AgentExecutor`）难以插入确定性护栏、参数校验或针对特定步骤的独立重试策略。

下表对比了三种常见编排方式的特征：

| 维度 | 线性链 / DAG（如 LCEL） | 黑盒 Agent Executor | LangGraph |
| :--- | :--- | :--- | :--- |
| 图拓扑结构 | 仅支持无环图（DAG） | 固定循环模板 | 任意有向图（支持环与动态分发） |
| 状态管理 | 隐式数据流传递 | 内部 Scratchpad 维护 | 显式 Schema + 通道归约（Reducer） |
| 持久化与恢复 | 需自行外挂实现 | 支持有限（仅消息历史） | 原生 Checkpoint 机制与时间旅行 |
| 人机协同（HITL） | 难以中途挂起恢复 | 侵入式回调实现 | 原生 `interrupt` / 恢复语义 |
| 确定性与灵活性 | 确定性高、灵活性低 | 自主性高、可控性低 | 支持混合编排，可控性高 |

------

## 二、LangGraph 的形式化模型与核心概念

### 2.1 形式化定义

从计算机科学角度，一个 LangGraph 应用可以形式化为一个带归约算子的有状态有向图：

$$G = (V, E, S, \delta, \mathcal{R})$$

其中：
- $V$ 为**节点集合**（包含虚拟起始节点 `START` 与终止节点 `END`）；
- $E \subseteq V \times V$ 为**边集合**，涵盖静态边与依赖状态的条件转移边；
- $S = \prod_{i=1}^{m} C_i$ 为**状态空间**，由若干命名的**通道（Channel）** $C_i$ 组成；
- $\delta: V \times S \rightarrow \mathcal{P}(\Delta S \times V)$ 为**转移函数**，表示节点基于当前状态产生状态增量 $\Delta S$（以及可选的动态目标节点）；
- $\mathcal{R} = \{r_1, r_2, \dots, r_m\}$ 为各通道对应的**归约函数（Reducer）**集合。

在第 $t$ 个离散执行周期（即**超步，Superstep**）中，设当前激活节点集合为 $A_t \subseteq V$。节点 $v \in A_t$ 基于超步开始时的状态快照 $s_t$ 并行计算，输出针对通道 $i$ 的更新值 $\Delta s_{t,v}^{(i)}$。系统在超步结束时通过归约函数统一提交：

$$s_{t+1}^{(i)} = r_i\Big(s_t^{(i)},\; \big\\{\Delta s_{t,v}^{(i)} \mid v \in A_t\big\\}\Big)$$

### 2.2 核心概念定义

- **State（状态）**：贯穿图执行全生命周期的共享数据结构，通常通过 Python 的 `TypedDict`、`dataclass` 或 Pydantic `BaseModel` 定义。每个字段在底层映射为一个独立的 Channel。
- **Reducer（归约函数）**：定义当节点（尤其是同一超步内的并行节点）向同一通道写入更新时，新值如何与旧值合并。若未显式指定 Reducer，默认行为为**覆盖（Last-Value-Wins）**。
- **Node（节点）**：封装具体计算逻辑的可调用单元（同步/异步函数或 Runnable）。节点接收当前状态，并返回**局部状态更新字典**（Partial Update），而非必须返回完整状态。
- **Edge（边）**：定义节点间的执行顺序与控制流转移，包括：
  - **普通边（Normal Edge）**：无条件路由，如 `A -> B`。
  - **条件边（Conditional Edge）**：通过路由函数读取当前状态并动态返回下一跳节点名称（或节点列表）。
  - **虚拟节点 `START` / `END`**：分别标识图的执行入口与终止出口。
- **Checkpointer（检查点保存器）**：持久化引擎的抽象接口（`BaseCheckpointSaver`）。它在每个超步边界将完整状态快照、待执行任务队列与元数据写入存储介质，并以 `thread_id` 作为会话隔离键。

### 2.3 Superstep 执行模型（Pregel / BSP）

LangGraph 底层编译后的 `CompiledStateGraph` 本质上是一个 **Pregel 运行时**，以严格的**超步（Superstep）**循环驱动图执行。每个超步包含三个原子阶段：

{% mermaid %}
flowchart LR
    subgraph Superstep["单个超步 (Superstep t)"]
        direction LR
        P["1. Plan<br/>依据触发通道确定<br/>激活节点集合 A_t"] --> E["2. Execution<br/>并行执行 A_t 内节点<br/>写操作隔离缓冲"]
        E --> U["3. Update<br/>应用 Reducer 合并增量<br/>原子提交并写入 Checkpoint"]
    end
    S["状态快照 s_t"] --> P
    U --> N{"存在后续<br/>激活节点?"}
    N -- "是 (t = t + 1)" --> P
    N -- "否 / 达到 END" --> Done((结束))
    N -- "超出 recursion_limit" --> Err["抛出 GraphRecursionError"]
{% endmermaid %}

这一执行模型带来三个关键工程保证：
1. **快照隔离**：同一超步内并行执行的节点看到的均是 $s_t$ 的一致视图，彼此的中间写入互不可见，避免竞态条件。
2. **原子提交与故障语义**：只有当超步内所有节点成功完成后，增量才会提交至 $s_{t+1}$ 并落盘为 Checkpoint；若某节点失败，可从上一已提交的 Checkpoint 精确重试。
3. **死循环保护**：运行时通过 `recursion_limit`（默认为 25）限制最大超步数，超出阈值时主动抛出 `GraphRecursionError`。

------

## 三、基础工作流实现：从定义到编译

下面以一个典型的带工具调用闭环的 **ReAct 风格工作流**为例，展示 `StateGraph` 的标准构建流程。其图拓扑如下：

{% mermaid %}
flowchart TD
    START((START)) --> agent["agent<br/>(调用 LLM 生成响应)"]
    agent --> router{"should_continue<br/>(检查 tool_calls)"}
    router -- "包含工具调用" --> tools["tools<br/>(执行外部工具)"]
    router -- "无工具调用" --> END((END))
    tools --> agent
{% endmermaid %}

```python
from typing import Annotated, Literal
from typing_extensions import TypedDict

from langchain_core.messages import AIMessage, BaseMessage, HumanMessage, ToolMessage
from langgraph.graph import END, START, StateGraph
from langgraph.graph.message import add_messages


# 1. 定义状态 Schema：messages 字段使用 add_messages Reducer
class AgentState(TypedDict):
    messages: Annotated[list[BaseMessage], add_messages]
    step_count: int


# 2. 定义节点函数：返回局部状态增量
def agent_node(state: AgentState) -> dict:
    last_msg = state["messages"][-1]
    # 模拟模型决策：首次收到用户输入时发起工具调用，收到工具结果后生成最终答复
    if isinstance(last_msg, HumanMessage):
        response = AIMessage(
            content="",
            tool_calls=[{"id": "call_1", "name": "query_weather", "args": {"city": "Beijing"}}],
        )
    else:
        response = AIMessage(content=f"已根据工具结果整理回答：{last_msg.content}")

    return {
        "messages": [response],
        "step_count": state.get("step_count", 0) + 1,
    }


def tool_node(state: AgentState) -> dict:
    last_msg = state["messages"][-1]
    results = []
    for call in last_msg.tool_calls:
        results.append(
            ToolMessage(
                content=f"{call['args']['city']} 晴，26°C",
                tool_call_id=call["id"],
            )
        )
    return {"messages": results}


# 3. 定义条件路由函数
def should_continue(state: AgentState) -> Literal["tools", "__end__"]:
    last_msg = state["messages"][-1]
    if isinstance(last_msg, AIMessage) and last_msg.tool_calls:
        return "tools"
    return END


# 4. 组装并编译图
builder = StateGraph(AgentState)
builder.add_node("agent", agent_node)
builder.add_node("tools", tool_node)

builder.add_edge(START, "agent")
builder.add_conditional_edges("agent", should_continue, {"tools": "tools", END: END})
builder.add_edge("tools", "agent")

graph = builder.compile()

# 5. 执行
final_state = graph.invoke({"messages": [HumanMessage(content="北京今天天气如何？")], "step_count": 0})
print(final_state["messages"][-1].content)
```

{% note info %}
关于 `add_messages` 的语义：它并非简单的列表追加（`operator.add`），而是基于消息 `id` 进行**幂等合并**——若新消息的 `id` 已存在于状态中，则原地更新该消息；若传入 `RemoveMessage(id=...)`，则从状态中删除对应消息；否则追加到末尾。这在节点重试与消息编辑场景下至关重要。
{% endnote %}

------

## 四、高级控制流：动态路由与并行分发

### 4.1 使用 `Command` 统一状态更新与路由

在标准模式中，状态更新由节点完成，路由决策由紧随其后的条件边完成。当节点自身已经完成了决策逻辑（例如分类、鉴权或子智能体移交）时，将二者拆分为节点 + 条件边会造成状态冗余与代码割裂。

`Command` 原语允许节点**在一次返回中同时声明状态更新与下一跳目标**，甚至可以通过 `graph=Command.PARENT` 从子图直接向父图发送更新并跳转：

```python
from typing import Literal
from langgraph.types import Command


def triage_node(state: AgentState) -> Command[Literal["billing", "tech_support"]]:
    query = state["messages"][-1].content
    if "账单" in query or "发票" in query:
        return Command(
            update={"step_count": state["step_count"] + 1},
            goto="billing",
        )
    return Command(
        update={"step_count": state["step_count"] + 1},
        goto="tech_support",
    )
```

{% note info %}
工程提示：使用 `Command` 时，务必为节点函数标注 `Command[Literal["node_a", "node_b"]]` 返回类型。LangGraph 会解析该类型注解以静态还原图拓扑，从而确保可视化渲染与拓扑校验正常工作。
{% endnote %}

### 4.2 使用 `Send` 实现动态 Map-Reduce

条件边通常从静态定义的分支中选择目标，但在 **Map-Reduce** 场景中（例如对未知数量的子主题并行调研再汇总），目标节点的调用次数与各自输入在编译期是未知的。`Send` API 支持在运行时**按需扇出（Fan-out）**任意数量的并行节点实例，每个实例可携带独立的局部状态。

{% mermaid %}
flowchart TD
    START((START)) --> planner["planner<br/>拆解任务列表"]
    planner -- "Send('worker', {topic: t1})" --> w1["worker (t1)"]
    planner -- "Send('worker', {topic: t2})" --> w2["worker (t2)"]
    planner -- "Send('worker', {topic: tN})" --> wN["worker (tN)"]
    w1 --> reducer["synthesizer<br/>汇总结果"]
    w2 --> reducer
    wN --> reducer
    reducer --> END((END))
{% endmermaid %}

```python
import operator
from typing import Annotated
from typing_extensions import TypedDict
from langgraph.graph import END, START, StateGraph
from langgraph.types import Send


class OverallState(TypedDict):
    topics: list[str]
    # 使用 operator.add 归约多个并行 worker 的输出
    summaries: Annotated[list[str], operator.add]
    final_report: str


class WorkerState(TypedDict):
    topic: str


def map_topics(state: OverallState) -> list[Send]:
    return [Send("worker", {"topic": t}) for t in state["topics"]]


def worker_node(state: WorkerState) -> dict:
    return {"summaries": [f"关于「{state['topic']}」的调研摘要"]}


def synthesizer_node(state: OverallState) -> dict:
    return {"final_report": "\n".join(state["summaries"])}


builder = StateGraph(OverallState)
builder.add_node("worker", worker_node)
builder.add_node("synthesizer", synthesizer_node)

builder.add_conditional_edges(START, map_topics, ["worker"])
builder.add_edge("worker", "synthesizer")
builder.add_edge("synthesizer", END)

map_reduce_graph = builder.compile()
```

在该模式中，若 `map_topics` 返回 $N$ 个 `Send` 对象，则这 $N$ 个 `worker` 实例将在**同一个超步**内并发执行，其返回列表经 `operator.add` 原子合并后，在下一超步统一进入 `synthesizer`。

------

## 五、持久化、记忆体系与人机协同

### 5.1 Checkpointer 与短时记忆

编译图时传入 Checkpointer 即可启用线程级持久化：

- **开发与测试**：`MemorySaver`（内存存储，进程退出后丢失）。
- **生产环境**：`SqliteSaver`、`PostgresSaver` 等外部数据库实现（需单独安装对应集成包）。

每次调用通过 `config = {"configurable": {"thread_id": "..."}}` 指定线程标识。同一 `thread_id` 下的连续调用会自动加载最新 Checkpoint 并在此基础上延续状态，构成**线程级短时记忆**。

### 5.2 Store 与跨线程长时记忆

Checkpointer 严格按 `thread_id` 隔离，无法在用户的不同会话间共享信息。LangGraph 提供了正交的 **Store** 接口（`BaseStore`），用于实现跨线程的**长时记忆**（如用户偏好、事实档案、语义向量索引）：

| 对比维度 | Checkpointer（短时记忆） | Store（长时记忆） |
| :--- | :--- | :--- |
| 作用域 | 单一线程（`thread_id`） | 跨线程共享，通过 Namespace（如 `("users", user_id)`）组织 |
| 数据结构 | 图执行状态快照与历史链 | 键值文档（可选支持向量语义检索） |
| 生命周期 | 随单次会话/任务演进 | 长期保存，供所有后续会话读写 |
| 典型用途 | 多轮对话上下文、断点恢复、时间旅行 | 用户画像、跨会话经验积累、知识偏好 |

### 5.3 Time Travel（时间旅行与状态分叉）

由于每个超步的 Checkpoint 均以不可变链式结构存储（包含唯一的 `checkpoint_id` 与父指针），开发者可以：

1. **回溯历史**：调用 `graph.get_state_history(config)` 枚举指定线程的完整状态快照序列；
2. **重放（Replay）**：携带历史 `checkpoint_id` 调用 `graph.invoke(None, config)`，从该历史快照重新执行后续路径；
3. **分叉（Fork）**：调用 `graph.update_state(past_config, values=...)` 在历史节点上修改状态，系统将创建新的分支 Checkpoint 而非覆写历史，便于调试与反事实推演。

### 5.4 Human-in-the-Loop（HITL）与中断恢复

在涉及资金交易、生产变更或高风险工具调用时，工作流必须在执行关键动作前挂起等待人工介入。LangGraph 提供 `interrupt()` 函数实现**动态中断**：

{% mermaid %}
sequenceDiagram
    participant C as 调用方 (Client)
    participant G as CompiledGraph
    participant CP as Checkpointer

    C->>G: invoke(input, thread_id="tx-001")
    G->>G: 执行前置节点，进入审批节点
    G->>G: 触发 interrupt(payload)
    G->>CP: 持久化当前快照与挂起状态
    G-->>C: 返回中断载荷 (__interrupt__)
    Note over C: 人工审核并决定批准或拒绝
    C->>G: invoke(Command(resume={"approved": True}), thread_id="tx-001")
    G->>CP: 加载挂起 Checkpoint
    G->>G: 从节点开头重放，interrupt() 返回 resume 值
    G->>G: 执行后续分支直至 END
    G-->>C: 返回最终状态
{% endmermaid %}

```python
from langgraph.checkpoint.memory import MemorySaver
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command, interrupt


class TxState(TypedDict):
    amount: float
    status: str


def approval_node(state: TxState) -> dict:
    # 挂起执行，并将审批载荷暴露给外部调用方
    decision = interrupt({
        "question": f"是否批准金额为 {state['amount']} 的转账请求？",
        "amount": state["amount"],
    })
    if decision.get("approved"):
        return {"status": "approved"}
    return {"status": "rejected"}


builder = StateGraph(TxState)
builder.add_node("approval", approval_node)
builder.add_edge(START, "approval")
builder.add_edge("approval", END)

tx_graph = builder.compile(checkpointer=MemorySaver())
config = {"configurable": {"thread_id": "tx-001"}}

# 首次执行：在 interrupt() 处暂停
paused = tx_graph.invoke({"amount": 50000.0, "status": "pending"}, config=config)
print(paused["__interrupt__"])

# 人工审批后恢复执行
resumed = tx_graph.invoke(Command(resume={"approved": True}), config=config)
print(resumed["status"])  # approved
```

{% note info %}
关键语义约束：**恢复执行时，包含 `interrupt()` 的节点会从函数开头重新执行**，直到再次命中该 `interrupt()` 调用并直接返回外部传入的 `resume` 值。因此，**不要在 `interrupt()` 之前放置非幂等的副作用操作**（如扣款、发邮件、写入非幂等数据库记录）；若必须有前置副作用，应将其拆分至独立的前序节点中。
{% endnote %}

------

## 六、子图与多智能体架构模式

当单个图变得过于庞大时，可以将编译后的子图（Subgraph）作为父图的一个普通节点进行组合。根据状态 Schema 的耦合度，子图集成分为两种方式：

- **共享 Schema**：子图与父图拥有相同名称的通道（如共同的 `messages`），直接调用 `parent.add_node("sub", compiled_subgraph)` 即可自动透传状态。
- **独立 Schema（状态映射）**：父子图 Schema 完全隔离，在父图的一个包装节点函数内部将父状态转换为子图输入，执行 `compiled_subgraph.invoke(...)` 后再将结果映射回父状态。这种方式在团队协作开发大型多智能体系统时更利于解耦。

在拓扑层面，LangGraph 支持灵活构建主流的多智能体协作模式：

{% mermaid %}
flowchart LR
    subgraph Supervisor模式["Supervisor（主管调度）"]
        direction TB
        Sup["Supervisor"] --> A1["Agent A"]
        Sup --> A2["Agent B"]
        A1 --> Sup
        A2 --> Sup
    end

    subgraph Handoff模式["Swarm / Handoff（去中心移交）"]
        direction TB
        H1["Agent X"] -- "Command(goto='Y')" --> H2["Agent Y"]
        H2 -- "Command(goto='Z')" --> H3["Agent Z"]
        H3 -- "Command(goto='X')" --> H1
    end
{% endmermaid %}

- **Supervisor 模式**：中心调度节点负责理解全局目标、分发子任务并审查汇总结果。优点是控制流清晰、便于全局约束与成本审计；缺点是所有交互均经由主管节点，可能增加延迟与 Token 开销。
- **Swarm / Handoff 模式**：各专业智能体彼此对等，通过 `Command(goto=...)` 直接将控制权与上下文移交给更适合的同伴。优点是交互延迟低、扩展灵活；缺点是需防范智能体之间出现无意义的相互移交震荡（必须配合状态计数与 `recursion_limit` 控制）。

------

## 七、流式输出、可观测性与生产工程实践

### 7.1 流式输出模式（Streaming Modes）

在交互式 LLM 应用中，通常需要向用户实时推送中间进展而非等待整张图执行完毕。`graph.stream()` / `graph.astream()` 支持多种粒度的流式模式（可传入列表同时订阅多种）：

| 模式（`stream_mode`） | 输出内容 | 适用场景 |
| :--- | :--- | :--- |
| `values` | 每个超步完成后的**完整状态快照** | 调试与需要全局视图的前端状态同步 |
| `updates` | 每个节点执行后产出的**局部状态增量** | 高效监听特定节点进展、减少网络负载 |
| `messages` | 节点内部 LLM 生成的**逐 Token 流**及所属节点元数据 | 对话界面打字机效果 |
| `custom` | 节点内通过 `StreamWriter` 主动推送的自定义载荷 | 展示工具内部执行进度、业务提示 |
| `debug` | 最细粒度的执行追踪事件（任务起止、快照、错误） | 深度排障与监控采集 |

### 7.2 生产环境关键考量

1. **节点幂等性与重试策略**：为易受网络抖动影响的外部调用节点配置 `RetryPolicy`（如指数退避重试）。由于节点在重试或 `interrupt` 恢复时可能被多次调用，涉及写外部系统的操作必须具备幂等键（Idempotency Key）。
2. **State Schema 精简与演进**：Checkpointer 会按超步持久化状态快照。切勿将大型二进制对象、不可序列化的数据库连接或冗余原始网页直接塞入 State，应仅存放对象引用（URI / ID）。对线上存量 Schema 进行变更时，须保持字段向后兼容（例如新增字段赋予默认值，避免直接删除已被历史 Checkpoint 引用的字段）。
3. **显式边界与防失控**：所有含循环的图均需设计显式的终止条件（如 `retry_count >= max_retries`），并在调用时根据任务复杂度显式设置合理的 `recursion_limit`。
4. **超时与并发控制**：在生产部署中使用异步接口（`ainvoke` / `astream`）并配合外层超时控制；在使用 `Send` 进行大规模扇出时，应控制单批并发度以免触发下游 LLM API 的速率限制（429）。
5. **可观测性集成**：LangGraph 与 LangSmith、OpenTelemetry 等追踪体系天然兼容，在生产环境中应记录每个超步的耗时、Token 消耗、路由分支分布及异常率，便于评估与回归测试。

------

## 八、总结

LangGraph 将传统分布式图计算（Pregel / BSP）引入 LLM 应用编排领域，通过**显式 State Schema、Channel Reducer、Superstep 原子提交、Checkpointer 持久化及原生中断恢复**，解决了线性 DAG 在复杂 Agent 场景下面临的表达力与工程可靠性瓶颈。在实际架构选型中，若业务仅为固定步骤的单向推理流水线，简单的函数组合或 DAG 已足够；而一旦涉及**多轮反馈循环、动态任务分发、人工审批介入、长周期状态恢复或多智能体协作**，LangGraph 则提供了一套严谨且贴近生产工程需求的底层抽象。