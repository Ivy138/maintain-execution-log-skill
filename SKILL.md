---
name: maintain-execution-log
description: Maintain single-file execution logs for agent handoff, debugging, project continuity, and multi-session work. Use when the user asks to create, read, update, append, or rely on an execution log, 接力日志, 开发日志, 复盘记录, or when a task should leave a reusable handoff record with rules, overview, tasks, recent logs, validation, risks, and next steps.
---

# Maintain Execution Log

## Purpose

Keep a structured operational memory so that **a new agent session can quickly inherit project context without loading the whole history into context**.

This skill is for long-running, vibe-coded, multi-session projects where:

- the current task depends on knowledge from previous sessions;
- forking or compacting preserves context but still needs manual management;
- agent teams need a shared task surface instead of unclear prompts;
- old context is useful, but loading all of it makes the session slower and noisier.

The execution log is the shared handoff layer. It should let a new agent read the rules, project overview, task list, and latest three log entries, then start useful work without asking the user to explain the project again.

## Required Single-File Structure

Each project should keep one `EXECUTION_LOG.md` with these four top-level sections, in this order:

```markdown
## 00_RULE｜接手规则
## 01_OVERVIEW｜项目概览
## 02_TASKS｜任务清单
## 03_LOGS｜执行日志
```

Missing any of these four sections means the log is incomplete.

### 00_RULE｜接手规则

This section defines how future agents should read and update the log.

It should include stable rules such as:

- read `00_RULE`, `01_OVERVIEW`, `02_TASKS`, then only the latest three entries in `03_LOGS`;
- if still confused after that, search or read older log entries as needed;
- default to appending new information instead of rewriting history;
- do not delete old log entries unless the user explicitly asks;
- do not claim work is done without evidence;
- do not write secrets, API keys, tokens, cookies, or full private payloads into the log.

Update this section only when the handoff protocol itself changes.

### 01_OVERVIEW｜项目概览

This section is the stable project map.

It should include:

- what the project or agent is;
- who it serves;
- why it exists;
- the current architecture or workflow shape;
- key files, systems, tools, or dependencies;
- safety boundaries and known constraints.

Use short paragraphs, tables, or ASCII diagrams. Do not turn this section into a chronological diary.

Update `01_OVERVIEW` only when there is a material project change, such as:

- major architecture or technical direction change;
- product direction change;
- new core workflow or output type;
- changed deployment/runtime boundary;
- changed safety or privacy constraint.

### 02_TASKS｜任务清单

This section is the current task surface.

It should include:

- active priorities;
- milestone or task table;
- blocked items and owners;
- next best action;
- deferred items that should not be forgotten.

Update `02_TASKS` when:

- a milestone is completed;
- a new major task is introduced;
- the plan changes materially;
- a blocker appears or is removed.

Do not update `02_TASKS` for every tiny execution detail. Those belong in `03_LOGS`.

### 03_LOGS｜执行日志

This section is the reverse-chronological work record.

Each new entry goes at the top of `03_LOGS`. Old entries should remain below it.

Use minute-precision local time in every entry heading:

```markdown
### YYYY-MM-DD HH:MM CST｜一句话说明本轮结果

#### 背景

为什么做这件事（一两句话）。

#### 实际完成

1. ...
2. ...

#### 验收结果

1. `command`：结果摘要
2. 手动/接口验证：结果摘要

#### 遗留 / 下一步

1. ...
```

## Workflow

### When Taking Over

1. Read `00_RULE｜接手规则`.
2. Read `01_OVERVIEW｜项目概览`.
3. Read `02_TASKS｜任务清单`.
4. Read only the latest three entries under `03_LOGS｜执行日志`.
5. If still confused, search or read older log entries targeted to the missing context.

Do not load the entire historical log by default.

### When Creating a New Log

Create the full four-section structure first:

1. `00_RULE｜接手规则`
2. `01_OVERVIEW｜项目概览`
3. `02_TASKS｜任务清单`
4. `03_LOGS｜执行日志`

Then add the first log entry under `03_LOGS`.

### When Finishing a Work Session

1. Add a new entry at the top of `03_LOGS`.
2. Update `02_TASKS` only if task status, priority, blocker, or next action changed.
3. Update `01_OVERVIEW` only if the project itself changed materially.
4. Update `00_RULE` only if the handoff protocol changed.

## Quality Rules

- A new agent should be able to read `00_RULE`, `01_OVERVIEW`, `02_TASKS`, and the latest three `03_LOGS` entries, then continue the work.
- Prefer adding current facts over rewriting old history.
- Keep logs factual: files changed, commands run, observed outputs, service restarts, API results, validation, risks, and next steps.
- Preserve existing language and formatting where possible.
- Keep `03_LOGS` in reverse chronological order.
- Do not omit minute-precision time in new log headings.
- Include failed commands when they affected the investigation.
- If a process was restarted, record how and whether it became healthy.
- If tests were not run, say why and what should be run next.
- Never paste secrets, tokens, cookies, full private documents, or unnecessary customer data.

## Common Pitfalls

- **只写流水账，不写接手面**：future agents still cannot inherit the project.
- **一上来读全量历史**：context gets heavy and noisy. Start with the four-section protocol and latest three entries.
- **任务清单过时**：new work is logged, but the actual next action remains stale.
- **概览区变成历史记录**：overview should be a stable map, not a diary.
- **伪造完成状态**：distinguish `已修复并重启`, `代码已改待部署`, `待用户验证`, and `仅完成调查`.
