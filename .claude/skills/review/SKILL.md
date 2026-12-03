---
name: review
description: "Review the current uncommitted diff; rank findings as blocker, major or minor."
argument-hint: "optional focus area or file glob"
context: fork
agent: code-reviewer
background: false
---

The task is: $ARGUMENTS

Run `git diff`. Review all changed files (skip generated files, lockfiles, snapshots). Check CLAUDE.md invariants. Output one finding per line: severity (blocker/major/minor), file:line, description.
