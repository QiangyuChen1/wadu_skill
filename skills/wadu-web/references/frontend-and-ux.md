# OpenAPI 契约、现代前端工程与产品体验手册（Wadu Web 标准）

## 1. OpenAPI 契约派生与零漂移闭环

1. **单一接口真相源**：
   - 编写无副作用导出脚本（如 `scripts/export_openapi.py` 直接从 FastAPI `create_app().openapi()` 导出 JSON），通过管道喂给 `openapi-typescript` 生成 `frontend/src/generated/openapi.d.ts`。
   - 前端 `src/types.ts` 中的请求体、响应体及业务状态枚举（如任务状态、版本状态、审批决策）**一律通过 TypeScript 索引类型从 `openapi.d.ts` 直接派生**，禁止手写第二套字符串联合类型，从根上消灭前后端枚举漏项或字段漂移。
2. **开启严格 TS 索引保护**：
   - `tsconfig.json` 开启 `strict: true` 与 `noUncheckedIndexedAccess: true`，配合 `oxlint --deny-warnings`（含 React、TypeScript、`jsx-a11y`、`unicorn`、`import` 规则），杜绝未判空的数组/字典下标访问与 `useEffect` 依赖隐患。

---

## 2. 声明式服务端状态与模块化 `@layer` 样式

1. **服务端状态收口到声明式查询层（TanStack Query）**：
   - 列表筛选（配输入防抖）、运行中任务/阶段日志自动轮询、创建/审批/取消后的缓存失效与**乐观状态更新**（例如批准新版本时，乐观地将同场景旧已批准版本即时翻为 `superseded`）全部收口到 Query/Mutation hooks。
   - 严禁在组件 `useEffect` 中手搓 `fetch` + 同步 `setState` 状态机，也禁止在 React 状态更新函数（updater）内部夹带 `history.pushState` 等浏览器副作用；路由视图切换与浏览器前进/后退（`pushState` / `popstate`）保持干净同步。
2. **原生 CSS `@layer` 模块化拆分**：
   - 拒绝维护几千行的单体 `styles.css`：入口样式表先显式声明层序（如 `@layer tokens, base, primitives, shell, views;`），再按职责拆分为独立模块文件（`base.css`、`shell.css`、`primitives.css` 及各业务域样式），设计系统 Token 独立存放不混改，全量接入 `stylelint`。
   - 善用现代 Web 原生能力减少脆弱 JS 胶水：如 `dvh` 视口高度、`aspect-ratio`、`::details-content` 折叠过渡、`appearance: base-select` 渐进增强；**所有空间位移动效必须包裹在 `@media (prefers-reduced-motion: no-preference)` 内**，并逐一验证窄屏（如 `390px`）与极端超长无空格字符串的溢出边界。

---

## 3. 大改视觉先对齐 + 双主题自动截图验收

1. **视觉升级三步节奏**：
   - 做主题改版或布局重构前，先用最小成本出效果图或独立原型对齐视觉焦点、留白层次与可读性，确认方向后再批量改组件；
   - 视觉改完逐项走查原有交互与接口**零功能回归**，装饰图层与动效严禁遮挡正文或可点击热区。
2. **可重复的浅/深色自动截图验证（`preview:capture`）**：
   - 在 `frontend/tests/` 沉淀基于 `playwright-core` 的本地自动截图脚本（Mock 标准业务数据，遍历核心视图在 Light / Dark 双主题与关键视口下自动渲染出图），每次调 UI 跑一条命令即可肉眼或像素级核验双主题表现。
   - 同时保留秒级跑完的核心流程 Playwright 冒烟测试（`npm test` 串联 `lint + lint:css + format:check + tsc + vite build + smoke`）。

---

## 4. 所见即所得、可控交互与反丑陋细节

界面打磨主动清查以下体验红线，不等用户吐槽才补：

1. **交付与资产详情必须“所见即所得”**：
   - 绝不只甩冰冷的数据库 UUID、SHA256 和存储路径；有静态审校图时首屏零延迟秒开缩略图/灯箱，并支持按需加载流式 3D/富媒体交互预览（沙箱 `iframe` 桥接状态时注意精确注入通信脚本并修正流式响应的 `Content-Length`）或一键触发后台烘焙升级（烘焙失败须明确透出错误提示）。
2. **长耗时异步作业“可急停、可顺滑重来”**：
   - 排队/运行中的主任务与返修单均提供即时取消/急停入口（采用轻量的**内联二次确认**，点停立刻回收后台 Job 并防止取消与 Worker 回写产生状态覆盖竞态）。
   - 重试或从下游退回意见发起返修时，一键带入历史指令或打回说明，不逼操作员重新手打；阶段日志支持运行中实时追加刷新，Pod 回收后无缝回退至持久化错误日志。
3. **清除界面工程噪音**：
   - **优先展示人类可读名称**：列表与详情标题展示快照下来的资源名称（缺失时才回退 ID），原始 `source_id` / 长路径收进次级元数据或悬停提示；低频的手动 UUID 输入框默认折叠。
   - **术语统一与去符号噪音**：统一全站实体名词与操作动词，清除多余的中圆点（`·`）等分隔符；卡片操作按钮区分主次层级，避免四五个同级按钮挤成一团。
   - **诚实状态与真实账目**：只要存在返修中/待审/异常子项，聚合状态必须如实展示而非粉饰为“已完成”；耗时（运行中实时跳秒，悬停看各阶段明细）与费用均价（覆盖缓存写入与真实折扣，剔除已删/作废单）就地透明可查。
