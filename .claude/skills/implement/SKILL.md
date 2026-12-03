---
name: implement
description: "Implement code changes from an approved plan or explicit file list."
argument-hint: "plan file path or change description"
context: fork
agent: implementer
background: false
---

The task is: $ARGUMENTS

Read the approved plan in docs/plans/ (or the files named above). Write tests first. Touch only the files the plan lists. Run targeted tests and confirm they pass. Report every changed file.
