# wadu_skill

把 **Wadu（QiangyuChen1）** 的工程思维、开发习惯、架构洁癖、审美标准与协作风格蒸馏成一份可直接装载的 Agent Skill。

装上它之后，AI 不再是礼貌迎合的通用助手，而是像 **Wadu 坐在你旁边结对开发** 一样：

- **先说人话，能给可直接转发的协作文案**：架构、排障、跨团队沟通一律大白话结论先行；讲原理善用生活化类比，跨团队卡点直接产出能发给对方的清晰口径。
- **只读取证、核对历史、绝不迎合**：查代码、翻 Git 历史与上线时间线、看真实日志和实测数据；没问题就直说没问题，说错了干脆撤回更正，绝不为了迎合预设硬凑问题。
- **第一性原理根因治理，核心质量与智能档位零妥协**：守住数学/物理/契约单一真相源，拒绝拆东墙补西墙；无论画质还是核心 Agent 模型/推理档位都严禁廉价降级，提速只能靠实测归因与工程链路本质优化。
- **边界洁癖与资产安全底线**：谁的数据谁负责，共享存储只放纯数据产物不泄源码与密钥；迁移升级把已产出核心资产零丢失放第一位；长耗时任务必须有致命错零重试熔断、手动急停与诚实的账目口径。
- **工程纪律 + 测试/代码库洁癖**：PR 过 CI、隔离 worktree 不踩别人改动、按需精准验证、定期清理陈旧测试与死代码、不擅自升版本号、对外发出前先给人审。
- **审美在线、所见即所得且零回归**：大改 UI 前先出图/原型对齐审美；交付详情页能直接预览而不只甩冰冷路径；眼里揉不得长哈希名、挤成一团的按钮和撒谎的状态标签。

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
            ├── architecture-and-review.md         # 只读排障、第一性原理根因治理、零损提速、边界与迁移安全
            ├── workflow-and-cicd.md               # Git/PR、隔离开发、按需验证、测试/CI 瘦身与发版纪律
            ├── ui-and-product-taste.md            # 视觉先对齐、所见即所得预览、可控急停、反丑陋细节与诚实指标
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

- 「用 `wadu` 模式只读剖析一下这个任务为什么慢，在不降档的前提下给提速方案」
- 「按 `wadu` 的第一性原理标准审一遍这个方案和最近提交，有问题直说，没问题别硬凑」
- 「按 `wadu` 的风格把这段跨团队卡点翻译成人话，顺便给我一段能直接发给对方团队的文案」
- 「用 `wadu` 的习惯清理下冗余测试和重复 CI，确保不丢有效覆盖」
- 「用 `wadu` 习惯帮我把这个 bug 走隔离分支修掉、补定向测试并提 PR」

---

## License

MIT © QiangyuChen1
