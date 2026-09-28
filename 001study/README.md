---
title: study001 目录索引
type: index
last_updated: 2026-09-28
---

# study001 — Hermes Agent 源码探索 + 面试作品集

> **一句话定位**：深度阅读 Hermes Agent 源码，把收获沉淀成可面试展示的设计文档与主题笔记。
> 
> **副产物**：沉淀出一套"好做的 Hermes Issue"识别方法（见 `task001-state.json` 状态机 + `What-is-a-good-hermes-issue.md` 规则）。

---

## 🎯 面试作品（核心）

**`finish-design/`** — 5 章完整设计文档，独立成品。面试场景下**直接给面试官看这一份**。

| # | 章节 | 主题 |
|---|---|---|
| 1 | 第1章-执行引擎.md | Hermes 的 Agent 执行引擎怎么设计的 |
| 2 | 第2章-记忆管理.md | Memory 系统：Skill / Memory / Profile 怎么协作 |
| 3 | 第3章-AX-GRAPH.md | AX-GRAPH 设计方案 |
| 4 | 第4章-开源认知.md | 对开源 AI Agent 生态的认知 |
| 5 | 第5章-产品体验.md | 产品体验层面的判断与取舍 |

---

## 📚 备考笔记（按主题索引）

按主题看——而不是按文件名。每个主题下列出**该主题下所有相关文档**（主文 / 速查 / 走读卡 / 字典 等不同视角），按需取用。

### ① Agent 核心循环
**主文**
- `lesson1-agent-loop.md` — 第 1 课精读（386 行，最详细）
- `lesson1-agent-core-loop-quick-ref.md` — 速查版（72 行）

**走读卡（follow code path）**
- `walkthrough-0-cli-vs-main.md` — cli.py 与 hermes_cli/main.py 的关系
- `walkthrough-3-cli-core-loop.md` — CLI 主核心 + 核心 Loop
- `walkthrough-3.1-cli-map.md` — cli.py 无痛阅读地图（298 函数三分类）
- `walkthrough-4-tool-dispatch.md` — tool_call 完整旅程

**深度分析**
- `hermes-从注释中-conversation-loop-analysis.md` — 对话循环核心机制技术分析
- `report-run-conversation-why-5000-lines.md` — run_conversation 为什么写 5194 行

### ② Tool 系统
- `teach-3-tool-system.md` — 工具系统教学（自发现到安全执行）
- `walkthrough-4-tool-dispatch.md`（同上引用）

### ③ Plugin / 插件系统
- `teach-4-plugin-system.md` — 插件系统教学

### ④ Cron 定时调度
- `teach-5-cron-scheduler.md` — Cron 调度器教学
- `issue-12-79623-cron-session-provenance.md` — Cron 会话溯源问题
- `issue-note-84667-cron-skill-loading.md` — Cron 加载 Skill 失败的本地验证

### ⑤ Gateway 多平台通道
- `teach-6-gateway.md` — Gateway 教学
- `tui-alias-port-总结报告.md` — TUI alias 移植总结（kimi #3158 移植）

### ⑥ Skills & Memory
- `teach-7-skills-memory.md` — Skills 与 Memory 教学
- `walkthrough-1-skill-loading.md` — Skill 加载链路走读
- `walkthrough-2-skill-frontmatter.md` — Skill frontmatter 解析走读
- `hermes-skill-memory-data-structures.md` — Skills & Memory 数据结构字典
- `hermes-core-data-structures.md` — 核心数据结构字典
- `hermes-core-methods-dictionary.md` — 核心方法参数字典

### ⑦ 数据结构 / 架构字典
- `hermes-core-data-structures.md`
- `hermes-core-methods-dictionary.md`
- `hermes-skill-memory-data-structures.md`
- `hermes-macro-architecture.md` — Hermes 源码宏观架构（最全）
- `hermes-class-design-assessment.md` — 类设计质量评估

### ⑧ Issue 分析（候选池 + 复盘）
**当前候选**
- `user-stories-1-candidate-issues.md` — 候选 Issue 的人话版（2026-08-15）
- `issue-user-stories.md` — Issue 用户故事存档（2026-08-14）

**具体 Issue 案例**
- `issue-8-75130-symlink-skills-slim.md` — #75130 symlink 安装 skill 问题
- `issue-12-79623-cron-session-provenance.md`（见 Cron）
- `issue-note-84667-cron-skill-loading.md`（见 Cron）

**归档 Issue**（`archived-issues/`）
- `issue-9-75461-interrupt-log-secrets.md`
- `issue-10-76255-openai-api-reasoning-effort.md`
- `issue-11-76196-kanban-archive-guard.md`

### ⑨ ReadCode 方法论
- `ReadCode-1-how-to-read-code.md` — 代码阅读方法论
- `ReadCode-1-godfile-is-too-long.md` — Godfile 阅读经验
- `ReadCode-2-nav-cli-query-flow-slim.md` — CLI 查询流程导航

---

## 🔬 单点教学（teach-12~19，从 Issue 派生的设计补丁）

这 8 篇**不是系统教程**，而是 study001 中后期（08-19 后）从真实 issue 复盘里提炼出的单点设计教训。建议作为「查问题时的参考」，而不是顺序阅读。

| 编号 | 主题 |
|---|---|
| `teach-12-iteration-budget.md` | iteration budget —— agent 循环的"体力值" |
| `teach-13-message-repair.md` | 消息防呆：请求前的最后一道体检 |
| `teach-14-context-engine-lifecycle.md` | /resume 与 /branch 漏掉 context engine |
| `teach-15-compaction-progress-gate.md` | 压缩"完成通知"绕过 progress_notices 开关 |
| `teach-16-issue-premise-verification.md` | 怎么「证伪」一个 issue |
| `teach-17-length-continuation-counter.md` | 两个计数器一个复位一个不复位 |
| `teach-18-config-type-contract.md` | 配置「类型契约」断裂 |
| `teach-19-concurrent-start-gate.md` | 并发工具执行的"开始顺序门" |

---

## 🧪 Demo & 脚本

| 路径 | 说明 |
|---|---|
| `demo-kanban/` | Kanban 系统最小可运行 demo（README + 3 个 py + SQLite db） |
| `demo-skill-load/` | Skill 加载链路最小 demo（README + 1 个 py） |
| `demo-agent-core-loop-minimal.py` | Agent 核心循环最小化 demo |
| `demo-human-in-loop.py` | Human-in-the-loop demo |
| `scripts/` | 任务001 cron 的离线脚本（claimcheck/scan/tick*/update_state，未清理） |

---

## 📦 报告 / 总结

> ⚠️ 压缩主题有 3 篇内容**大量重叠**——读 `hermes-context-compression-原理.md` 即可，另外两篇是过程中的快照。

| 路径 | 说明 |
|---|---|
| `report-1-architecture_overview.md` | Report 1：整体架构概览 |
| `report-2-deep_dive_agent.md` | Report 2：Agent 内部架构深度分析 |
| `report-2-ext-memory-manager-deep-dive.md` | 记忆管理器深度解析 |
| `hermes-context-compression-原理.md` | 上下文压缩原理（**推荐优先读这**）|
| `hermes-compression-source-map.md` | 上下文压缩源码地图 |
| `hermes-concurrency-isolation-report.md` | 并发与任务隔离机制调查 |
| `hermes-cwd-tracking-report.md` | cwd 跟踪机制调查 |
| `hermes-godfile-refactor-20260709.md` | 2026 7~9 月 god-file 重构风暴记录 |

---

## 🗂️ 临时材料

- **`misc/`** — 单次会话总结、临时提示词、工具教程（拼错的 `dubug` 也在这）
- `task001-state.json` — 任务001 状态机（cron tick 用，目前 awaiting_answer=true 暂停中）

---

## 📌 文件命名约定（速查）

| 前缀 | 含义 |
|---|---|
| `teach-N-*` | 教学文档（N 为编号，1~7 是系统主题，12~19 是 issue 派生补丁） |
| `walkthrough-N-*` | 走读卡（跟着代码路径读） |
| `ReadCode-N-*` | 阅读方法论 |
| `report-N-*` | 阶段性总结报告 |
| `hermes-*` | 主题研究 / 字典 |
| `issue-N-*` | 单个 Issue 案例分析 |
| `lessonN-*` | 精读课程（lesson1 = Agent 核心循环） |
| `user-stories-*` | 用户故事集 |
| `archived-issues/` | 已归档/已撞车的 Issue |