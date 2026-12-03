---
name: test
description: "Write and run targeted tests for the named files or plan."
argument-hint: "test file paths or plan reference"
context: fork
agent: test-engineer
background: false
---

The task is: $ARGUMENTS

Read the plan or named files. Write the required tests to the specified paths. Run only those tests. Report results and every changed file.
