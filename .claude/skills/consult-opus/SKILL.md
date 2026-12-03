---
name: consult-opus
description: "Ask a single narrow design question and get a ≤300-word answer. No file edits."
argument-hint: "the design question"
context: fork
agent: opus-consultant
background: false
disable-model-invocation: true
---

The design question is: $ARGUMENTS

Answer in 300 words or fewer. Read only what you need to give a grounded answer. No file edits.
