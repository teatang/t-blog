---
title: Starlette 详解：ASGI 内核、中间件洋葱栈、路由系统与高性能异步实践
date: 2026-05-23 06:24:00
tags:
  - 2026
  - Web
  - Python
categories:
  - Python
  - 库
---

> **Starlette** 是一个轻量级、零强依赖的 Python **ASGI（Asynchronous Server Gateway Interface）框架与工具包**，也是 FastAPI、Gradio 等众多现代 Python Web 框架的底层引擎。它遵循极简的模块化设计：既可以作为独立的微型高性能异步 Web 框架直接构建服务，也可以拆解出其中的路由、中间件、WebSocket、`TestClient` 或流式响应组件嵌入任意 ASGI 应用。

{% note info %}
定位与边界：与 FastAPI 不同，Starlette **不内置** Pydantic 数据校验、参数自动类型转换、依赖注入（DI）容器或基于类型注解的 OpenAPI 文档生成；与之相对，它专注于以极小的运行时开销完整实现 **ASGI 3.0 协议抽象**、**请求/响应生命周期**、**可组合中间件洋葱模型**、**WebSocket 通信** 与 **高吞吐流式处理**。
{% endnote %}

------

## 一、关键概念定义

* **ASGI 3.0（Asynchronous Server Gateway Interface）**：Python 异步 Web 服务器（Uvicorn、Hypercorn、Granian 等）与应用程序之间的标准契约，核心可调用对象签名为：
  `async def app(scope: Scope, receive: Receive, send: Send) -> None`。
  * `scope`：连接级元数据字典，描述协议类型（`http` / `websocket` / `lifespan`）、路径、方法、请求头与客户端地址；
  * `receive`：异步可调用对象，按需拉取客户端发来的事件消息（如 `http.request`、`websocket.receive`、`lifespan.startup`）；
  * `send`：异步可调用对象，向服务器发送事件消息（如 `http.response.start`、`http.response.body`、`websocket.send`）。
* **ASGIApp**：满足上述 `(scope, receive, send)` 三参异步签名的任意可调用对象。在 Starlette 中，`Starlette` 实例、`Router`、`Mount` 子应用、每个中间件实例甚至 `StaticFiles` 本身都是标准的 `ASGIApp`。
* **Middleware Stack（中间件栈）**：以函数组合（洋葱模型）形式包裹在核心 `Router` 外层的 `ASGIApp` 链。它可在请求进入路由前拦截校验、修改 `scope`，也可在响应发出前改写状态码与响应头。
* **Lifespan Protocol（生命周期协议）**：ASGI 定义的特殊 `scope["type"] == "lifespan"` 通道，用于在服务接收流量前完成连接池初始化、预热缓存，以及在优雅停机时释放外部资源。
* **Route / WebSocketRoute / Mount / Host**：Starlette 的四类核心路由规则，分别匹配 HTTP 路径、WebSocket 路径、子路径前缀委托（挂载任意子 `ASGIApp`）以及 HTTP `Host` 请求头分发。
* **AnyIO**：Starlette 的底层异步运行时抽象层，使其代码同时兼容 `asyncio` 与 `trio` 两种事件循环后端，并统一提供结构化并发（TaskGroup）与工作线程池（`run_in_threadpool`）接口。
* **`BackgroundTask` / `BackgroundTasks`**：绑定在 `Response` 对象上的轻量后置任务。它严格在 ASGI 响应体通过 `send()` 全部发送完毕后才由当前事件循环或线程池调度执行。
* **`TestClient`**：Starlette 内置的同步测试客户端，底层基于 `httpx.Client` 与 AnyIO Blocking Portal 直接在内存中驱动 ASGI 应用（无需真实绑定 TCP 端口），同时支持 HTTP 请求、流式响应、`lifespan` 与 WebSocket 测试。

------

## 二、架构剖析与中间件洋葱栈机制

### 2.1 分层架构与组件协作

{% mermaid %}
flowchart TB
    Client["客户端 (HTTP / WebSocket)"] --> Server["ASGI 服务器 (Uvicorn / Hypercorn / Granian)"]
    Server -->|"app(scope, receive, send)"| App["Starlette 应用实例"]

    subgraph Stack["build_middleware_stack() 构造的洋葱栈"]
        direction TB
        SEM["ServerErrorMiddleware (最外层)<br/>兜底未捕获 Exception -> 500"]
        UMW["User Middleware 链<br/>(CORSMiddleware / GZipMiddleware / 自定义 ASGI 中间件)"]
        EXM["ExceptionMiddleware (最内层)<br/>捕获 HTTPException / WebSocketException / 自定义异常处理器"]
        RTR["Router<br/>分发 lifespan / http / websocket"]
        SEM --> UMW --> EXM --> RTR
    end

    App --> SEM
    RTR --> R1["Route (HTTP 端点)"]
    RTR --> R2["WebSocketRoute"]
    RTR --> R3["Mount (子应用 / StaticFiles)"]
    RTR --> R4["Host (域名子路由)"]
{% endmermaid %}

### 2.2 源码级中间件执行顺序与异常穿透规律

理解 Starlette 的中间件行为必须明确其内部构造规则。当应用调用 `app.add_middleware(cls, ...)` 时，源码执行的是 **`self.user_middleware.insert(0, Middleware(cls, ...))`**。随后在首次请求到来（或构造阶段）执行 `build_middleware_stack()` 时：

1. 将 `[ServerErrorMiddleware]` 置于最前；
2. 拼接 `self.user_middleware`（**后注册的中间件在列表前部**）；
3. 将 `[ExceptionMiddleware]` 置于最末；
4. 按 **`reversed(middleware)`** 从内向外逐层包裹 `Router`。

因此，假设依次注册中间件 `A` 与 `B`（即先 `add_middleware(A)`，再 `add_middleware(B)`），单次请求的真实进出顺序严格为：

```text
请求进入: ServerErrorMiddleware -> B (后注册) -> A (先注册) -> ExceptionMiddleware -> Router -> Endpoint
响应返回: Endpoint -> Router -> ExceptionMiddleware -> A (先注册) -> B (后注册) -> ServerErrorMiddleware
```

{% note warning %}
**生产高频陷阱（CORS 与 500 响应）**：
* `HTTPException` 与通过 `add_exception_handler(CustomError, ...)` 注册的异常在 **`ExceptionMiddleware`** 这一内层即被转化为 HTTP 响应，随后正常逆序穿过 `A`、`B`（如 `CORSMiddleware`），因此客户端能收到正确的跨域头。
* **未捕获的普通 `Exception`** 会穿透 `ExceptionMiddleware`、`A` 与 `B`，直达最外层的 **`ServerErrorMiddleware`** 并返回裸 `500 Internal Server Error`——此时响应**不会再经过 `CORSMiddleware`**，导致浏览器前端因缺少 `Access-Control-Allow-Origin` 而将服务端 500 误报为 CORS 跨域错误。
* **根治方式**：将 `add_exception_handler(Exception, global_500_handler)` 注册在 `ExceptionMiddleware` 中（注意 Starlette 会把针对 `Exception` 或 `500` 的 handler 移交 `ServerErrorMiddleware`，因此若必须保留 CORS 响应头，应在最外层显式将 `CORSMiddleware` 包裹在 `Starlette` 应用实例外部，或在网关层统一处理 CORS）。
{% endnote %}

------

## 三、核心组件详解与实战示例

### 3.1 应用初始化、Lifespan 与状态管理

Starlette 推荐使用 `contextlib.asynccontextmanager` 定义 `lifespan`（旧版 `on_startup` / `on_shutdown` 参数已标记废弃），并通过 `app.state` 挂载全局连接池或只读模型，避免使用模块级可变全局变量：

```python
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager
from starlette.applications import Starlette
from starlette.requests import Request
from starlette.responses import JSONResponse
from starlette.routing import Route


class FakePool:
    def __init__(self, dsn: str) -> None:
        self.dsn = dsn
        self.closed = False

    async def close(self) -> None:
        self.closed = True


@asynccontextmanager
async def lifespan(app: Starlette) -> AsyncIterator[None]:
    # 启动期：初始化全局共享资源
    app.state.db_pool = FakePool(dsn="postgresql://user:pass@localhost/db")
    try:
        yield  # 也可 yield {"shared": ...} 注入到每次请求的 request.state
    finally:
        # 停机期：确定性释放资源
        await app.state.db_pool.close()


async def health(request: Request) -> JSONResponse:
    pool: FakePool = request.app.state.db_pool
    return JSONResponse({"status": "ok", "db_closed": pool.closed})


app = Starlette(
    debug=False,
    routes=[Route("/health", health, methods=["GET"])],
    lifespan=lifespan,
)
```

> **作用域区分**：`app.state` 在整个 Worker 进程生命周期内共享，适合存放线程/协程安全的连接池与配置；`request.state` 存储在当前连接的 `scope["state"]` 中，仅在单次请求链（中间件 -> 路由 -> 端点）内隔离共享，适合存放 `request_id`、当前认证用户等上下文数据。

### 3.2 路由系统：路径转换器、`Mount` 子应用与 `Host` 路由

Starlette 内置 `str`（默认，不匹配 `/`）、`int`、`float`、`uuid` 与 `path`（匹配含 `/` 的剩余路径）五种路径转换器，并支持通过 `Mount` 将路由前缀无缝委托给子 `Router` 或静态文件服务：

```python
from starlette.applications import Starlette
from starlette.requests import Request
from starlette.responses import JSONResponse, PlainTextResponse
from starlette.routing import Host, Mount, Route
from starlette.staticfiles import StaticFiles


async def get_item(request: Request) -> JSONResponse:
    item_id: int = request.path_params["item_id"]  # 已由 int 转换器校验并转换
    # 反向生成 URL（按 name 解析）
    self_url = str(request.url_for("get_item", item_id=item_id))
    return JSONResponse({"item_id": item_id, "url": self_url})


async def download_path(request: Request) -> PlainTextResponse:
    return PlainTextResponse(f"filepath={request.path_params['filepath']}")


async def api_v1_ping(request: Request) -> JSONResponse:
    return JSONResponse({"version": "v1"})


api_v1_routes = [
    Route("/ping", api_v1_ping, methods=["GET"]),
]

app = Starlette(
    routes=[
        Route("/items/{item_id:int}", get_item, name="get_item"),
        Route("/files/{filepath:path}", download_path),
        # 挂载子路径前缀，注意子路由内看到的 path 已剥离 /api/v1
        Mount("/api/v1", routes=api_v1_routes, name="api_v1"),
        # 挂载静态文件目录（内部基于 FileResponse + AnyIO 异步读盘）
        Mount("/static", app=StaticFiles(directory="static", check_dir=False), name="static"),
        # 按 Host 请求头路由（例如独立管理后台子域名）
        Host("admin.example.com", routes=[
            Route("/", lambda req: PlainTextResponse("Admin Console")),
        ]),
    ],
)
```

> **斜杠重定向细节**：`Router` 默认 `redirect_slashes=True`。当客户端请求 `GET /api/v1`（缺少末尾斜杠）或对定义为 `/items/` 的路由发起 `/items` 时，Starlette 会自动返回 `307 Temporary Redirect`。对于 POST/PUT 等非幂等接口或内部网关调用，建议统一路径规范并留意该重定向行为。

### 3.3 `Request` 读取与 `Response` 响应体系

`Request` 对请求体提供懒加载与缓存能力：
* `await request.body()`：读取完整请求体字节并缓存在 `request._body` 中（多次调用安全）；
* `await request.json()` / `await request.form()`：分别解析 JSON 与表单/文件上传（`multipart/form-data` 需安装 `python-multipart`）；
* `async for chunk in request.stream():`：流式分块读取超大请求体，**不会一次性将全部数据载入内存**（注意：一旦流被消费完，不可再回头调用 `body()`）。

Starlette 内置响应类型选型对照：

| 响应类 | 默认 `media_type` | 适用场景与核心特性 |
| :--- | :--- | :--- |
| **`Response`** | `None`（需按需指定） | 原始字节/文本响应底层基类，支持 `set_cookie`、`delete_cookie` |
| **`PlainTextResponse`** | `text/plain` | 纯文本响应（健康检查、Prometheus 指标文本） |
| **`JSONResponse`** | `application/json` | 标准库 `json.dumps` 序列化；可继承并重写 `render()` 接入 `orjson` |
| **`HTMLResponse`** | `text/html` | 返回服务端渲染 HTML 页面 |
| **`RedirectResponse`** | — | HTTP 重定向（默认 `307 Temporary Redirect`，保留原方法与请求体） |
| **`StreamingResponse`** | 需显式指定 | 包装同步或异步生成器逐块推送字节流（大文件导出、LLM Token 流、SSE） |
| **`FileResponse`** | 按扩展名自动推断 | 异步分块发送磁盘文件，自动处理 `ETag`、`Last-Modified`、`Content-Length` 与 HTTP Range 断点续传 |

**基于 `StreamingResponse` 实现 Server-Sent Events（SSE）示例**：

```python
import asyncio
from collections.abc import AsyncIterator
from starlette.requests import Request
from starlette.responses import StreamingResponse


async def sse_events(request: Request) -> StreamingResponse:
    async def event_generator() -> AsyncIterator[str]:
        seq = 0
        while seq < 5:
            # 检测客户端是否已断开连接，及时终止上游计算
            if await request.is_disconnected():
                break
            seq += 1
            yield f"id: {seq}\nevent: tick\ndata: {{\"seq\": {seq}}}\n\n"
            await asyncio.sleep(0.5)

    return StreamingResponse(
        event_generator(),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",
            "X-Accel-Buffering": "no",  # 提示 Nginx 禁用代理缓冲
        },
    )
```

### 3.4 中间件编写：`BaseHTTPMiddleware` vs 纯 ASGI 中间件

Starlette 提供两种编写自定义中间件的方式，其性能与语义边界差异显著：

| 对比维度 | `BaseHTTPMiddleware`（高级封装） | 纯 ASGI 中间件（`__call__(scope, receive, send)`） |
| :--- | :--- | :--- |
| **开发复杂度** | 低（提供 `Request` / `Response` 对象） | 中（需直接操作 ASGI 事件字典） |
| **额外内存/调度开销** | **高**（内部创建 `anyio.create_memory_object_stream` 并派生独立 TaskGroup 运行下游应用） | **极低**（零额外协程切换与管道拷贝） |
| **流式响应 / SSE 兼容性** | 易产生缓冲延迟或任务取消边界异常 | **原生零损耗透传** |
| **WebSocket 支持** | 不支持（仅拦截 HTTP） | **支持**（可按 `scope["type"]` 精确分支） |
| **异常处理与 `contextvars`** | 历史版本多次出现 `contextvars` 隔离失效及子任务吞异常/包裹异常组问题 | **完全透明**，栈与上下文语义清晰 |

**生产推荐的纯 ASGI 中间件模板**（支持安全注入 `state`、透传 `trace_id` 并记录耗时）：

```python
import time
import uuid
from starlette.types import ASGIApp, Message, Receive, Scope, Send


class AccessLogMiddleware:
    def __init__(self, app: ASGIApp) -> None:
        self.app = app

    async def __call__(self, scope: Scope, receive: Receive, send: Send) -> None:
        if scope["type"] != "http":
            await self.app(scope, receive, send)
            return

        start = time.perf_counter()
        request_id = uuid.uuid4().hex
        status_code = 500

        # 写入 scope["state"] 供下游端点通过 request.state.request_id 读取
        state = scope.setdefault("state", {})
        state["request_id"] = request_id

        async def send_wrapper(message: Message) -> None:
            nonlocal status_code
            if message["type"] == "http.response.start":
                status_code = message["status"]
                headers = list(message.get("headers", []))
                headers.append((b"x-request-id", request_id.encode("latin-1")))
                message["headers"] = headers
            await send(message)

        try:
            await self.app(scope, receive, send_wrapper)
        finally:
            elapsed_ms = (time.perf_counter() - start) * 1000
            method = scope.get("method", "-")
            path = scope.get("path", "-")
            print(f"{method} {path} -> {status_code} ({elapsed_ms:.2f}ms) req_id={request_id}")
```

**常用内置中间件**：
* `CORSMiddleware`：跨域预检（`OPTIONS`）与响应头注入（注意生产中当 `allow_credentials=True` 时严禁配合 `allow_origins=["*"]`）；
* `GZipMiddleware`：对大于 `minimum_size`（默认 `500` 字节）的响应执行 GZip 压缩（建议关闭或交给 Nginx/CDN 处理以节省 Python CPU）；
* `TrustedHostMiddleware`：校验 `Host` 请求头防御 Host Header 注入攻击；
* `HTTPSRedirectMiddleware`：将 HTTP/WS 请求强制 307 重定向至 HTTPS/WSS；
* `SessionMiddleware`：基于 `itsdangerous` 签名的 Cookie 会话（数据经 Base64 签名但**未加密**，切勿存放敏感凭据）。

### 3.5 WebSocket 通信与连接管理

Starlette 的 `WebSocket` 类封装了握手、文本/二进制/JSON 收发与关闭码控制。服务端通过 `WebSocketDisconnect` 感知客户端断开：

```python
from starlette.routing import WebSocketRoute
from starlette.websockets import WebSocket, WebSocketDisconnect


async def chat_endpoint(websocket: WebSocket) -> None:
    room = websocket.path_params["room"]
    await websocket.accept()
    try:
        while True:
            data = await websocket.receive_json()
            await websocket.send_json({"room": room, "echo": data})
    except WebSocketDisconnect as exc:
        print(f"Client disconnected from room={room}, code={exc.code}")


ws_routes = [WebSocketRoute("/ws/{room}", chat_endpoint)]
```

### 3.6 `BackgroundTasks` 调度语义

`BackgroundTask` 与 `BackgroundTasks` 可附加到任意 `Response` 上。Starlette 在 `Response.__call__` 末尾保证执行顺序为：**发送全部 HTTP 响应块 -> 关闭 HTTP 响应流 -> 依次执行 `background` 任务**。

```python
from starlette.background import BackgroundTasks
from starlette.requests import Request
from starlette.responses import JSONResponse


async def write_audit_log(user_id: str, action: str) -> None:
    # 轻量异步审计日志写入（耗时短、允许进程崩溃时丢失）
    print(f"[AUDIT] user={user_id} action={action}")


async def submit_order(request: Request) -> JSONResponse:
    tasks = BackgroundTasks()
    tasks.add_task(write_audit_log, user_id="u_1001", action="create_order")
    return JSONResponse({"ok": True}, background=tasks)
```

> **重要边界**：同步 `def` 背景任务会自动丢进 AnyIO 线程池执行，异步 `async def` 背景任务则直接运行在当前事件循环上。二者都驻留在 Web Worker 进程内存中，**不可替代 Celery / ARQ / Kafka 等持久化消息队列**。

------

## 四、并发调度机制与框架对比

### 4.1 Starlette 的同步/异步混编机制

在 Starlette 中，`request_response()` 包装器会通过 `is_async_callable(func)` 判断端点函数类型：
* **`async def` 端点**：直接在主事件循环上 `await` 执行，要求内部严禁出现阻塞 I/O；
* **`def` 同步端点**：自动通过 `starlette.concurrency.run_in_threadpool(func, request)` 投递至 AnyIO 默认工作线程池（上限 $C = 40$），避免阻塞事件循环。

对于存在外部慢 I/O 依赖的同步函数，同样可在 `async def` 端点内显式调用 `await run_in_threadpool(blocking_fn, *args)`；而纯 CPU 密集型任务仍受 Python GIL 限制，应卸载至 `ProcessPoolExecutor` 或独立计算服务。

### 4.2 Starlette vs FastAPI vs Flask

| 对比维度 | Starlette | FastAPI | Flask |
| :--- | :--- | :--- | :--- |
| **底层协议** | **ASGI 3.0**（原生异步 + WebSocket） | ASGI 3.0（基于 Starlette） | WSGI（传统同步为主） |
| **核心依赖体积** | 极小（核心仅依赖 `anyio`） | 中（Starlette + Pydantic v2） | 小（Werkzeug + Jinja2） |
| **参数校验 / Schema** | 无（需手动解析或自选库） | 内置 Pydantic v2 强类型校验 | 无（需插件如 marshmallow/pydantic） |
| **依赖注入（DI）** | 无 | 内置 DAG 依赖树与 `use_cache` | 通过 `g` 上下文 / 扩展实现 |
| **OpenAPI 自动文档** | 仅提供基础 Schema 工具 | 原生完整 OpenAPI 3.1 + Swagger | 需第三方插件 |
| **典型适用场景** | **API 网关/反向代理、自定义 Web 框架底座、流式/WebSocket 服务、极简高性能微服务** | 标准 RESTful JSON API、需要严格契约文档的业务后端 | 传统同步服务端渲染、存量同步生态集成 |

------

## 五、测试方案（`TestClient`）

Starlette 的 `TestClient` 允许在同步 `pytest` 用例中完整测试异步路由、生命周期钩子与 WebSocket 连接：

```python
from starlette.testclient import TestClient


def test_health_and_websocket() -> None:
    # 必须使用 with 语句，才能正确触发 lifespan 启动与停机钩子
    with TestClient(app) as client:
        resp = client.get("/health")
        assert resp.status_code == 200
        assert resp.json()["status"] == "ok"

        with client.websocket_connect("/ws/general") as ws:
            ws.send_json({"msg": "ping"})
            assert ws.receive_json() == {"room": "general", "echo": {"msg": "ping"}}
```

对于需要直接验证异步数据库断言或 `httpx.AsyncClient` 并发压测的测试，可使用 `httpx.AsyncClient(transport=httpx.ASGITransport(app=app), base_url="http://test")` 配合 `pytest-asyncio` / `anyio` 运行（注意 `ASGITransport` 默认不自动触发 `lifespan`，需配合 `asgi-lifespan` 的 `LifespanManager`）。

------

## 六、常见陷阱与生产工程规范

1. **避免无脑套用 `BaseHTTPMiddleware`**：涉及日志、Tracing、鉴权头注入与响应耗时统计的通用中间件一律使用**纯 ASGI 中间件**，减少任务切换开销并杜绝流式响应阻塞隐患。
2. **禁止在中间件里直接消费 `request.stream()`**：若某中间件提前读取并耗尽了请求流而未通过重新封装 `receive` 将字节块放回，下游端点调用 `await request.body()` 时将挂起或读到空数据。如确需校验请求体签名（如 Webhook HMAC），必须在自定义 `receive` 包装器中回放已读字节。
3. **慎用全局 `json.dumps` 序列化大载荷**：Starlette 默认 `JSONResponse` 使用标准库 `json`。在大 JSON 数组或高 QPS 接口下，可自定义继承 `JSONResponse` 并重写 `render()` 切换至 `orjson.dumps(content)`（可显著降低 CPU 占用并直接输出 `bytes` 跳过 UTF-8 二次编码）。
4. **WebSocket 连接的反向代理与超时配置**：Nginx 转发 WebSocket 必须显式透传 `Upgrade` 与 `Connection "upgrade"` 头，并适当调大 `proxy_read_timeout`；同时在服务端实现应用层心跳（Ping/Pong）及时清理半开僵尸连接。
5. **警惕 `request.app.state` 的多进程隔离**：在 Uvicorn `--workers N` 模式下，每个 Worker 进程拥有独立的 `app.state` 内存空间，不可将 `app.state` 用作跨 Worker 共享的限流计数器、在线 WebSocket 广播表或分布式锁；此类状态必须外置到 Redis / NATS 等外部存储中。