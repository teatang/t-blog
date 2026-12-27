---
title: Python Alembic 数据库迁移详解
date: 2023-11-22 06:24:00
tags:
    - 2023
    - Python
    - ORM
categories: 
    - Python
    - 库
mathjax: true
---

> **Alembic** 是 SQLAlchemy 作者 Mike Bayer 开发的轻量级**数据库 Schema 迁移（Database Migration）工具**。它将数据库结构的演进建模为一组受版本控制的**修订脚本有向无环图（Revision DAG）**，支持增量升级（`upgrade`）、回滚降级（`downgrade`）、离线 SQL 生成、多人分支合并以及基于 SQLAlchemy `MetaData` 对比的自动脚本生成（Autogenerate）。

{% note info %}
核心定位：SQLAlchemy 的 `Base.metadata.create_all()` 只能创建“尚不存在的表”，**无法安全修改已存在的生产表结构**。Alembic 的职责是为数据库 Schema 引入类似于 Git 的版本演进与可审计变更机制，确保开发、测试与生产环境的表结构严格一致。
{% endnote %}
------

## 一、核心概念定义

在深入工作流之前，先明确 Alembic 架构中的六个基础术语：

- **Migration Environment（迁移环境）**：由目录（默认 `migrations/` 或 `alembic/`）及入口脚本 `env.py` 构成的配置上下文，负责加载数据库连接、绑定 `target_metadata` 并驱动迁移引擎执行。
- **Revision（修订版本）**：一次原子性的数据库变更记录，对应 `versions/` 目录下的一个 Python 脚本，包含唯一标识 `revision`、父节点 `down_revision` 以及 `upgrade()` / `downgrade()` 两个迁移函数。
- **Base / Head / Current**：
  - `base`：空数据库状态（没有任何修订被应用的起点，对应 `down_revision = None`）；
  - `head`：修订 DAG 中没有后继节点的叶子版本（正常单链下唯一，存在未合并分支时有多个 `heads`）；
  - `current`：目标数据库 `alembic_version` 表中当前记录的实际版本。
- **Autogenerate（自动生成）**：通过反射目标数据库当前 Schema 并与 SQLAlchemy `target_metadata` 做结构差异比对（Diff），自动生成候选 `upgrade()` / `downgrade()` 代码的辅助机制。
- **`alembic_version` 表**：Alembic 在目标数据库中自动维护的元信息表，核心列为 `version_num`（默认 `VARCHAR(32)`），用于持久化当前已应用的修订版本 ID。当数据库同时处于多个未合并分支上时，该表会存储**多行记录**。
- **Revision Stamp（版本打标）**：通过 `alembic stamp` 仅修改 `alembic_version` 表中的版本号而不执行任何 DDL 语句，常用于将已有历史库纳入 Alembic 管理。

------

## 二、内部架构与版本 DAG 模型

### 2.1 执行链路与组件分工

当用户在终端运行 `alembic upgrade head` 时，内部组件的协作流程如下：

{% mermaid %}
flowchart LR
    CLI["alembic CLI"] --> INI["alembic.ini<br/>配置加载"]
    INI --> ENV["env.py<br/>构建连接与上下文"]
    CLI --> SD["ScriptDirectory<br/>扫描 versions/ 并构建 DAG"]
    SD --> MC["MigrationContext<br/>读取 alembic_version<br/>计算升级/降级路径"]
    ENV --> MC
    MC --> OP["Operations (op.*)<br/>方言适配 DDL 编译器"]
    OP --> DB[("目标数据库 / 离线 SQL 输出")]
{% endmermaid %}

- **`ScriptDirectory`**：仅解析 `versions/*.py` 的元数据头部（`revision`、`down_revision`、`branch_labels`、`depends_on`）来构建拓扑图，不执行迁移函数体。
- **`MigrationContext`**：维护当前数据库连接、方言（Dialect）类型与事务边界，负责比对 `current` 与目标版本，确定需要按顺序执行的修订路径。
- **`Operations`（`op` 模块）**：向修订脚本暴露 `op.create_table()`、`op.add_column()`、`op.alter_column()` 等跨数据库抽象操作，最终委托 SQLAlchemy 的 `DDLCompiler` 翻译为目标数据库的原生 SQL。

### 2.2 版本有向无环图（DAG）

Alembic 的版本历史不是简单的线性链表，而是标准的**有向无环图** $G = (V, E)$：

- 顶点 $v \in V$ 代表一个修订脚本；
- 有向边 $(u, v) \in E$ 表示 $v$ 的 `down_revision` 包含 $u$（常规节点单父，**合并节点 Merge Revision** 拥有元组形式的多个父节点 `down_revision = ('a1b2', 'c3d4')`）；
- 执行 `upgrade` 即沿着 $G$ 的**拓扑序（Topological Order）**从当前状态集合推进至目标版本；执行 `downgrade` 则逆序撤销变更。

------

## 三、标准项目结构与 `env.py` 配置

### 3.1 目录结构

通过 `alembic init alembic`（或异步模板 `alembic init -t async alembic`）初始化后，生成如下标准布局：

```text
project/
├── alembic.ini              # Alembic 全局配置文件
├── alembic/
│   ├── env.py               # 迁移环境入口（核心控制脚本）
│   ├── script.py.mako       # 新建修订脚本的 Mako 模板
│   └── versions/            # 存放所有版本迁移脚本（DAG 节点）
│       ├── 20250101_0001_init.py
│       └── 20250214_0002_add_users_index.py
└── app/
    └── models.py            # SQLAlchemy 2.0 ORM 模型定义
```

### 3.2 `alembic.ini` 关键参数与安全实践

- **`script_location`**：迁移环境目录路径（通常保持 `alembic`）。
- **`prepend_sys_path = .`**：将项目根目录加入 `sys.path`，确保 `env.py` 能正常导入业务模型模块。
- **`file_template`**：推荐自定义为按时间戳前缀命名，避免纯随机哈希在目录中难以按时间排序：
  ```ini
  file_template = %%(year)d%%(month).2d%%(day).2d_%%(hour).2d%%(minute).2d_%%(rev)s_%%(slug)s
  ```
- **`sqlalchemy.url` 的外置原则**：切勿将包含生产密码的 DSN 硬编码提交至版本库。此外，`alembic.ini` 使用 Python `ConfigParser` 解析，若密码中含 `%` 必须转义为 `%%`。**最佳实践是在 `env.py` 中直接读取环境变量构造连接**。

### 3.3 SQLAlchemy 2.0 同步与异步 `env.py` 配置

以下示例展示现代 SQLAlchemy 2.0 项目中 `env.py` 的核心配置要点（环境变量注入、约束对比选项与 `target_metadata` 绑定）：

```python
import os
from logging.config import fileConfig

from alembic import context
from sqlalchemy import engine_from_config, pool

# 导入应用聚合了所有表定义的 Base
from app.models import Base

config = context.config
if config.config_file_name is not None:
    fileConfig(config.config_file_name)

# 从环境变量动态覆写连接串，避免明文写入 alembic.ini
database_url = os.environ.get("DATABASE_URL")
if database_url:
    config.set_main_option("sqlalchemy.url", database_url.replace("%", "%%"))

target_metadata = Base.metadata


def run_migrations_offline() -> None:
    """离线模式：无需真实数据库连接，仅编译输出 SQL 脚本。"""
    url = config.get_main_option("sqlalchemy.url")
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
        compare_server_default=True,
    )
    with context.begin_transaction():
        context.run_migrations()


def run_migrations_online() -> None:
    """在线模式：创建真实 Engine 并在事务上下文中执行 DDL。"""
    connectable = engine_from_config(
        config.get_section(config.config_ini_section, {}),
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,  # 迁移进程短生命周期，禁用连接池复用
    )
    with connectable.connect() as connection:
        context.configure(
            connection=connection,
            target_metadata=target_metadata,
            compare_server_default=True,  # compare_type 在 Alembic 1.12+ 已默认 True
        )
        with context.begin_transaction():
            context.run_migrations()


if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
```

对于基于 `asyncio`（如 `asyncpg`、`aiosqlite`）的应用，Alembic 本身的 `Operations` API 仍为同步设计，需借助 SQLAlchemy 的 `connection.run_sync()` 桥接执行：

```python
import asyncio
from sqlalchemy.ext.asyncio import async_engine_from_config
from sqlalchemy import pool


def do_run_migrations(connection) -> None:
    context.configure(
        connection=connection,
        target_metadata=target_metadata,
        compare_server_default=True,
    )
    with context.begin_transaction():
        context.run_migrations()


async def run_async_migrations() -> None:
    connectable = async_engine_from_config(
        config.get_section(config.config_ini_section, {}),
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )
    async with connectable.connect() as connection:
        await connection.run_sync(do_run_migrations)
    await connectable.dispose()
```

------

## 四、Autogenerate 原理与盲区边界

### 4.1 强制约束命名约定（`naming_convention`）

在未显式命名约束的情况下，数据库会自动生成随机或方言相关的约束名（例如 MySQL `users_ibfk_1`、SQLite 未命名约束），这会导致后续生成的 `op.drop_constraint(None, ...)` 或 `op.drop_index(...)` 跨环境失败。**必须在定义 `Base.metadata` 之初即配置全局 `naming_convention`**：

```python
from sqlalchemy import MetaData
from sqlalchemy.orm import DeclarativeBase

NAMING_CONVENTION = {
    "ix": "ix_%(column_0_label)s",
    "uq": "uq_%(table_name)s_%(column_0_name)s",
    "ck": "ck_%(table_name)s_%(constraint_name)s",
    "fk": "fk_%(table_name)s_%(column_0_name)s_%(referred_table_name)s",
    "pk": "pk_%(table_name)s",
}


class Base(DeclarativeBase):
    metadata = MetaData(naming_convention=NAMING_CONVENTION)
```

### 4.2 Autogenerate 的检测能力矩阵

Autogenerate 通过 `Inspector` 反射数据库实际 Schema，与 `target_metadata` 做 AST 级比较。**它永远只是“草稿生成器”，生成后必须人工审查**。具体能力边界如下：

| 变更类型 | 检测能力 | 说明与注意事项 |
| :--- | :---: | :--- |
| 表的新增与删除 | 完整支持 | 若模型模块未在 `env.py` 中导入，会被误判为“删除整张表” |
| 列的新增、删除、可空性变化 | 完整支持 | 新增非空列（`nullable=False`）到已有数据的表时，需手动补充默认值或分步迁移 |
| 列类型与长度变化 | 支持 | Alembic 1.12+ 默认 `compare_type=True`；部分方言等价类型可能误报 |
| 列默认值 `server_default` | 需显式开启 | 默认 `compare_server_default=False`，需在 `context.configure()` 开启且注意方言 SQL 字面量差异 |
| 常规索引、唯一约束、外键约束 | 完整支持 | 强烈依赖上述 `naming_convention` 保证约束名跨环境稳定 |
| **表/列重命名** | **无法识别** | 会错误生成 `drop_column` + `add_column`（导致数据丢失！），必须手改为 `op.alter_column(..., new_column_name=...)` |
| **匿名或表达式约束 / Check 约束** | **不支持/受限** | 复杂 `CheckConstraint`、函数索引、部分索引（Partial Index）需手动核对与编写 |
| **PostgreSQL `ENUM` 成员增删** | **不支持** | Alembic 不会自动对比 Enum 类型的值集合变更，需手动编写 `ALTER TYPE ... ADD VALUE` |
| **视图、触发器、存储过程、数据迁移** | **不支持** | 必须手动编写 `op.execute()` 完成 |

------

## 五、核心工作流与多人分支协作

### 5.1 高频 CLI 命令速查

| 命令 | 作用说明 |
| :--- | :--- |
| `alembic revision --autogenerate -m "add user role"` | 对比数据库与模型自动生成新修订脚本 |
| `alembic revision -m "backfill user role"` | 生成空白修订脚本（常用于纯数据迁移或手写 DDL） |
| `alembic upgrade head` | 升级至最新版本（也支持相对步长 `+1` 或指定修订号） |
| `alembic downgrade -1` | 回滚一个版本（`downgrade base` 回滚至空库） |
| `alembic upgrade head --sql` | 离线模式输出完整 SQL 供 DBA 审计，不实际执行 |
| `alembic current` / `alembic history --verbose` | 查看数据库当前版本 / 查看完整版本 DAG 历史 |
| `alembic heads` | 检查是否存在多个未合并的头节点（Multiple Heads） |
| `alembic check` | （1.9+）校验当前数据库与 `target_metadata` 是否一致，有漂移则返回非零退出码 |
| `alembic stamp head` | 仅将 `alembic_version` 标记为 `head`，不执行任何 DDL |

### 5.2 多人协作冲突（Multiple Heads）与合并

当两名开发者基于同一修订 `R1` 并行创建了 `R2` 和 `R3` 并分别合入主干后，`versions/` 中的 DAG 将出现分叉：

{% mermaid %}
gitGraph
    commit id: "R1 (base)"
    branch feature-a
    commit id: "R2 (add_phone)"
    checkout main
    branch feature-b
    commit id: "R3 (add_avatar)"
    checkout main
    merge feature-a
    merge feature-b
    commit id: "R4 (alembic merge)"
{% endmermaid %}

此时执行 `alembic upgrade head` 会报错：`Multiple head revisions are present for given argument 'head'`。有两种标准解法：

1. **生成合并修订（保留并行历史，推荐用于已发版分支）**：
   ```bash
   alembic merge -m "merge phone and avatar migrations" heads
   ```
   Alembic 会创建一个空的 `R4` 修订，其 `down_revision = ('R2', 'R3')`，将两条分叉重新收敛为单一 `head`。
2. **线性重排（仅限尚未合入主干、未在任何共享库执行的本地修订）**：手动将后一个修订脚本的 `down_revision` 改为前一个修订的 ID，并重新校验升级/降级顺序。

------

## 六、高级迁移技术与生产工程实践

### 6.1 数据迁移与业务 ORM 模型解耦

**反模式**：在历史迁移脚本中直接 `from app.models import User` 并执行 `session.query(User)`。随着未来业务迭代删除或重命名 `User` 的字段，新环境从头执行历史迁移时会直接崩溃。

**正确做法**：在迁移脚本内使用 `sqlalchemy.table()` 与 `sqlalchemy.column()` 声明**仅包含当前时刻所需字段的轻量级表快照**，确保迁移脚本永久自包含、可重放：

```python
from alembic import op
import sqlalchemy as sa

revision = "20250301_0003"
down_revision = "20250214_0002"


def upgrade() -> None:
    users_table = sa.table(
        "users",
        sa.column("id", sa.Integer),
        sa.column("status", sa.String),
        sa.column("is_active", sa.Boolean),
    )
    conn = op.get_bind()
    conn.execute(
        users_table.update()
        .where(users_table.c.status == "enabled")
        .values(is_active=True)
    )


def downgrade() -> None:
    users_table = sa.table(
        "users",
        sa.column("status", sa.String),
        sa.column("is_active", sa.Boolean),
    )
    conn = op.get_bind()
    conn.execute(
        users_table.update()
        .where(users_table.c.is_active.is_(True))
        .values(status="enabled")
    )
```

同时遵循**单一职责原则**：避免在同一个大脚本里混杂复杂的 Schema 变更与大规模数据回填，尽量拆分为独立的修订脚本以便单独监控耗时与回滚。

### 6.2 SQLite 的 `batch_alter_table` 机制

SQLite 对原生 `ALTER TABLE` 的支持非常有限（长期不支持删除外键/约束或修改列类型）。Alembic 提供 `op.batch_alter_table()`，在 SQLite 上自动执行 **Move-and-Copy 模式**（创建临时新表 → 拷贝全量数据 → 删除旧表 → 重命名新表），而在 PostgreSQL / MySQL 上则退化为原生 `ALTER TABLE`：

```python
def upgrade() -> None:
    with op.batch_alter_table("users", schema=None) as batch_op:
        batch_op.alter_column("email", existing_type=sa.String(100), type_=sa.String(255))
        batch_op.create_unique_constraint("uq_users_email", ["email"])
```

若在 `env.py` 的 `context.configure()` 中设置 `render_as_batch=True`（通常仅在检测方言为 SQLite 时启用），Autogenerate 会自动生成 `batch_alter_table` 代码。

### 6.3 PostgreSQL 非事务 DDL 与 `autocommit_block()`

PostgreSQL 的 `CREATE INDEX CONCURRENTLY` 与 `ALTER TYPE ... ADD VALUE` 不能在事务块内执行，而 Alembic 默认将迁移包裹在事务中。此时需显式使用 `autocommit_block()` 脱离当前事务：

```python
def upgrade() -> None:
    with op.get_context().autocommit_block():
        op.create_index(
            "ix_orders_created_at",
            "orders",
            ["created_at"],
            postgresql_concurrently=True,
        )


def downgrade() -> None:
    with op.get_context().autocommit_block():
        op.drop_index(
            "ix_orders_created_at",
            table_name="orders",
            postgresql_concurrently=True,
        )
```

{% note info %}
注意：使用 `autocommit_block()` 的操作在失败时**不会自动回滚**（例如失败的并发建索引会留下 `INVALID` 状态索引），因此在生产部署前应确认具备重试与清理预案。
{% endnote %}

### 6.4 零停机迁移：Expand-Contract（扩展-收缩）模式

线上滚动发布期间，新旧两个版本的应用程序会**短暂并存**访问同一数据库。若直接重命名列或将可空列改为非空，会导致旧版本 Pod 瞬间大面积报错。零停机迁移应拆分为多个渐进发布阶段：

{% mermaid %}
flowchart LR
    S1["1. Expand (扩展)<br/>新增列/表（可空或带默认值）<br/>旧应用正常运行"] --> S2["2. Dual-Write (双写)<br/>发布应用同时写新旧列<br/>读操作兼容回退"]
    S2 --> S3["3. Backfill (回填)<br/>独立批处理脚本<br/>分批回填历史存量数据"]
    S3 --> S4["4. Switch Read (切读)<br/>切换读路径至新列<br/>验证一致性"]
    S4 --> S5["5. Contract (收缩)<br/>移除旧代码写入<br/>最终删除旧列或加 NOT NULL"]
{% endmermaid %}

### 6.5 CI/CD 自动化守卫

建议在持续集成流水线中强制集成三项检查：
1. **单头检查**：`test "$(alembic heads | wc -l)" -eq 1`，防止未合并的分支冲突流入主干；
2. **往返迁移测试**：在临时容器库中执行 `upgrade head` → `downgrade -1` → `upgrade head`，确保 `downgrade()` 不是空壳或存在语法错误；
3. **漂移检测**：在执行完 `upgrade head` 后运行 `alembic check`，验证是否存在“修改了 ORM 模型却忘记生成迁移脚本”的遗漏。

------

## 七、总结

Alembic 的核心价值在于用 **DAG 版本模型**与 **SQLAlchemy 方言编译能力**，把脆弱的人工 DDL 变更转化为可版本化、可审阅、可回滚的工程资产。在生产实践中，坚持**外置连接串配置**、**全局 `naming_convention` 约束命名**、**人工审查 Autogenerate 输出**、**数据迁移与业务 ORM 模型解耦**，并结合 `autocommit_block()`、`Expand-Contract` 模式与 CI/CD 漂移检测，才能让数据库 Schema 随着业务长期平稳演进。