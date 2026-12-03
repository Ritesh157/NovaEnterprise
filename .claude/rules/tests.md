---
paths:
  - "tests/**"
  - "tests/unit/**"
  - "tests/api/**"
  - "tests/rag/**"
  - "tests/evaluation/**"
---

# Test conventions

- All tests run offline: no API keys, no Docker, no network. Use `LLM_PROVIDER=fake`, `VECTOR_STORE=memory`, `GRAPH_STORE=memory`, SQLite, fakeredis.
- Use `pytest`. Test files live under `tests/` mirroring the source layout.
- Each functional requirement (F1–F17 in `01-prd.md`) maps to at least one test.
- Key tests that must always pass: `test_canonical_question_end_to_end`, `test_simple_question_single_subquestion`, `test_research_lifecycle`, `test_auth_required_and_rbac`.
- Do not raise CI thresholds to match observed scores — they exist to catch regressions.
- Run only targeted tests unless a plan says otherwise. Use `python -m pytest tests/<path>`.
