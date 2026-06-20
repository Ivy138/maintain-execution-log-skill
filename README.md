# Maintain Execution Log Skill

A small Codex/agent skill for maintaining project execution logs that stay useful across handoffs, debugging sessions, and long-running delivery work.

The core idea is simple: an execution log should not be a pile of diary entries. It should let a new AI or teammate read the top two sections and immediately understand:

- what the project is;
- what the current status is;
- what changed recently;
- what is safe, risky, blocked, or still pending.

## What This Skill Enforces

Every `EXECUTION_LOG.md` should have three layers:

1. **Project Overview**
   - What the project is.
   - Why it exists.
   - How the system is shaped.
   - Key constraints and boundaries.

2. **Current Status**
   - Milestone table.
   - Current phase.
   - The next most important step.

3. **Detailed Entries**
   - Reverse chronological work records.
   - Exact files changed, commands run, validation results, restarts, risks, and next steps.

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
Use the maintain-execution-log skill. Read the current EXECUTION_LOG first, complete the task, then update the log with current status, validation, risks, and next steps.
```

## Why It Matters

Most project logs fail because they only record history. This skill makes the log operational: it becomes the handoff surface, the debugging trail, and the next-agent entrypoint.

Good execution logs reduce repeated explanation, lower delivery risk, and keep reality visible.

## License

MIT
