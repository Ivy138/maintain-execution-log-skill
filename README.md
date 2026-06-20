# Maintain Execution Log Skill

A Codex/agent skill for maintaining a single-file execution log that works as a shared handoff layer across sessions, forks, compacted contexts, and agent teams.

This skill is designed for the common problem in vibe coding: one session has useful project context, but carrying all of it forward makes the next session slower and noisier. Forking and compacting help, but they still require manual management. Multi-agent task distribution also fails when the shared context and task surface are unclear.

The fix is a disciplined `EXECUTION_LOG.md`: one file, four stable sections, and a rule that new agents read the front matter plus the latest three work entries before acting.

## What This Skill Enforces

Every `EXECUTION_LOG.md` should use this top-level structure:

```markdown
## 00_RULE｜接手规则
## 01_OVERVIEW｜项目概览
## 02_TASKS｜任务清单
## 03_LOGS｜执行日志
```

The intended reading path is:

1. Read `00_RULE`.
2. Read `01_OVERVIEW`.
3. Read `02_TASKS`.
4. Read the latest three entries in `03_LOGS`.
5. Search older logs only if the current task still needs more context.

## Section Roles

- `00_RULE｜接手规则`: stable handoff protocol for future agents.
- `01_OVERVIEW｜项目概览`: project map, background, architecture, constraints, and key files.
- `02_TASKS｜任务清单`: active priorities, milestones, blockers, owners, and next actions.
- `03_LOGS｜执行日志`: reverse-chronological work records with evidence, validation, risks, and next steps.

## How To Use

Copy `SKILL.md` into your agent skill folder, usually something like:

```bash
~/.agents/skills/maintain-execution-log/SKILL.md
```

Then ask your agent to use it when creating, reading, or updating:

- `EXECUTION_LOG.md`
- handoff logs
- debugging logs
- project continuity logs
- 接力日志 / 开发日志 / 复盘记录

## Recommended Prompt

```text
Use the maintain-execution-log skill. Read 00_RULE, 01_OVERVIEW, 02_TASKS, and the latest 3 entries in 03_LOGS before working. After finishing, update 03_LOGS and only update overview/tasks if the project changed materially.
```

## Update Rules

- Add each new work record to the top of `03_LOGS`.
- Update `02_TASKS` when priorities, milestones, blockers, or next actions change.
- Update `01_OVERVIEW` only when the project architecture, product direction, core workflow, or constraints materially change.
- Update `00_RULE` only when the handoff protocol itself changes.
- Do not write secrets, tokens, cookies, or full private payloads into the log.

## Why It Matters

Most project logs fail because they only record history. This skill makes the log operational: it becomes the new-session entrypoint, the task coordination surface, and the debugging trail.

Good execution logs reduce repeated explanation, lower delivery risk, and keep reality visible.

## License

MIT
