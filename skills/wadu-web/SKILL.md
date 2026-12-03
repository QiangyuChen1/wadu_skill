---
name: wadu-web
description: >-
  Modern full-stack Web, PostgreSQL, and stateless Kubernetes engineering standards in Wadu's
  style. Activate when building, refactoring, reviewing, or deploying Web control planes,
  FastAPI/Python + React/TypeScript applications, PostgreSQL schemas and Alembic migrations,
  OpenAPI contract codegen, async background workers, UI/UX interactions, or K8s manifests and
  pre-commit toolchains.
---

# Wadu Web Full-Stack & Cloud-Native Skill

> **核心定位**：专治 Web 控制面、业务中台与异步任务平台的**从零搭建与存量重构**——拒绝在历史屎山上叠兼容补丁，坚持**垂直领域切片、边界强类型收口、真实 PostgreSQL 约束兜底、OpenAPI 前后端契约零漂移、声明式前端与模块化 CSS、以及无状态 API + 非阻塞 K8s 调谐调度**。

---

## 1. 六条全栈核心铁律

1. **第一性原理重构，不为无调用方留兼容垃圾**
   - 确认没有存量上下游调用方时，直接一步到位切目标契约与最精简核心表结构（随真实业务克制演进），**绝不保留废弃字段别名、过渡路由或补丁叠补丁的兼容垫片**。
   - 后端按垂直业务域单向切片（领域内仅保留 `models / schemas / service`）；HTTP 路由统一收口到独立 `api/` 层，物理拆分内部控制台接口（`/api/internal/v1`）与对外开放契约（`/api/open/v1`），禁止领域包互相导入对方的路由。
2. **边界一次收口强类型，表驱动代替 `if-else` 面条**
   - ID、状态枚举与外部入参在 HTTP / DB / 客户端边界一次性校验并转为强类型（`UUID`、`StrEnum`、Schema）；**内部业务函数直接接收强类型，严禁 `str | UUID` 混合入参或到处手写 `parse_uuid()` 容错兜底**。
   - 多阶段状态机、资源规格与状态映射优先用**声明式表驱动**（Spec 表 / 枚举映射 / 小型策略对象）集中表达；新增一个状态若需改动 3 处以上分支，必须收敛回单一声明源。
3. **真实 PostgreSQL 唯一运行时，把并发约束焊死在存储层**
   - 生产用 PostgreSQL，业务源码与单测就统一跑真实 PostgreSQL（本地配 `compose.yaml` 或零依赖内嵌 `pgserver` + 模板库克隆）；**源码中严禁出现 SQLite 兼容回退或 `dialect.name == "postgresql"` 方言分支**。
   - 状态合法值与跨列引用用 `CheckConstraint` 锁死；单活业务约束（如“单主体至多 1 个生效版本 / 1 个在跑返修单”）直接上**部分唯一索引（Partial Unique Index）** + `FOR UPDATE` 行锁，唯一冲突转 HTTP `409`。
   - 数据迁移坚持「热备 → `--dry-run` 状态直方图阻断未映射脏值 → 源库只读 + 确定性 `uuid5` 单事务幂等写入 → 不变量 SQL 核验」。
4. **OpenAPI 契约代码生成零漂移 + 声明式前端架构**
   - 严禁手抄前后端接口类型：后端 Schema 变更自动导出 OpenAPI 生成前端 `openapi.d.ts`，前端领域枚举与数据结构直接从生成类型派生，本地 Hook 与 CI 强制 `diff` 零漂移校验。
   - 服务端拉取、轮询、乐观状态演进统一收口到声明式查询层（如 TanStack Query），禁止在 `useEffect` 里手搓请求流与同步 `setState`；CSS 按原生 `@layer` 模块化分层，动效遵循 `prefers-reduced-motion`。
5. **所见即所得、长任务可控与反丑陋细节**
   - 大视觉升级先出效果图/原型对齐审美，改完跑 **Playwright 浅/深色双主题自动截图脚本**确保零回归；交付/资产页首屏秒开缩略图并支持按需交互预览。
   - 长耗时异步作业必须支持**即时急停**与保留历史意见的**一键重试**；拒绝把裸 UUID、长哈希路径、多余中圆点（`·`）噪音或撒谎的状态标签甩给用户，统计与费用口径诚实剔除作废项。
6. **API 彻底无状态化 + 短事务 Reconcile 调度 + 极速本地门禁**
   - Web API 多副本零停机滚动（`/healthz` + `/readyz` DB 探针），**不挂载重型共享业务盘**，读大产物走只读流式 Sidecar（配 `O_NOFOLLOW` 防符号链接穿越）。
   - 后台 Worker 采用非阻塞水平触发 Reconcile 循环调谐原生 `batch/v1 Job`；**每个阶段认领与落库用独立短事务，严禁在数据库事务内夹带外部 HTTP / K8s 网络 I/O**。
   - 机械规则全交给极速工具链（`uv` + `ruff` + `ty`、`oxlint --deny-warnings` + `oxfmt` + `stylelint`）与本地 `.pre-commit-config.yaml` 拦截；集群部署通过隔离的 `staging` Kustomize Overlay 先行验货，配置变更前必核对现网拓扑文档。

---

## 2. 推荐标准全栈目录骨架

```text
repo/
├── .pre-commit-config.yaml        # 本地 pre-commit / pre-push 极速门禁（锁文件、Lint、类型、契约漂移、K8s 对齐）
├── compose.yaml                   # 本地开发 PostgreSQL 16 实例
├── AGENTS.md                      # 精简路由索引（结构、验证命令、核心纪律与按需参考文档链接）
├── CODING_STANDARDS.md            # 仅供 Review 使用的设计判断标准（不重复 Linter 规则）
├── backend/
│   ├── pyproject.toml             # uv 管理，含 ruff (E/W/F/I/UP/B/SIM/RUF/S)、ty、pytest 配置
│   ├── uv.lock
│   ├── migrations/                # Alembic 迁移（强制单 head 与版本号长度门禁）
│   ├── src/<pkg>/
│   │   ├── main.py                # FastAPI 工厂、lifespan 资源生命周期与 SPA 静态托管防护
│   │   ├── api/                   # 路由聚合层：deps.py、internal/ (/api/internal/v1)、open/ (/api/open/v1)
│   │   ├── core/                  # config (Settings)、database、auth、errors、logging (structlog)、fs_safe
│   │   ├── clients/               # 受管外部客户端（ManagedHttpClient + tenacity 重试、K8s 官方 SDK）
│   │   ├── <domain>/              # 垂直业务域（仅含 models.py / schemas.py / service.py，单向依赖）
│   │   └── worker/                # 独立非阻塞 Reconcile 调度进程与声明式 StageSpec
│   └── tests/                     # 真实 PG (TEST_DATABASE_URL / pgserver 模板库) + MockTransport 契约单测
├── frontend/
│   ├── package.json               # React 19 + TanStack Query + openapi-typescript + oxlint/oxfmt + stylelint
│   ├── src/
│   │   ├── generated/openapi.d.ts # 自动导出生成，严禁手改
│   │   ├── types.ts               # 从 openapi.d.ts 派生的业务类型与枚举
│   │   ├── styles/                # 原生 CSS @layer 模块化分层（base/shell/primitives/业务域）
│   │   └── components/
│   └── tests/                     # Playwright 核心冒烟 + 浅/深色双主题自动截图脚本
├── deploy/
│   ├── k8s/                       # 生产清单与 images.json (@sha256 真相源)
│   └── k8s-staging/               # 隔离命名空间、存储与配额的 Staging Kustomize Overlay
└── scripts/                       # OpenAPI 导出、镜像摘要同步、发布门禁与 K8s 清单契约测试
```

---

## 3. 按模块加载详细实战手册

动手写对应层代码或做架构评审时，按需阅读 `references/` 下的细则：

| 任务模块 | 关键动作与检查点 | 详细手册 |
| --- | --- | --- |
| **后端分层、强类型、PostgreSQL 与数据迁移** | 垂直切片、内外部 API 隔离、表驱动状态机、`O_NOFOLLOW` 流式文件、真 PG 部分唯一索引、`pgserver` 模板库测试、幂等单事务迁移 | [backend-and-postgres.md](./references/backend-and-postgres.md) |
| **OpenAPI 契约、前端工程与产品视觉体验** | `openapi.d.ts` 类型派生、TanStack Query 状态收口、CSS `@layer` 分层、先出图对齐 + 双主题自动截图、所见即所得与反丑陋细节 | [frontend-and-ux.md](./references/frontend-and-ux.md) |
| **无状态 K8s 部署、Reconcile 调度与全栈门禁** | 无状态 API + 短事务 Job 调谐器、只读制品 Sidecar、容器最小权限安全基线、Staging Overlay、冷构建 Dockerfile 与 `pre-commit` 配置 | [k8s-and-guardrails.md](./references/k8s-and-guardrails.md) |

---

## 4. Web 全栈不可逾越的红线

- **不写 SQLite 兼容分支或内存假库特判**；不在业务代码里留仅供测试走后门的死钩子（test-only seams）。
- **不在数据库事务内执行 K8s API 或外部 HTTP 调用**；不在内部 `service` 函数写弱类型字符串容错转换。
- **不手改 `openapi.d.ts` 或手抄双份前后端接口枚举**；改了后端路由/Schema 必须同步重生成前端契约。
- **不让无状态 API Pod 乱挂可写共享业务卷**；读取相对路径产物必须剥离符号链接并用 `O_NOFOLLOW` 校验普通文件。
- **不凭记忆硬编码现网 Service 端口、Secret 键名或 PVC 模式**；不手改单个 K8s YAML 镜像字段绕过 `images.json` 摘要锁。
