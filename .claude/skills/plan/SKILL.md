---
name: plan
description: "Write an implementation plan to docs/plans/ before any multi-file change."
argument-hint: "describe the change to plan"
context: fork
agent: planner
background: false
---

The task is: $ARGUMENTS

Read the relevant code, then write a detailed implementation plan to docs/plans/. List every file that must change, what changes in each, and every test to write or update. Return the path to the plan file when done.
