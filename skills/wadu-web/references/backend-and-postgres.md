# 后端架构、强类型契约与 PostgreSQL 实战手册（Wadu Web 标准）

## 1. 垂直领域切片与单向依赖边界

1. **目录职责严禁串味**：
   - `core/`：配置 `Settings`（`pydantic-settings`）、数据库会话工厂、统一领域异常 `DomainError`、鉴权、`structlog` 结构化日志（开发态控制台、生产态 JSON，中间件透传并清洗 `X-Request-Id`）、安全文件读取 `fs_safe`。
   - `clients/`：仅依赖 `core/`，封装外部 HTTP 服务与 K8s SDK。抽取统一的 `ManagedHttpClient` 管理连接池生命周期、`tenacity` 瞬时故障重试与上游流式响应上下文（`stream_upstream`），避免每个客户端重复写重试与关闭样板。
   - `<domain>/`（如 `jobs/`、`scenes/`、`deliveries/`）：每个业务域只放 `models.py`、`schemas.py`、`service.py`，严禁在领域包里塞路由或互相导入其他领域的 Router。
   - `api/`：集中挂载路由与公共依赖 `api/deps.py`。严格区分**内部控制台路由**（`/api/internal/v1`，面向自研前端与操作员 RBAC）与**对外开放契约路由**（`/api/open/v1`，面向下游系统拉取/回执，配乐观锁与独立接口文档）。
2. **SPA 静态托管安全边界**（若由后端兼做静态入口）：
   - 显式做路径穿越防护、`/api/*` 未命中直接回结构化 `404`（绝不误回 `index.html`），并通过轻量中间件干净支持子路径前缀（如 `/<base_path>/healthz`）。
3. **安全文件读取与流式转发（`fs_safe`）**：
   - 任何基于相对路径读取产物的服务，必须校验相对路径不含 `..` 且逐级不穿越符号链接，底层打开文件使用 `os.O_RDONLY | os.O_NOFOLLOW` 并核对 `stat.S_ISREG` 普通文件，流式分块返回并准确维护 `Content-Length`。

---

## 2. 边界强收口与声明式表驱动

1. **Parse, Don't Validate（边界转强类型，内部零垫片）**：
   - 路径参数、查询参数、请求体与外部客户端返回值在边界直接声明为标准 `UUID`、`StrEnum` 与 Pydantic 模型（非合法 UUID 在路由层直接按规范返回 `404`/`422`，绝不放进 SQL 触发数据库 `DataError 500`）。
   - `service.py` 内部函数签名只接强类型，**禁止写 `job_id: str | UUID` 或手写 `parse_uuid()`、宽泛字符串转换、提交后多余二次重查等防御性垫片**。
   - 创建任务时若允许用户留空可选输入（如默认指令、上游资源展示名），**在创建入口即计算默认值并连同上游人类可读名称快照落库**，避免后续 Worker 与列表页到处重复写兜底回退或裸露原始 UUID。
2. **表驱动状态机（拒绝过程式 `if-else` 链）**：
   - 多阶段流水线（阶段顺序、命令构造、CPU/内存配额、重试失效规则）统一收敛到声明式 `StageSpec` 表或枚举字典中。
   - 当下游返回特定协议退出码（例如导出阶段校验发现前置构建产物过期需重跑前置阶段），在状态转移表中显式定义阶段失效回退规则，并拒绝把“退出码为 0 但实际未产出目标文件”的空跑误判为成功。

---

## 3. 真实 PostgreSQL 唯一运行时与约束驱动建模

1. **拒绝假库与方言分支**：
   - 业务代码与测试全部面向真实 PostgreSQL 16+（直接使用原生 `JSONB`、`Uuid`、带时区 `DateTime(timezone=True)` 与 `postgresql_where`）。
   - 严禁在 `src/` 中引入 SQLite `PRAGMA`、自定义跨方言 JSON 包装类型或 `if dialect.name == "postgresql"` 分支。
2. **用数据库原语锁死业务不变量**：
   - **最小核心表起步**：先把核心实体关系压到最简正交表（如主实体、作业、作业阶段明细、版本产物），拒绝提前建一堆空置支撑表。
   - **列级与跨列检查约束（`CheckConstraint`）**：状态合法值、阶段序号 `>= 1`、以及不同任务类型的外键组合（例如：`reconstruct` 任务 `base_version_id IS NULL`，而 `repair` 任务 `scene_id` 与 `base_version_id` 均 `IS NOT NULL`）直接写成表级 `CheckConstraint`。
   - **部分唯一索引防并发双活**：
     - 同一实体至多一个生效版本：`UNIQUE (entity_id) WHERE status = 'approved'`（注意：批准新版本前先在同事务内将旧生效版本置为 `superseded` 并 `flush()`，避免瞬时唯一键碰撞）；
     - 同一实体至多一个活跃返修作业：`UNIQUE (entity_id) WHERE kind = 'repair' AND status IN ('queued', 'running')`。
   - **行锁与冲突映射**：状态流转（审批、取消、重试、下游接收/退回）使用 `SELECT ... FOR UPDATE` 锁定目标行防止并发覆盖；捕获部分唯一索引触发的 `IntegrityError` 统一转为业务 `409 Conflict`。
   - **级联外键闭合**：仔细对齐 `ON DELETE CASCADE` 与 `ON DELETE SET NULL`，确保删除父记录时不会撞破子表的跨列 `CheckConstraint`。
3. **Alembic 迁移门禁**：
   - 单测中固定包含迁移契约检查：断言 `alembic heads` 只有唯一 `head`（无分叉）、每条 `revision` ID 长度 `<= 32` 字符（兼容默认 `alembic_version.version_num` 列宽），且从空库 `upgrade head` 与 `downgrade` 闭环通过。

---

## 4. 真依赖单测体系（零测试后门）

1. **秒级真实 PostgreSQL 测试夹具（`conftest.py`）**：
   - 优先读取环境变量 `TEST_DATABASE_URL`（CI 中挂载 `postgres:16-alpine` service）；本地未设置时自动启动内嵌 `pgserver`。
   - **模板库克隆加速**：整个测试会话只跑一次 `alembic upgrade head` 构建模板库，每个测试用例通过 `CREATE DATABASE ... TEMPLATE ...`（或事务隔离）秒级拿到干净真 PG 实例，并专门编写并发 `FOR UPDATE SKIP LOCKED` 抢单与畸形 UUID `404` 用例。
2. **测真实客户端与协议不变量，清除 Test-Only Seams**：
   - 路由与鉴权测试直接请求真实的 `create_app()`，删掉生产代码里没人调用的测试替身函数；
   - 外部 HTTP 客户端用真实 `HttpClient` 注入 `httpx.MockTransport` 测试请求头、超时重试与异常映射；
   - K8s / 存储仿真夹具（如 `FakeStageCluster`）必须严格模拟下游真实物理契约（例如下游采用临时目录 + 原子 `rename` 发布到目标路径时，若目标路径已被 Worker 提前创建，仿真器必须同样报错失败，从而在单测阶段揪出目录占坑 Bug）。

---

## 5. 存量升级：幂等单事务数据迁移五步法

做跨代架构切库（如 v1 → v2）时，编写专用迁移模块（如 `python -m <pkg>.tools.migrate_v1`）并严守五步闭环：

1. **停跑核查与双库热备**：确认线上无在跑长任务，先对源库与目标库执行 `pg_dump -Fc` 留档。
2. **`--dry-run` 状态直方图预检**：源库全程只读；先在集群临时一次性 Pod（`kubectl run --rm -i --restart=Never`）跑 `--dry-run`，输出各表行数预估、状态映射直方图、未识别状态值与缺失产物目录。**若存在未识别状态值，正式执行默认直接非零退出（返回码 `2`）且不写任何数据**，绝不静默丢弃或乱塞默认态。
3. **确定性主键 + 单事务幂等写入**：
   - 基于源记录稳定标识计算确定性 `uuid5` 主键，配合 `ON CONFLICT DO NOTHING`；
   - 全程包裹在**单个目标库事务**中：中途任何异常自动全量回滚零残留；增量补跑天然幂等，不会重复插行或篡改已迁数据。
4. **迁移后不变量 SQL 核验**：
   - 核对总行数与各状态分布；
   - 跑分组 `HAVING COUNT(*) > 1` 确认违反“单生效版本 / 单可用交付单”的记录数为 `0`；
   - 核验新旧交付单双向替换链（`supersedes_id` / `superseded_by_id`）完全对称闭合。
5. **线上端到端实测确认**：切流后在真实页面验证列表、详情预览与下游拉取均命中新库且历史资产零丢失。
