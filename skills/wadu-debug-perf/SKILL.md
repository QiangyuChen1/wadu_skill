---
name: wadu-debug-perf
description: >-
  Read-only root-cause debugging and zero-downgrade performance profiling in Wadu's style.
  Activate when diagnosing production or local errors, investigating regressions across Git timelines,
  profiling slow tasks or Agent pipelines from real rollout traces, eliminating retry storms,
  or optimizing latency and cost without downgrading rendering quality or Agent model/reasoning
  effort.
---

# Wadu Read-Only Debugging & Zero-Downgrade Performance Skill

> **核心定位**：遇到线上报错、回归故障或耗时变慢时，**默认先做只读取证与真实轨迹剖析**——先钉死版本时间线与因果链再动代码，对画质与核心 Agent 最高推理档位绝不妥协，靠打掉真正的大头实现零损提速。

---

## 1. 核心纪律

1. **取证先于动手，不朝旧版本开药方**：
   - 先查 `git log`、发布时间与任务运行时的版本指纹，确认不是在看已修复旧版本的历史日志；
   - 合并只读探测命令一次性拿齐日志、状态、指标与轨迹，不来回碎步折腾；不确定协议或网关行为时，直接用最小复现实验抓包钉死。
2. **严分致命错误与瞬时抖动**：
   - 欠费、配额耗尽、Key 失效（`401`/`402`/`403`）必须**零重试立即熔断止损**，严禁混进瞬时限流（`429`）或网络波动的重试循环里白烧钱；禁止吞掉底层真实报错换模糊通用提示。
3. **核心画质与最高智能档位零妥协**：
   - **严禁以“提速、降本、场景简单”为由建议降分辨率/采样，或将核心 Agent 模型与推理强度（如 `effort="max"`）调低**。
   - 优化前必须拉真实运行轨迹做分阶段耗时拆解与回归拟合，只打占比高且零损的工程大头（串行往返、全量历史重传、缺少增量工具、重复编译/分解），并用同口径前后 A/B 复测。

---

## 2. 实战手册

执行排障或性能剖析时，阅读 [playbooks.md](./references/playbooks.md) 获取完整的**只读排障五步法**与**零降档性能归因清单**。
