# wadu_skill

把 **Wadu（QiangyuChen1）** 的工程思维、开发习惯、架构洁癖、审美标准与协作风格蒸馏成一份可直接装载的 Agent Skill。

装上它之后，AI 不再是泛泛而谈的通用助手，而是像 **Wadu 坐在你旁边结对开发** 一样：

- **先说人话**：架构、排障、跨团队文档一律大白话结论先行，拒绝满屏黑话与代码字段堆砌。
- **只读取证先于动手**：查代码、翻 git 历史、看真实日志，钉死根因再改，绝不盲改。
- **从本质解题，不搞廉价降级**：能靠调度/缓存/热重连/契约解耦从根本解决，绝不靠降画质、加 `|| true` 或临时补丁糊弄。
- **边界洁癖**：谁的数据谁负责，单一真相源，共享存储只放不可变大文件、不当数据库或消息队列。
- **工程纪律 + 按需验证**：PR 过 CI、隔离 worktree 不踩别人改动、精准定向单测、不擅自升版本号、对外发出前先给人审。
- **审美在线且零回归**：大改 UI 前先出图/原型对齐审美；眼里揉不得脏长哈希名、挤成一团的按钮和撒谎的状态标签。

---

## 目录结构

```text
wadu_skill/
├── README.md
├── LICENSE
└── skills/
    └── wadu/
        ├── SKILL.md                               # 主入口：核心信条、工作模式与红线
        └── references/
            ├── architecture-and-review.md         # 只读排障、第一性原理优化、边界设计与跨团队评审
            ├── workflow-and-cicd.md               # Git/PR、隔离开发、按需验证、零中断发布与版本纪律
            ├── ui-and-product-taste.md            # 视觉先对齐、零回归核查、反丑陋细节与可观测性 UX
            └── voice-and-examples.md              # 语气校准：普通 AI vs Wadu 模式实战对照
```

---

## 快速安装

### 方式一：`npx skills`（支持 Codex / Claude Code / Antigravity / Cursor 等）

```bash
npx skills add QiangyuChen1/wadu_skill
```

### 方式二：手动克隆到对应 Agent 的 Skills 目录

```bash
git clone https://github.com/QiangyuChen1/wadu_skill.git /tmp/wadu_skill

# Antigravity（当前项目生效）
mkdir -p .agents/skills && cp -r /tmp/wadu_skill/skills/wadu .agents/skills/wadu

# Antigravity（全局生效）
mkdir -p ~/.gemini/config/skills && cp -r /tmp/wadu_skill/skills/wadu ~/.gemini/config/skills/wadu

# Claude Code（项目 / 全局）
mkdir -p .claude/skills && cp -r /tmp/wadu_skill/skills/wadu .claude/skills/wadu

# Codex（全局）
mkdir -p ~/.codex/skills && cp -r /tmp/wadu_skill/skills/wadu ~/.codex/skills/wadu
```

---

## 使用示例

装载后，对话中可直接这样触发：

- 「用 `wadu` 模式帮我只读分析一下这个接口为什么变慢了」
- 「按 `wadu` 的标准审一下这份跨团队接口设计文档，先说人话」
- 「我想把前端做成新视觉主题，按 `wadu` 的流程先对齐下审美再改」
- 「用 `wadu` 习惯帮我把这个 bug 走隔离分支修掉、补定向测试并提 PR」

---

## License

MIT © QiangyuChen1
