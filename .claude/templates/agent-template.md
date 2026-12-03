---
name: my-agent
description: "One-line description of what this agent does and when to use it."
model: sonnet
effort: medium
maxTurns: 20
tools:
  - Read
  - Grep
  - Glob
# If this agent uses opus, add its name to ALLOW_EXPENSIVE in .claude/hooks/agent_guard.py.
---

Describe what this agent does, what inputs it expects via $ARGUMENTS, and what it must return.

Report every changed file, every open issue and every failing test in full. Do not shorten those lists. Keep everything else brief.
If you reach your turn limit, say so first and list what is left undone.
If a design question blocks you, stop and return the question in one sentence instead of guessing.
