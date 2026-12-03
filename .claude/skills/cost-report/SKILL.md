---
name: cost-report
description: "Report session cost, subagent spawns, and blocked model overrides."
argument-hint: "optional: session id or date range"
context: fork
agent: general-purpose
model: haiku
background: false
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, Bash
---

The task is: $ARGUMENTS

If `scripts/claude_usage/report.py` exists, run it with `python scripts/claude_usage/report.py` and summarise its output. Otherwise, read the session transcript and its `subagents/` folder under `~/.claude/projects/<project>/` to estimate token and cost totals.

Then read `.claude/agent-calls.jsonl` and report, per agent type:
- spawn count
- models requested
- blocked calls
- description of every general-purpose spawn

Mention that `/usage` shows the main session's totals for free.
