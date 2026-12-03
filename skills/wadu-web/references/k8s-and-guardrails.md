# 无状态 K8s 部署、Reconcile 调度与全栈门禁手册（Wadu Web 标准）

## 1. 无状态 API 与非阻塞 Reconcile Worker 物理分家

摒弃“单体 Web Pod 既接 HTTP 请求、又在后台起线程阻塞等任务、还直挂本地可写盘”的脆弱形态，拆分为三个清晰角色：

1. **`api`（无状态控制面 Deployment）**：
   - 多副本（`replicas: 2+`），`RollingUpdate`（`maxUnavailable: 0, maxSurge: 1`）配 `preStop: sleep 2` 实现零停机发布；
   - 拆分存活探针 `/healthz`（纯进程健康）与就绪探针 `/readyz`（含真实 PostgreSQL `SELECT 1` 探测）；
   - **不挂载任何重型共享业务 PVC**，仅挂受限内存/临时 `/tmp` `emptyDir`；ServiceAccount 仅授予最小权限（例如如需直读实时容器日志则只给 `pods/log` `get`，绝不给创建/删除工作负载权限）。
2. **`worker`（非阻塞水平触发调度器 Deployment）**：
   - 单副本（`strategy: Recreate`），启动前经 `initContainer` 自动执行 `alembic upgrade head`；
   - **水平触发（Level-Triggered）Reconcile Loop**：每轮循环依次执行「查询并调谐运行中 K8s `batch/v1 Job` 状态 → 清理孤儿 Job → 按全局并发上限与模型槽位（下推至 SQL 过滤）认领排队阶段并派发」；
   - **短事务铁律**：先在短事务内用 `FOR UPDATE SKIP LOCKED` 原子认领阶段，**释放事务后再调用 K8s API 提交 Job**；调谐每个运行中阶段时同样先在事务外拿完 K8s `V1JobStatus`（以此作为唯一运行态权威源），再开独立短事务回写数据库（无实质指标变化时跳过冗余写库）；预览预热等旁路动作放入有界线程池异步执行。
3. **原生 `batch/v1 Job` 与只读制品 Sidecar**：
   - 使用官方 `kubernetes` Python SDK 构造强类型 `V1Job`（`backoffLimit: 0` 由业务层控制阶段重试，`ttlSecondsAfterFinished: 3600` 自动清理历史 Pod），按各阶段真实负载分别校准 `requests/limits` 并配 `topologySpreadConstraints` 跨主机软打散；
   - 面对采用“临时兄弟目录 + 原子 `rename` 到目标目录”发布协议的下游 CLI，每次尝试指向独立的 `export-a<N>` 目标路径，Worker 只预建并挂载父目录，绝不预先建出目标目录占坑；
   - 大体积交付产物与审计图由贴近存储的**只读流式制品服务（Artifacts Server Sidecar）**暴露内部 HTTP 流接口，无状态 API 按需流式代理转发。

---

## 2. 容器安全基线、冷构建与 Staging Overlay 预演

1. **最小权限容器与只读根适配**：
   - 全部业务容器统一使用非 root 固定 UID/GID（如 `2000:2000`）、`runAsNonRoot: true`、`allowPrivilegeEscalation: false`、`readOnlyRootFilesystem: true`、`capabilities.drop: ["ALL"]`、`seccompProfile: RuntimeDefault`；
   - 只读根文件系统下需要写缓存的运行时（如编译内核缓存、CLI 家目录），挂载专用 `emptyDir` 并通过 `initContainer` 将镜像内预烘焙好的缓存拷贝进去，避免每次冷启动重编；
   - 挂载大容量共享 PVC 时设置 `fsGroupChangePolicy: OnRootMismatch`，防止每次 Pod 启动对海量历史文件递归 `chown` 卡死启动；
   - 配置显式 `NetworkPolicy` 入站白名单，只放行网关、CI Runner 与合法的下游 `/api/open/v1` 消费方 Pod。
2. **可复现多阶段冷构建 Dockerfile**：
   - 前端阶段 `npm ci` + `npm run build` 产出静态包；后端阶段 `uv sync --frozen --no-dev --no-editable` 产出确定性 `.venv`（开启 `UV_COMPILE_BYTECODE=1`）；先装重型系统/框架依赖再拷业务源码以最大化层缓存复用；
   - 严禁依赖宿主机预编产物或用 `|| true` 吞报错；构建收尾执行内联冒烟断言（`import` 全部核心入口、校验包版本等于 `APP_VERSION`、`alembic heads` 正常、`dist/index.html` 存在）。
3. **Staging Kustomize Overlay 与现网拓扑核对**：
   - 生产镜像版本与 `@sha256` 摘要统一锁在单一 `deploy/k8s/images.json`，由脚本同步刷新，严禁手改单个 YAML；
   - 建立 `deploy/k8s-staging/` Kustomize Overlay，隔离 `staging` 命名空间、专用存储子路径与并发配额；重构分支推送时自动构建并通过临时摘要注入部署 `staging`（不污染生产 `images.json`），部署脚本强制校验渲染后的 `namespace` 一致性防误刷生产；
   - 为 K8s 清单编写自动化契约单测（验证生产/Staging Kustomize 渲染通过、自托管 CI Runner 未混入业务资源列表、关键安全属性未退化）；
   - 将代码里看不出的集群连接方式、私仓网络边界、生产与 Staging 的端口/Secret 键名/共享盘读写模式差异沉淀进独立的集群运维文档，改配置前必先核对。

---

## 3. 极速全栈本地门禁模板（`.pre-commit-config.yaml`）

新开或重构 Web 仓库时，首日配齐本地 `pre-commit` + `pre-push` 钩子，把所有机械问题拦在本地提交前：

```yaml
default_install_hook_types: [pre-commit, pre-push]
default_stages: [pre-commit]

repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
        args: [--allow-multiple-documents]
      - id: check-toml
      - id: check-json
      - id: check-merge-conflict
      - id: check-added-large-files
        args: [--maxkb=1024]
      - id: detect-private-key

  - repo: local
    hooks:
      - id: uv-lock-check
        name: uv lock check
        entry: uv lock --directory backend --check
        language: system
        files: ^backend/(pyproject\.toml|uv\.lock)$
        pass_filenames: false

      - id: backend-ruff-and-ty
        name: backend ruff lint, format & ty typecheck
        entry: >-
          bash -c 'set -euo pipefail;
          uv run --directory backend --frozen ruff check src tests migrations;
          uv run --directory backend --frozen ruff format --check src tests migrations;
          uv run --directory backend --frozen ty check src'
        language: system
        files: ^backend/(src|tests|migrations)/.*\.py$
        pass_filenames: false

      - id: openapi-drift
        name: OpenAPI TypeScript contract zero-drift
        entry: >-
          bash -c 'set -euo pipefail;
          backend/.venv/bin/python scripts/export_openapi.py
          | frontend/node_modules/.bin/openapi-typescript -o /tmp/openapi-check.d.ts;
          diff -u frontend/src/generated/openapi.d.ts /tmp/openapi-check.d.ts'
        language: system
        files: ^backend/src/.*/(api/|schemas\.py$|main\.py$)
        pass_filenames: false

      - id: frontend-checks
        name: frontend oxlint, stylelint, oxfmt & tsc
        entry: npm --prefix frontend run check
        language: system
        files: ^frontend/(src|tests|vite\.config\.ts|tsconfig\.json|\.oxlintrc\.json|\.oxfmtrc\.json|stylelint\.config\.mjs)
        pass_filenames: false

      - id: k8s-image-and-shell-hygiene
        name: K8s image pin alignment & shell syntax
        entry: >-
          bash -c 'set -euo pipefail;
          backend/.venv/bin/python scripts/sync_k8s_images.py --check;
          bash -n scripts/*.sh .githooks/pre-push'
        language: system
        files: ^(deploy/k8s/|scripts/|\.githooks/|backend/pyproject\.toml$|frontend/package\.json$)
        pass_filenames: false

      - id: block-direct-push-main
        name: block direct push to main
        entry: .githooks/pre-push
        language: system
        stages: [pre-push]
        always_run: true
        pass_filenames: false

      - id: backend-fast-pytest
        name: backend real-PG fast suite
        entry: uv run --directory backend --frozen pytest -q
        language: system
        stages: [pre-push]
        always_run: true
        pass_filenames: false
```
