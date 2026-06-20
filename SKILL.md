---
name: maintain-execution-log
description: Maintain execution logs for handoff, debugging, and project continuity. Use when the user asks to create, read, update, append, or rely on an execution log, 接力日志, 开发日志, 复盘记录, or when a task should leave a reusable handoff record with changes, validation, deployment/restart status, and next steps.
---

# Maintain Execution Log

## Purpose

Keep a structured operational memory so that **any new AI session can read the top two sections and immediately understand the full project context, current status, and next steps** without parsing through all historical entries.

## Log Structure（三层结构，必须全部存在）

每个 EXECUTION_LOG.md 必须包含以下三层，缺任何一层都不合格：

### 第一层：项目全景（Project Overview）

放在文件最顶部，包含：

- **我们在做什么**：一两段话说明这个项目/智能体是什么、服务谁、解决什么问题
- **为什么要做 / 背景**：立项原因、关键决策、架构变更的动因
- **架构设计**：用 ASCII 流程图或简短列表展示系统各部分的关系（谁是大脑、谁是手脚、数据怎么流）。不要写大段文字描述，要一眼能看懂的图
- **关键约束**：不能做什么、边界在哪里、部署相关提醒

这一层平时不频繁改动，但遇到以下情况**必须同步更新**：

- **架构/技术路线重大变更**：比如从 LangGraph 切到 Hermes-first、从 regex 解析改为 LLM 判断，必须重写架构设计部分
- **产品方向调整**：比如从固定模板输出改为交互式 agent、从单智能体改为多智能体，必须更新“我们在做什么”
- **用户新增重要需求**：比如客户要求加新的处理形式、加新的输出类型、改交互方式，必须写进背景或约束
- **关键约束变化**：比如从“不做 skill 细化”变成“开始做 skill”，旧约束要更新不能留着误导

不更新项目全景 = 新 AI 进来看到的 big picture 是过时的，会做出错误判断。

### 第二层：当前状态（Current Status）

紧跟在项目全景下方，包含：

- **里程碑表**：用表格列出所有关键里程碑，标明 ✅ 完成 / 🔄 进行中 / ⬜ 未开始
- **下一步重点**：一两句话说明当前最该做的事

**每轮工作结束时必须更新这个区域。** 这是新 AI 最先看的地方，必须反映最新进度。

遇到以下情况还需要**调整里程碑表本身**（加行或改结构）：

- 用户新增了需求或功能方向 → 加对应的里程碑行
- 原定计划被砍掉或推迟 → 标注原因，不要悄悄删掉
- 阶段性目标完成，进入下一大阶段 → 更新阶段标题

### 第三层：详细日志（Detailed Entries）

倒序排列的具体工作记录。每条记录一轮工作的具体内容。

## Workflow

1. **接手时先读前两层。**
   - 读项目全景了解 big picture。
   - 读当前状态了解做到哪了。
   - 再看最近 2-3 条详细日志了解上一轮具体做了什么。
   - 不需要读全部历史条目。

2. **如果是新项目第一次写日志，先建三层结构。**
   - 不要直接写流水账条目。
   - 先写项目全景和当前状态，再写第一条详细日志。

3. **每轮工作结束时：**
   - 在详细日志区顶部插入新条目（倒序）。
   - **同时更新第二层的当前状态**（里程碑表和下一步重点）。
   - 如果项目方向有重大变化，也更新第一层。

4. **Record facts, not vibes.**
   - Include exact files changed, commands run, observed outputs, service restarts, API results, and remaining risks.
   - Do not paste secrets, tokens, full private payloads, or sensitive customer data.

## Entry Template

Use the local timezone. Prefer `CST` / `Asia/Shanghai` when applicable. Every heading must include time to at least minute precision; never write only the date.

```markdown
## YYYY-MM-DD HH:MM CST｜一句话说明本轮结果

### 背景

为什么做这件事（一两句话）。

### 实际完成

1. ...
2. ...

### 验收结果

1. `command`：结果摘要
2. 手动/接口验证：结果摘要

### 遗留 / 下一步

1. ...
```

## Current Status Template

```markdown
## 当前状态

**阶段：xxx（进行中 / 已完成）**

| 里程碑 | 状态 | 说明 |
|---|---|---|
| 第一个里程碑 | ✅ 完成 | 完成时间或备注 |
| 第二个里程碑 | 🔄 进行中 | 当前进度 |
| 第三个里程碑 | ⬜ 未开始 | 前置依赖 |

**下一步重点：** 一两句话说明当前最该做的事。
```

## Quality Rules

- **新 AI 读完前两层就能接手工作**，这是最重要的质量标准。如果做不到，说明概览区写得不够好。
- Keep each entry short enough to scan, but specific enough for a future agent to resume.
- Use absolute or workspace-relative paths consistently with the existing log.
- Preserve the existing language and formatting of the log.
- Keep entries in reverse chronological order: newest first, oldest last.
- Do not omit the time in new headings.
- Include failed commands when they affected the investigation.
- If a process was restarted, record how and whether it reconnected or became healthy.
- If tests were not run, say why and what should be run next.

## Common Pitfalls

- **只写流水账不写概览**：最常见的问题。新 AI 进来看到一堆条目但不知道项目全貌。每次写日志前先检查前两层是否存在且是否最新。
- **当前状态区过时**：做完了新东西但忘记更新里程碑表。每轮结束必须同步更新。
- Do not claim a bug is fixed just because tests pass; distinguish `已修复并重启`, `代码已改待部署`, and `待用户验证`.
- Do not bury the root cause. Put it in 背景 or 关键变化.
- Do not include `.env` secrets, tokens, or full customer documents.
