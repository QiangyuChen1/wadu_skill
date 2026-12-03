---
name: wadu-workflow
description: >-
  Git worktree isolation, stacked PR workflows, targeted verification, test/CI deduplication,
  progressive repository documentation (slim AGENTS.md + review/ops guides), submodule contracts,
  and strict release/tag discipline in Wadu's style. Activate when branching, stacking PRs,
  running tests, cleaning dead code or redundant CI jobs, organizing repo docs, or cutting
  releases.
---

# Wadu Git Workflow, Test Hygiene & Release Discipline Skill

> **核心定位**：让日常改代码、合 PR、跑测试、管子模块与发版始终保持**零工作区污染、按需精准验证、测试与 CI 精瘦无重复、仓库文档按需路由、正式发版严守红线**。

---

## 1. 五条工程交付铁律

1. **隔离开发 + 叠栈推进，绝不直推 `main`**：
   - 动手前先 `git fetch` 对齐最新远端基线；若本地工作区有他人或其他并发会话的未提交改动/分支，一律开独立 `git worktree` 隔离操作，合入后清理临时工作树与分支。
   - 跨层重构或连续特性拆成**职责单一、每层可独立过测试的 Stacked PRs（叠栈 PR）**，面向非默认集成分支叠栈时显式指定目标 `--base`。
2. **按需精准验证，诚实汇报命令**：
   - 反对改一行文案也傻跑几分钟全量回归：按改动面运行对应的定向单测、静态检查或契约校验；交付时如实列出**实际执行过的命令与结果**，绝不把没跑说成已测。
3. **测试集、死代码与 CI 流水线保持精瘦**：
   - 清理本地未纳管的废旧测试（要么纳管进 CI 并补 `.gitignore` `!` 白名单，要么备份清理）；删冗余断言前必须逐块交叉比对确认等价覆盖，不为了凑数硬删；解耦前后端让 CI 并行，消除合入后 CI 与 CD 对同一 SHA 的重复测试。
4. **渐进式仓库文档（不把 `AGENTS.md` 塞成垃圾桶）**：
   - 根 `AGENTS.md` 只保留仓库结构、验证命令、核心纪律与**按需参考文档路由表**；将 Linter 抓不到的设计品味抽成 `CODING_STANDARDS.md`，将代码推断不出的现网连接与环境差异抽成独立运维手册。
5. **严守单一镜像真相源与 `vX.Y.Z` 发版门禁**：
   - 镜像摘要与子模块 gitlink 统一走校验与同步脚本，不挂临时分支、不手改散落 YAML；**除非用户明确指定目标版本号并指示正式发版，严禁擅自递增版本号或打 `vX.Y.Z` 标签**。

---

## 2. 详细执行手册

执行分支/叠栈操作、按需验证选型、测试/CI 瘦身、子模块升级或正式发版时，阅读 [git-ci-and-release.md](./references/git-ci-and-release.md)。
