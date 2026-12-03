# wadu_skill

把 **Wadu（QiangyuChen1）** 在实战中沉淀的工程思维、现代全栈架构、数据库与云原生洁癖、排障提速套路与交付纪律，拆分为一套**模块化、按需渐进加载的 Agent Skills 集合**。

采用多 Skill 架构设计：日常轻量问答只挂载核心沟通与第一性原理心法，进入 **Web 全栈重构、线上排障提速、Git 叠栈与发版** 等专项领域时再按需激活对应技能，既保持规则纯粹正交，又节省上下文窗口，后续也可直接在 `skills/` 下继续横向扩充新领域技能。

---

## 技能矩阵（Skills Matrix）

| Skill 名称 | 负责领域 | 核心能力与触发场景 |
| --- | --- | --- |
| **`wadu`** | 核心心法与架构评审 | 大白话结论先行、生活化类比与可直接转发的跨团队协作文案；反迎合客观评审（无问题直说无问题、误判当场撤回）；第一性原理四把尺子、跨系统数据边界与核心资产护盘 |
| **`wadu-web`** | Web 全栈、PostgreSQL 与无状态 K8s | 垂直领域单向切片（零无调用方兼容垫片、隔离 `/api/internal` 与 `/api/open`）；边界强类型收口与表驱动状态机；真实 PostgreSQL 16 唯一运行时（禁 SQLite 假库分支、部分唯一索引 + 行锁、幂等单事务迁移）；OpenAPI 契约派生零漂移、TanStack Query、原生 CSS `@layer`、双主题自动截图验收；无状态 API + 短事务 K8s `batch/v1 Job` Reconcile 调度、Staging Overlay 与极速 `pre-commit` 全栈门禁 |
| **`wadu-debug-perf`** | 只读排障与零降档提速 | 只读排障五步法（钉死 Git 时间线、单次合并探测、最小复现抓包、致命欠费错零重试熔断）；锁死画质与最高档 Agent 推理强度（`max`）零妥协，基于真实轨迹做耗时拆解与零损工程提速 |
| **`wadu-workflow`** | Git 叠栈、测试瘦身与 CI/发布 | 多会话 `git worktree` 零污染、大改动拆 Stacked PRs；按需精准验证与诚实汇报；清理废旧测试、测试交叉去重与 CI 并行；渐进式仓库文档（精简 `AGENTS.md` + 独立 `CODING_STANDARDS.md` / 运维手册）与严禁擅自打 `vX.Y.Z` Tag 的发版纪律 |

---

## 目录结构

```text
wadu_skill/
├── README.md
├── LICENSE
└── skills/
    ├── wadu/                                        # 核心结对心法与第一性原理评审
    │   ├── SKILL.md
    │   └── references/
    │       ├── first-principles-and-boundaries.md   # 第一性原理尺子、跨系统边界与 7 项评审清单
    │       └── voice-and-examples.md                # 语气校准：普通 AI vs Wadu 模式实战对照
    ├── wadu-web/                                    # 现代 Web 全栈、真 PG 约束与无状态 K8s 开发
    │   ├── SKILL.md
    │   └── references/
    │       ├── backend-and-postgres.md              # 垂直切片、强类型/表驱动、真 PG 部分唯一索引与幂等迁移
    │       ├── frontend-and-ux.md                   # OpenAPI 派生、TanStack Query、@layer 样式与双主题截图验收
    │       └── k8s-and-guardrails.md                # 无状态 API + Reconcile Worker、安全基线、Staging 与 pre-commit 模板
    ├── wadu-debug-perf/                             # 只读排障与零降档性能优化
    │   ├── SKILL.md
    │   └── references/
    │       └── playbooks.md                         # 只读排障五步法与实测轨迹零损提速清单
    └── wadu-workflow/                               # Git 隔离/叠栈、测试洁癖与 CI/CD 发版纪律
        ├── SKILL.md
        └── references/
            └── git-ci-and-release.md                # Worktree/叠栈 PR、按需验证、测试/CI 瘦身、渐进文档与发版门禁
```

---

## 快速安装

### 方式一：`npx skills`（支持 Codex / Claude Code / Antigravity / Cursor 等）

```bash
# 一键安装仓库内全部技能
npx skills add QiangyuChen1/wadu_skill

# 或者按需只安装某一个专项技能（例如只装 Web 全栈开发技能）
npx skills add QiangyuChen1/wadu_skill --skill wadu-web
```

### 方式二：手动克隆拷贝到对应 Agent 的 Skills 目录

```bash
git clone https://github.com/QiangyuChen1/wadu_skill.git /tmp/wadu_skill

# Antigravity（当前项目生效：装全部，或只拷 skills/wadu-web）
mkdir -p .agents/skills && cp -r /tmp/wadu_skill/skills/* .agents/skills/

# Antigravity（全局生效）
mkdir -p ~/.gemini/config/skills && cp -r /tmp/wadu_skill/skills/* ~/.gemini/config/skills/

# Claude Code（项目生效）
mkdir -p .claude/skills && cp -r /tmp/wadu_skill/skills/* .claude/skills/

# Codex（全局生效）
mkdir -p ~/.codex/skills && cp -r /tmp/wadu_skill/skills/* ~/.codex/skills/
```

---

## 使用示例

装载后既可根据任务语义自动按需激活，也可在对话中直接点名：

- **Web 全栈重构（`wadu-web`）**：「按 `wadu-web` 标准重构这个后端和前端，砍掉 SQLite 兼容分支，上真 PG 部分唯一索引、OpenAPI 类型生成、无状态 API + K8s Job Reconciler 和本地 `pre-commit` 门禁」
- **排障与零降档提速（`wadu-debug-perf`）**：「用 `wadu-debug-perf` 只读剖析一下这个任务为什么慢，在不降画质和 Agent 档位的前提下给提速方案」
- **核心评审与跨团队沟通（`wadu`）**：「按 `wadu` 的第一性原理审一遍这份设计，没问题别硬凑；顺便把跨团队存储卡点翻译成可直接转发的人话文案」
- **叠栈开发与测试/CI 治理（`wadu-workflow`）**：「按 `wadu-workflow` 习惯开独立 worktree 把这次大改拆成 Stacked PR，顺手清掉未纳管的废旧测试并精简 `AGENTS.md`」

---

## License

MIT © QiangyuChen1
