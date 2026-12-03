# TASKS.md — NovaEnterprise Development Plan

> **Legend:** ✅ Completed · ❌ Pending
>
> Branch format: `feature/<repo-name>`
> Every phase lists its dependencies and what it unblocks so PRs can be merged in the right order.

---

## Phase 1 — Runtime Skeleton

> Depends on: **nothing**. Unblocks: every later phase.
> Merge order: P1-1 first. P1-2, P1-3, P1-4 in parallel after it. P1-5 last.

| Task | Branch | Status |
|---|---|---|
| P1-1 · Settings (`backend/app/core/config.py`) and JSON structured logging | `feature/backend-config-logging` | ❌ Pending |
| P1-2 · Health endpoints (`/health/live`, `/health/ready`) with degraded-store logic | `feature/health-endpoints` | ❌ Pending |
| P1-3 · Database bootstrap: SQLAlchemy engine factory, SQLite offline adapter, `create_all` on lifespan | `feature/database-bootstrap` | ❌ Pending |
| P1-4 · Redis / fakeredis setup: connection factory, offline flag, lifespan integration | `feature/redis-fakeredis` | ❌ Pending |
| P1-5 · Makefile targets (`setup`, `backend`, `demo`, `test`, `ingest`, `seed-graph`) and `.env.example` | `feature/dev-tooling` | ❌ Pending |

---

## Phase 2 — Auth, Security & Middleware

> Depends on: **Phase 1**. Unblocks: Phases 3, 5, 7.
> Merge order: P2-1 first (security primitives). P2-2, P2-3 in parallel. P2-4 after P2-1.

| Task | Branch | Status |
|---|---|---|
| P2-1 · JWT decode, `require_role` decorator, role enum (`viewer / analyst / admin`) | `feature/jwt-auth-rbac` | ❌ Pending |
| P2-2 · `X-Request-ID` middleware and Redis token-bucket rate limiter (`RATE_LIMIT_PER_MINUTE`) | `feature/request-id-rate-limit` | ❌ Pending |
| P2-3 · Pydantic schemas: `Evidence` in `backend/app/schemas/common.py`, shared request/response models | `feature/pydantic-schemas` | ❌ Pending |
| P2-4 · Approval gate service (`services/approval_service.py`) for destructive admin actions | `feature/approval-service` | ❌ Pending |

---

## Phase 3 — Data Models & Repositories

> Depends on: **Phase 1**. Unblocks: Phases 4, 6, 7.
> Merge order: P3-1 first. P3-2 after P3-1. P3-3 last (needs both).

| Task | Branch | Status |
|---|---|---|
| P3-1 · SQLAlchemy ORM models: `research_sessions`, `workflow_events`, `documents`, `chunks`, `audit_log` | `feature/sqlalchemy-models` | ❌ Pending |
| P3-2 · Repository layer: `ResearchRepository`, `DocumentRepository`, `GraphRepository` — no agent imports | `feature/repository-layer` | ❌ Pending |
| P3-3 · Seed data loader (`services/seed_service.py`) wired to lifespan; `sample_data/` JSON fixtures | `feature/seed-data` | ❌ Pending |

---

## Phase 4 — Store Adapters & LLM Factory

> Depends on: **Phases 1, 3**. Unblocks: Phase 5.
> Merge order: P4-1 and P4-3 first (protocols). P4-2, P4-4, P4-5 in parallel after.

| Task | Branch | Status |
|---|---|---|
| P4-1 · `VectorStoreService` protocol + in-memory adapter (indexes 70 chunks offline) | `feature/vector-store-inmemory` | ❌ Pending |
| P4-2 · Qdrant adapter implementing `VectorStoreService` (production path, skipped when `VECTOR_STORE=memory`) | `feature/vector-store-qdrant` | ❌ Pending |
| P4-3 · `GraphStoreService` protocol + in-memory adapter (85 nodes, 260 edges offline) | `feature/graph-store-inmemory` | ❌ Pending |
| P4-4 · Neo4j adapter implementing `GraphStoreService` (production path, skipped when `GRAPH_STORE=memory`) | `feature/graph-store-neo4j` | ❌ Pending |
| P4-5 · LLM provider factory `get_llm()` / `get_embedding_model()` with fake provider as default | `feature/llm-provider-factory` | ❌ Pending |

---

## Phase 5 — RAG Layer

> Depends on: **Phases 3, 4**. Unblocks: Phase 6.
> Merge order: P5-1 first. P5-2 after P5-1. P5-3 after P5-2. P5-4, P5-5, P5-6 in parallel after P5-3.

| Task | Branch | Status |
|---|---|---|
| P5-1 · Document parser and chunker: markdown / text / PDF, sliding-window chunking (`rag/ingest.py` parsing section) | `feature/rag-document-parser` | ❌ Pending |
| P5-2 · Entity and relationship extraction from chunks (feeds graph store at ingest time) | `feature/rag-entity-extraction` | ❌ Pending |
| P5-3 · Full ingest pipeline (`rag/ingest.py`): parse → chunk → extract → index vector + DB + graph | `feature/rag-ingest-pipeline` | ❌ Pending |
| P5-4 · Vector retriever (`rag/retriever.py`): semantic + BM25 + Reciprocal Rank Fusion + rerank | `feature/rag-vector-retriever` | ❌ Pending |
| P5-5 · SQL retrieval (`rag/sql_retrieval.py`): `validate_sql()`, read-only templates, allowlisted schema | `feature/rag-sql-retrieval` | ❌ Pending |
| P5-6 · Graph retrieval (`rag/graph_store.py`): typed traversals returning Cypher + results, no free-form Cypher | `feature/rag-graph-retrieval` | ❌ Pending |

---

## Phase 6 — LangGraph Agent Workflow

> Depends on: **Phases 4, 5**. Unblocks: Phase 7.
> Merge order: P6-1 (skeleton) first. P6-2 immediately after. Then P6-3 → P6-4 → P6-5 → P6-6 → P6-7 → P6-8 → P6-9 sequentially (each node depends on previous state shape).

| Task | Branch | Status |
|---|---|---|
| P6-1 · `ResearchState` dataclass, `StateGraph` skeleton, `GRAPH_NODES` / `GRAPH_EDGES` lists, `build_graph()` | `feature/agent-graph-skeleton` | ❌ Pending |
| P6-2 · Deterministic rules (`agents/rules.py`): intent patterns, complexity rules, routing rules — applied on top of LLM output | `feature/agent-rules` | ❌ Pending |
| P6-3 · `analyze_query` node: intent, entities, time range, `needs_relationships`, `needs_aggregation` | `feature/agent-node-analyze` | ❌ Pending |
| P6-4 · `assess_complexity` node (`simple / moderate / complex`) and `decompose` node (≤ `MAX_SUBQUESTIONS` sub-questions) | `feature/agent-node-complexity-decompose` | ❌ Pending |
| P6-5 · `route_retrieval` node: assign `vector / sql / graph / hybrid` strategy per sub-question using `agents/rules.py` | `feature/agent-node-router` | ❌ Pending |
| P6-6 · `collect_evidence` (merge + dedupe + assign ids) and `check_missing_evidence` nodes | `feature/agent-node-evidence` | ❌ Pending |
| P6-7 · `corrective_retrieval` node: re-route unanswered parts; respects `MAX_CORRECTIVE_ROUNDS` bound | `feature/agent-node-corrective` | ❌ Pending |
| P6-8 · `verify_evidence` node: check each claim against collected evidence (separate from citation check) | `feature/agent-node-verify-evidence` | ❌ Pending |
| P6-9 · `synthesize_answer` node (`[n]` citation markers) and `verify_citations` node (all `[n]` resolve) | `feature/agent-node-synthesize` | ❌ Pending |

---

## Phase 7 — Services, API Endpoints & Observability

> Depends on: **Phases 2, 3, 6**. Unblocks: Phases 8, 9, 10.
> Merge order: P7-1 first (service foundation). P7-2, P7-3, P7-4 in parallel. P7-5 and P7-6 in parallel after P7-1.

| Task | Branch | Status |
|---|---|---|
| P7-1 · Research service (`services/research_service.py`): `create_session`, `start_research` (BackgroundTask), `_persist` after every node | `feature/research-service` | ❌ Pending |
| P7-2 · Research API (`backend/app/api/research.py`): `POST /api/v1/research` → 202, `GET /{id}`, `GET /{id}/events` | `feature/api-research` | ❌ Pending |
| P7-3 · Documents API (`backend/app/api/documents.py`): upload (≤ `MAX_UPLOAD_MB`, extension allowlist), list, delete (approval gate) | `feature/api-documents` | ❌ Pending |
| P7-4 · Knowledge graph API (`backend/app/api/graph.py`): browse entities, expand nodes, read-only Cypher for analyst role | `feature/api-graph-endpoints` | ❌ Pending |
| P7-5 · Observability (`backend/app/core/observability.py`): `tracer.node()` wrapper, decisions/queries/evidence/timings only — no hidden reasoning | `feature/core-observability` | ❌ Pending |
| P7-6 · Guardrails (`backend/app/core/guardrails.py`): wrap untrusted content, scan for prompt injection, flag hostile vendor note | `feature/core-guardrails` | ❌ Pending |

---

## Phase 8 — Memory System

> Depends on: **Phases 2, 3**. Unblocks: Phase 10.
> Merge order: P8-1 first (scopes). P8-2 after.

| Task | Branch | Status |
|---|---|---|
| P8-1 · Four memory scopes: episodic, semantic, procedural, working (`memory/` module) | `feature/memory-scopes` | ❌ Pending |
| P8-2 · Memory service (`memory/memory_service.py`): read/write per scope, analyst-scoped, surfaced per session | `feature/memory-service` | ❌ Pending |

---

## Phase 9 — Frontend (Next.js 15)

> Depends on: **Phase 7**. Unblocks: Phase 10 (UI smoke tests).
> Merge order: P9-1 first. P9-6 immediately after (auth needed). P9-2, P9-3, P9-4, P9-5 in parallel.

| Task | Branch | Status |
|---|---|---|
| P9-1 · Next.js 15 app scaffold (`frontend/`): layout, shared components, API client, 2-second polling hook | `feature/frontend-setup` | ❌ Pending |
| P9-2 · Search page (`/search`): question input, session creation, redirect to research session | `feature/frontend-search` | ❌ Pending |
| P9-3 · Research session page (`/research/[id]`): live progress bar (polls DB state), sub-questions, evidence panel, cited answer | `feature/frontend-research-session` | ❌ Pending |
| P9-4 · Knowledge graph page (`/knowledge-graph`): entity browser, node expansion, read-only Cypher for analysts | `feature/frontend-knowledge-graph` | ❌ Pending |
| P9-5 · Documents page (`/documents`): upload form, file list, delete with approval flow | `feature/frontend-documents` | ❌ Pending |
| P9-6 · Auth flow: JWT demo login, role-based nav guards (viewer cannot reach research start) | `feature/frontend-auth` | ❌ Pending |

---

## Phase 10 — Testing & Evaluation

> Depends on: **Phases 5, 6, 7, 8**. Unblocks: Phase 11.
> All tasks can run in parallel once dependencies are met.

| Task | Branch | Status |
|---|---|---|
| P10-1 · Unit tests: SQL validator (8 tests), `agents/rules.py`, guardrails | `feature/tests-unit` | ❌ Pending |
| P10-2 · API tests: `test_research_lifecycle`, `test_auth_required_and_rbac`, `test_upload_validation_and_ingest` | `feature/tests-api` | ❌ Pending |
| P10-3 · RAG tests: `test_graph_traversals`, `test_corrective_retrieval_triggers_for_unanswerable_part`, `test_multi_hop_citations_and_grounding` | `feature/tests-rag` | ❌ Pending |
| P10-4 · Evaluation dataset (`tests/evaluation/datasets/eval_cases.json`) and metrics runner (`evaluate.py`) with CI thresholds | `feature/tests-evaluation` | ❌ Pending |
| P10-5 · End-to-end canonical question test (`test_canonical_question_end_to_end`) and simple question test (`test_simple_question_single_subquestion`) | `feature/tests-e2e` | ❌ Pending |
| P10-6 · Graph shape test (`test_graph_shape_matches_frontend_assumptions`) and graph endpoint test (`test_graph_endpoints`) | `feature/tests-graph` | ❌ Pending |

---

## Phase 11 — Integrations, Docs & Demo Polish

> Depends on: **Phases 7, 10**. Unblocks: nothing (ship-ready).
> All tasks can run in parallel.

| Task | Branch | Status |
|---|---|---|
| P11-1 · `DocumentSource` protocol (`integrations/protocols.py`) and mock adapters (no demo dependency) | `feature/integrations-document-source` | ❌ Pending |
| P11-2 · MCP server (`integrations/mcp_server.py`): exposes research and graph endpoints as tools | `feature/integrations-mcp-server` | ❌ Pending |
| P11-3 · `make demo` finalization: canonical question produces complexity `complex`, 4 sub-questions, 1 SQL, 3 Cypher, 9 evidence items, `strategies_used = [graph, sql, vector]`, `corrective_rounds = 0` | `feature/demo-finalize` | ❌ Pending |
| P11-4 · `docs/API_CONTRACT.md` and `docs/FRONTEND_ASSUMPTIONS.md`: document all response shapes the frontend depends on | `feature/docs-api-contract` | ❌ Pending |

---

## Dependency Graph (summary)

```text
P1 (Runtime Skeleton)
 ├─► P2 (Auth & Middleware)
 ├─► P3 (Data Models & Repos)
 │    └─► P4 (Store Adapters & LLM)
 │         └─► P5 (RAG Layer)
 │              └─► P6 (Agent Workflow)
 │                   └─► P7 (Services & API)
 │                        ├─► P9 (Frontend)
 │                        └─► P10 (Testing)
 │                             └─► P11 (Integrations & Polish)
 └─► P8 (Memory System) ──► P10
```

> P2 and P3 can proceed in parallel after P1.
> P4 starts when both P1 and P3 are done.
> P8 starts when both P1 and P3 are done (parallel with P4).
> P5 starts when P3 and P4 are done.
> P6 starts when P4 and P5 are done.
> P7 starts when P2, P3, and P6 are done.
> P9 starts when P7 is done.
> P10 starts when P5, P6, P7, and P8 are done.
> P11 starts when P7 and P10 are done.
