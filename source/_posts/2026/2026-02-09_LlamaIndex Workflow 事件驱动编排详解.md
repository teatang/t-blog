---
title: LlamaIndex Workflow 事件驱动编排详解
date: 2026-02-09 06:24:00
tags:
  - 2026
  - AI
  - LLM
categories:
  - AI
  - 开发框架
mathjax: true
---

> **LlamaIndex Workflow** 是基于 Python `asyncio` 与**强类型事件驱动架构（Event-Driven Architecture）**的异步编排引擎。它摒弃了传统链式框架中显式硬编码的边（Edge）配置，转而通过 `@step` 装饰器函数的**输入/输出类型注解**隐式定义执行拓扑，原生支持条件分支、循环重试、动态并发扇出/扇入、实时事件流、人机协同（HITL）与上下文持久化。

{% note info %}
包结构演进说明：Workflow 最初内置于 `llama_index.core.workflow` 中，现已拆分为独立的开源包 **`llama-index-workflows`**（顶级导入路径为 `workflows`），可完全脱离 LLM 或 RAG 依赖独立运行。新项目推荐直接使用 `workflows`（`pip install llama-index-workflows`）；旧版代码通过 `llama_index.core.workflow` 仍保持兼容重导出。另外，新版 `Context` 统一通过 `ctx.store`（`await ctx.store.set/get`）访问共享状态，替代了早期已废弃的 `ctx.set/get`。
{% endnote %}
------

## 一、为什么需要 Workflow？

在早期 LLM 应用框架中，开发者主要依赖线性 Chain 或声明式有向无环图（如 `QueryPipeline`，现已弃用）来编排步骤。一旦业务从“单向 RAG”演进至 **Agentic RAG** 或**多智能体协作**，传统 DAG 模型会迅速暴露三类结构性缺陷：

1. **难以表达循环与自修正**：DAG 从定义上禁止环路（Cycle），无法自然实现“召回不足 → 改写查询 → 重新检索”或 Agent 的 `Think–Act–Observe` 迭代闭环。
2. **动态分支与并发扇出僵化**：当并发子任务数量必须在运行时才能确定（例如依据用户问题动态拆解出 $N$ 个子查询）时，静态图 DSL 往往需要复杂的胶水节点与占位分支。
3. **代码可读性与调试成本失衡**：过度封装的链式操作符（如管道重载体）掩盖了原生 Python 的控制流与异常堆栈，导致断点调试与单元测试困难。

Workflow 的设计哲学是**“将编排回归为纯 Python 异步函数 + 事件订阅/发布”**：每个步骤只关心自己**消费什么事件**、**产出什么事件**，不需要知道上游是谁，也不需要硬编码下游路由。

------

## 二、核心概念与类型驱动路由机制

### 2.1 七个基础概念定义

- **`Workflow`（工作流容器）**：继承自 `workflows.Workflow` 的类，聚合一组 `@step` 方法，负责在运行前执行静态拓扑校验、管理全局超时（`timeout`）与驱动异步事件调度循环。
- **`Event`（强类型事件）**：继承自 `workflows.events.Event`（底层基于 Pydantic `BaseModel`）的数据载荷对象，是步骤之间传递数据的**唯一契约通道**，同时支持 JSON 序列化与校验。
- **`StartEvent` / `StopEvent`（生命周期边界事件）**：
  - `StartEvent`：触发工作流启动的入口事件；支持自定义子类以提供强类型入参；
  - `StopEvent`：标识工作流正常结束的出口事件，其 `result` 字段作为最终返回值交付调用方。
- **`@step`（异步执行步骤）**：挂载在 `Workflow` 方法上的装饰器，负责监听特定类型的事件并异步执行业务逻辑。每个步骤对应一个独立的异步任务队列与可配置的并发工作协程数（`num_workers`）。
- **`Context`（运行时上下文）**：贯穿单次工作流运行生命周期的共享句柄（参数名固定为 `ctx` 且需标注类型为 `Context`），提供四项核心能力：共享键值存储（`ctx.store`）、动态派发事件（`ctx.send_event`）、多事件聚合屏障（`ctx.collect_events`）与实时流输出（`ctx.write_event_to_stream`）。
- **`WorkflowHandler`（运行句柄）**：调用 `wf.run(...)` 时立即返回的 `asyncio.Future` 包装对象，既可 `await handler` 等待最终结果，也可通过 `handler.stream_events()` 消费实时中间事件，或通过 `handler.ctx` 外部注入事件。
- **Serializer（序列化器）**：用于将 `Context` 中的状态、事件队列与在途数据导出/还原（默认提供 `JsonSerializer` 与 `JsonPickleSerializer`），支撑断点续传与跨进程恢复。

### 2.2 内部事件调度架构

{% mermaid %}
flowchart TB
    Call["wf.run(start_event=...)"] --> Init["初始化 Context &<br/>各 Step 异步队列 (asyncio.Queue)"]
    Init --> Q_Start["投递 StartEvent"]

    subgraph Loop["Workflow 事件分发循环"]
        Broker["Event Dispatcher<br/>按事件具体类型匹配订阅 Step"]
        Q_Start --> Broker
        Broker --> Q1["Step A 队列<br/>(num_workers=N)"]
        Broker --> Q2["Step B 队列<br/>(num_workers=M)"]
        Q1 --> W1["异步执行 Step A"]
        Q2 --> W2["异步执行 Step B"]
        W1 -->|"return Event /<br/>ctx.send_event()"| Broker
        W2 -->|"return StopEvent"| Done["标记完成 &<br/>解析 WorkflowHandler"]
        W1 -.->|"ctx.write_event_to_stream()"| Stream["外部异步事件流<br/>handler.stream_events()"]
    end
{% endmermaid %}

### 2.3 类型注解路由与静态拓扑校验

Workflow 在 `run()` 之前（或首次校验时）会检查所有 `@step` 方法的签名，形成隐式路由表并执行静态检查：

1. **订阅关系推导**：参数中的事件类型注解决定消费关系。支持**联合类型（Union）**，例如 `ev: StartEvent | RetryEvent` 表示该步骤同时监听两类事件。
2. **产出关系推导**：返回值注解决定生产关系。
   - 返回联合类型 `-> DraftEvent | RejectEvent` 表示运行时按条件分支二选一；
   - 返回包含 `None`（如 `-> StopEvent | None` 或 `-> SubTaskEvent | None`）表示允许该步骤在某些分支**不直接通过 `return` 发出新事件**（常见于等待 `collect_events` 凑齐或改用 `ctx.send_event` 扇出）。
3. **常见静态校验失败场景**：
   - 存在某个事件被步骤消费，但**没有任何步骤的返回类型注解包含该事件**（即便你在代码里调用了 `ctx.send_event(MyEvent())`，也必须在对应步骤的返回注解中声明 `MyEvent`）；
   - 没有消费 `StartEvent`（或其子类）的入口步骤，或没有产出 `StopEvent` 的退出步骤；
   - 出现永远无法从 `StartEvent` 到达的“孤立步骤”。

{% note info %}
注意：若确实需要在运行时通过极动态的方式派发未静态声明的事件，可实例化时传入 `disable_validation=True` 跳过检查；但在生产代码中**强烈建议保持校验开启**，把拓扑接线错误提前暴露在启动阶段。
{% endnote %}

------

## 三、基础示例：强类型入参、步骤跳转与 `ctx.store`

以下最小示例展示现代 `llama-index-workflows` 的标准写法（强类型 `StartEvent` 子类、联合返回分支、共享状态 `ctx.store` 与显式超时控制）：

```python
import asyncio
from workflows import Context, Workflow, step
from workflows.events import Event, StartEvent, StopEvent


class ResearchStartEvent(StartEvent):
    query: str
    max_retries: int = 2


class DraftEvent(Event):
    query: str
    draft: str
    score: float


class RetryEvent(Event):
    query: str
    feedback: str


class ResearchWorkflow(Workflow):
    @step
    async def initialize(
        self, ctx: Context, ev: ResearchStartEvent
    ) -> DraftEvent:
        await ctx.store.set("max_retries", ev.max_retries)
        await ctx.store.set("attempts", 0)
        return DraftEvent(query=ev.query, draft="初稿内容", score=0.45)

    @step
    async def regenerate(self, ev: RetryEvent) -> DraftEvent:
        # 根据上一轮 feedback 修正检索或生成逻辑
        return DraftEvent(
            query=ev.query,
            draft=f"改进稿（已处理：{ev.feedback}）",
            score=0.88,
        )

    @step
    async def evaluate(
        self, ctx: Context, ev: DraftEvent
    ) -> StopEvent | RetryEvent:
        attempts = await ctx.store.get("attempts", default=0) + 1
        max_retries = await ctx.store.get("max_retries", default=2)
        await ctx.store.set("attempts", attempts)

        if ev.score >= 0.8 or attempts > max_retries:
            return StopEvent(
                result={"draft": ev.draft, "score": ev.score, "attempts": attempts}
            )
        return RetryEvent(query=ev.query, feedback="证据充分度低于阈值 0.8")


async def main() -> None:
    # 生产环境应显式设置合理的 timeout（秒），防止异常路径永久挂起
    wf = ResearchWorkflow(timeout=30.0, verbose=False)
    result = await wf.run(start_event=ResearchStartEvent(query="解读分布式事务 Saga 模式"))
    print(result)


if __name__ == "__main__":
    asyncio.run(main())
```

{% note info %}
细节提示：上述 `ev.draft` 质量评分若达到 `0.8` 则直接返回 `StopEvent`；若不足且未超上限则返回 `RetryEvent`，路由回 `regenerate` 形成闭环。注意 **`initialize` 与 `regenerate` 都产出 `DraftEvent`**，这体现了事件驱动“多生产者 → 单消费者”的天然解耦优势。
{% endnote %}

------

## 四、核心控制流模式

### 4.1 并行扇出与扇入聚合（Fan-out / Fan-in）

当需要在运行时并发执行多个独立子任务（例如同时检索向量库、BM25 与知识图谱，或并发总结多篇文档）并在全部完成后汇聚结果时，结合使用 **`ctx.send_event()`**、**`@step(num_workers=N)`** 与 **`ctx.collect_events()`**：

{% mermaid %}
flowchart LR
    S(["StartEvent"]) --> FO["fan_out<br/>循环调用 ctx.send_event()"]
    FO -->|"SubTaskEvent #1"| W["execute_subtask<br/>(num_workers=4 并发池)"]
    FO -->|"SubTaskEvent #2"| W
    FO -->|"SubTaskEvent #3"| W
    W -->|"SubTaskResultEvent"| FI["fan_in<br/>ctx.collect_events() 屏障"]
    FI -->|"未集齐 → return None"| Wait(["继续等待"])
    FI -->|"集齐 N 个"| E(["StopEvent"])
{% endmermaid %}

```python
import asyncio
from workflows import Context, Workflow, step
from workflows.events import Event, StartEvent, StopEvent


class SubTaskEvent(Event):
    source: str
    query: str


class SubTaskResultEvent(Event):
    source: str
    content: str


class ParallelSearchWorkflow(Workflow):
    @step
    async def fan_out(self, ctx: Context, ev: StartEvent) -> SubTaskEvent | None:
        sources = ["vector_db", "bm25_index", "graph_db"]
        # 必须在派发前记录期望总数，避免高速完成产生竞态
        await ctx.store.set("expected_count", len(sources))
        for src in sources:
            ctx.send_event(SubTaskEvent(source=src, query=ev.query))
        return None  # 事件已通过 send_event 派发，此处不再 return 新事件

    @step(num_workers=3)
    async def execute_subtask(self, ev: SubTaskEvent) -> SubTaskResultEvent:
        await asyncio.sleep(0.2)  # 模拟异步 I/O 调用
        return SubTaskResultEvent(source=ev.source, content=f"{ev.source} 命中片段")

    @step
    async def fan_in(
        self, ctx: Context, ev: SubTaskResultEvent
    ) -> StopEvent | None:
        expected = await ctx.store.get("expected_count")
        collected = ctx.collect_events(ev, [SubTaskResultEvent] * expected)
        if collected is None:
            return None  # 尚未收齐，静默等待剩余结果到达
        merged = {item.source: item.content for item in collected}
        return StopEvent(result=merged)
```

三个必须注意的并发细节：
1. **返回类型必须包含 `SubTaskEvent`**：`fan_out` 的签名写为 `-> SubTaskEvent | None`，否则静态校验无法识别 `SubTaskEvent` 的生产者。
2. **先写入计数、再派发事件**：必须在 `for` 循环 `send_event` 之前完成 `await ctx.store.set("expected_count", ...)`，防止极快完成的子任务在计数写入前就触发 `fan_in`。
3. **异常吞吐与死锁风险**：`ctx.collect_events(ev, [SubTaskResultEvent] * expected)` 会严格等待凑齐 `expected` 个事件。如果某个 `execute_subtask` 内部抛出未捕获异常（或被静默 `return None`），`fan_in` 将永远凑不齐并最终触发整个 Workflow 超时！**生产中务必在子任务内部捕获异常并返回带 `error` 字段的结果事件**。

### 4.2 `num_workers` 与并发背压控制

Workflow 的每个 `@step` 默认拥有独立的并发槽位限制（`num_workers`，通常默认值为 `4`）。这相当于内置了**步骤级信号量（Semaphore）**：

- 对外部 LLM API 或限速严格的工具调用步骤，可将 `num_workers` 调低（如 `num_workers=2`），在并发与 429 限流之间实现轻量背压；
- 对纯异步网络 I/O（如并发查多库），可按连接池容量适度调高；
- 注意 `num_workers` 仅控制**同一事件队列下的异步协程并发度**，不会绕过 Python GIL 加速 CPU 密集计算；重 CPU 任务应显式委托 `asyncio.to_thread()` 或进程池。

### 4.3 子工作流组合（Workflow Composition）

大型系统不应把数十个步骤堆砌在单一 `Workflow` 类中。可以将内聚的子流程（如“检索与重排”“文档解析与核验”）封装为独立的子 `Workflow`，在父步骤中直接 `await sub_wf.run(...)` 调用，或者通过依赖注入将子工作流挂载为父工作流的资源。这种组合方式既保持了局部路由图简洁清晰，也便于对子工作流单独编写单元测试。

------

## 五、流式输出、人机协同（HITL）与断点持久化

### 5.1 实时事件流（Streaming）

面向用户交互的 Agent 若等到 `await wf.run()` 全部结束才返回，首字延迟体验极差。Workflow 内置独立于路由之外的**旁路事件流通道**：

- 在任意步骤内调用 `ctx.write_event_to_stream(ProgressEvent(...))`（不会触发其他 `@step` 订阅，仅推向外部观察者）；
- 在调用侧通过 `handler.stream_events()` 异步迭代消费进度、工具调用状态或 LLM 增量 Token，最后再 `await handler` 获取终态结果。

```python
class ProgressEvent(Event):
    stage: str
    message: str


# 在步骤内部推送进度（不影响路由拓扑）
# ctx.write_event_to_stream(ProgressEvent(stage="retrieve", message="正在检索向量库..."))

async def consume_stream(wf: Workflow, query: str):
    handler = wf.run(query=query)
    async for event in handler.stream_events():
        if isinstance(event, ProgressEvent):
            print(f"[{event.stage}] {event.message}")
    final_result = await handler
    return final_result
```

### 5.2 人机协同（Human-in-the-Loop, HITL）

针对高危写操作（如发布变更、删除记录、资金划拨）或需要人工补充澄清的场景，Workflow 提供内置事件基类 **`InputRequiredEvent`** 与 **`HumanResponseEvent`**。工程上有两种实现模式：

1. **同进程挂起等待（`ctx.wait_for_event`）**：适用于 CLI、WebSocket 或长连接会话。步骤调用 `await ctx.wait_for_event(HumanResponseEvent, waiter_id=..., waiter_event=InputRequiredEvent(...))`，此时 `InputRequiredEvent` 自动输出到 `stream_events()`；外部收集到人类输入后调用 `handler.ctx.send_event(HumanResponseEvent(response=...))` 即可唤醒该步骤继续执行。
2. **无状态跨请求恢复（事件解耦 + `Context` 持久化）**：适用于标准 HTTP Web 服务。当审批耗时可能长达数分钟甚至数天时，不应让协程一直驻留在内存中：
   - 流程产出 `InputRequiredEvent` 后，通过 `StopEvent` 或流事件通知前端并序列化保存 `ctx.to_dict()`；
   - 人类审批完成后，新的 HTTP Worker 反序列化还原 `Context`，向其注入 `HumanResponseEvent` 并继续运行。

```python
from workflows import Context, Workflow, step
from workflows.events import HumanResponseEvent, InputRequiredEvent, StartEvent, StopEvent


class DeployApprovalWorkflow(Workflow):
    @step
    async def request_approval(self, ctx: Context, ev: StartEvent) -> StopEvent:
        resp = await ctx.wait_for_event(
            HumanResponseEvent,
            waiter_id="prod_deploy_gate",
            waiter_event=InputRequiredEvent(
                prefix=f"即将执行变更「{ev.action}」，确认请回复 yes: "
            ),
            timeout=120,
        )
        approved = resp.response.strip().lower() == "yes"
        return StopEvent(result={"action": ev.action, "approved": approved})
```

### 5.3 上下文序列化与断点续传

在长任务容错或无状态服务部署中，可通过 `JsonSerializer` 将 `Context` 状态持久化至 Redis / PostgreSQL：

```python
from workflows import Context
from workflows.context import JsonSerializer

serializer = JsonSerializer()

# 1. 保存运行中或暂停的上下文快照
# 注意：ctx.store 中存放的值必须可被所选序列化器编码
snapshot: dict = handler.ctx.to_dict(serializer=serializer)

# 2. 在新进程 / 新请求中还原上下文并继续驱动
restored_ctx = Context.from_dict(wf, snapshot, serializer=serializer)
resumed_handler = wf.run(ctx=restored_ctx)
result = await resumed_handler
```

{% note info %}
避坑提示：切勿将数据库连接池、打开的文件句柄、锁对象或不可序列化的 LLM 客户端实例存入 `ctx.store`。这些**基础设施依赖**应作为 `Workflow.__init__` 成员或资源注入，**`ctx.store` 只保存纯业务状态数据**。
{% endnote %}

------

## 六、Workflow 与 LangGraph `StateGraph` 架构对比

两者都是目前生产级 Agent 编排的主流选择，但在心智模型与取舍边界上有明显差异：

| 对比维度 | LlamaIndex Workflow | LangGraph `StateGraph` |
| :--- | :--- | :--- |
| **核心抽象** | 异步事件驱动（`@step` + 强类型 `Event`） | 显式有向图 + 集中式共享状态（Node + Edge + State） |
| **路由声明方式** | **隐式**：由函数参数/返回类型注解推导 | **显式**：通过 `add_edge` / `add_conditional_edges` 注册 |
| **状态流转模型** | 事件载荷点对点传递 + 可选 `ctx.store` 键值存储 | 集中式 `TypedDict`/Pydantic State + 字段级 Reducer 归并 |
| **动态扇出/扇入** | `ctx.send_event` + `ctx.collect_events` | `Send` 原语 + State 列表 Reducer 自动汇聚 |
| **执行语义** | 完全异步的事件队列（支持 `num_workers` 并发槽） | 类 Pregel 的超步（Superstep）同步屏障推进 |
| **持久化与时间旅行** | 提供 `Context.to_dict/from_dict` 快照持久化 | 原生强内置 Checkpointer，天然支持按步回放与分支 Fork |
| **典型优势场景** | 异步 I/O 密集型 Agentic RAG、流式事件交互、轻量独立编排 | 强审计状态机、多 Agent 复杂协作、需按步回放与跨线程恢复的系统 |

------

## 七、生产环境常见陷阱与工程建议

1. **未防范无限循环与预算失控**：Workflow 天然支持循环，若仅依赖 LLM 的打分结果决定是否重试，极易陷入 `Think → Retry → Think` 死循环直至触发 `WorkflowTimeoutError`。**必须在 `ctx.store` 中维护确定性的 `attempts` 计数器，并在达到上限时强制优雅降级返回 `StopEvent`**。
2. **忽视默认超时（`timeout`）**：Workflow 默认启用有限超时时间。对于需要调用慢模型、批量处理文档或等待人类输入的流程，必须根据业务 SLA 显式设置 `timeout`（或配合外部任务队列与状态持久化拆分执行）。
3. **`collect_events` 的类型列表与计数不匹配**：使用 `[MyEvent] * n` 时，若动态发送数量为 `0`，应直接跳过扇入步骤提前返回 `StopEvent`；否则流程会因等待 `0` 个永不抵达的事件或逻辑分支错位而挂起。此外，同一 `Workflow` 实例内若有多个并发扇入需要区分批次，应确保事件携带 `batch_id` 或在独立 run 中执行。
4. **把 `return None` 误用为“静默结束”**：在普通步骤中若忘了 `return`（Python 默认返回 `None`），Workflow 不会报错，而是导致事件链默默中断，最终表现为难以定位的超时。**编写每个步骤时务必显式标注返回类型，并启用静态类型检查（`mypy` / `pyright`）**。
5. **缺少可观测性与链路追踪**：异步并发事件并发交织后，仅靠 `print` 日志无法还原因果树。建议生产环境接入 OpenTelemetry / Arize Phoenix / Langfuse 等支持 LlamaIndex Span 的追踪后端，记录每个步骤的触发事件、耗时、重试次数与异常堆栈。

------

## 八、总结

LlamaIndex Workflow 的核心价值在于用 **Python 原生异步函数 + Pydantic 强类型事件 + 隐式类型路由**，取代了繁琐的静态图胶水代码，让分支、循环、并发扇出/扇入、实时流式反馈与 HITL 都能在简洁、可校验、可组合的模型下落地。在工程实践中，坚持**开启静态拓扑校验**、**仅将纯数据放入 `ctx.store`**、**为所有循环设置确定性重试上限**、**为扇出子任务包裹异常结果事件**，即可将 Workflow 稳妥地应用于高并发生产级 RAG 与智能体系统。