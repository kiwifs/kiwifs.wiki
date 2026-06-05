# UC-3: Structured Data Query

**Label:** [`uc:data-query`](https://github.com/kiwifs/kiwifs/labels/uc%3Adata-query)

## Thesis

A user wants to import their Firebase database into markdown and query user behavior data using KiwiFS — potentially outperforming a RAG solution. This is compelling because KiwiFS has one of the most complete import + query stacks in the markdown ecosystem, and recent research shows structured markdown queries outperform RAG for bounded domains.

## What Already Exists

| Feature | Status | Location |
|---------|--------|----------|
| Import from 18+ sources (Firestore, MongoDB, PostgreSQL, MySQL, DynamoDB, Redis, Elasticsearch, CSV, JSON/JSONL, YAML, Excel, etc.) | ✅ | `internal/importer/` |
| Airbyte protocol support (hundreds more connectors) | ✅ | `internal/importer/airbyte*.go` |
| DQL with TABLE, LIST, COUNT, WHERE, SORT, GROUP BY, FLATTEN, LIMIT, OFFSET, aggregates | ✅ | `internal/dataview/` |
| Temporal DQL functions: `now()`, `days_ago()`, `days_since()`, `date()`, `BETWEEN` | ✅ | `internal/dataview/functions.go` |
| Full-text search (FTS5/BM25) | ✅ | `internal/search/` |
| Semantic/vector search (7 backends) | ✅ | `internal/vectorstore/` |
| Structured frontmatter queries (JSON path filters) | ✅ | `GET /api/kiwi/meta?where=` |
| Graph queries (backlinks, communities, centrality) | ✅ | `internal/api/handlers_graph.go` |
| Export to JSONL/CSV/Parquet with embeddings | ✅ | `internal/exporter/` |
| Import wizard UI with field mapping step | ✅ | `ui/src/components/KiwiImportWizard.tsx` |
| Field mapping (source→target rename, type coercion, skip) | ✅ | `internal/importer/field_mapping.go` |
| Schema inference on import (auto-detect types from CSV/JSON) | ✅ | `internal/importer/schema_infer.go`, saves to `.kiwi/schemas/` |
| Incremental sync / scheduled re-import | ✅ | `internal/importer/sync_scheduler.go` (periodic poll for `sync_enabled` connections) |
| Computed fields / formulas | ✅ | `internal/views/formulas.go` (+, -, *, /, length, round, if) |
| Inline `kiwi-chart` blocks | ✅ | `ui/src/components/KiwiChart.tsx` |
| Saved views (create, execute, refresh, delete) | ✅ | `internal/views/views.go`, MCP `kiwi_views_*` tools |
| DQL pagination (LIMIT + OFFSET) | ✅ | `internal/dataview/compiler.go` |
| 20+ DQL functions | ✅ | `lower`, `upper`, `sum`, `average`, `min`, `max`, `default`, `startswith`, `endswith`, `matches`, `join`, `replace`, `substring`, `regextest`, `regexreplace`, `dateformat`, `choice`, `nonnull`, `number`, `string`, `typeof`, `striptime` |

## Why Markdown Query Can Outperform RAG

Research in 2026 shows that for bounded, well-structured domains, compiled markdown consistently outperforms raw-chunk RAG:

| Metric | Markdown + RAG | Structured Query | Delta |
|--------|---------------|-----------------|-------|
| Entity recall | 0.514 | 0.976 | +90% |
| "Why?" recall | 0.000 | 1.000 | 0% → 100% |
| Reasoning quality (1-5) | 1.96 | 4.33 | +121% |
| Stability (variance) | 1.457 | 0.472 | 3× more stable |
| Latency | 284.6s | 183.8s | 35% faster |

*Source: [Structured ontology vs. Markdown+RAG](https://dev.to/martinarva/we-tested-structured-ontology-vs-markdownrag-for-ai-agents-why-recall-was-0-vs-100-42p3)*

**Key insight:** KiwiFS's import pipeline already does the critical step — it converts database rows into structured markdown with frontmatter metadata at ingest time, not at query time. DQL queries over frontmatter are deterministic SQL queries, not probabilistic vector retrieval. For "show me users who did X then Y in the last 7 days," DQL is exact. RAG would hallucinate.

The [LLM Wiki pattern](https://pasqualepillitteri.it/en/news/1496/rag-llm-wiki-agentic-search-differences-costs-2026) (coined by Karpathy) confirms: "If you have a finite, well-defined domain, the LLM Wiki pattern is almost always the right choice — total control, minimal costs, maximum transparency."

## What's Missing

| Gap | Why it matters |
|-----|---------------|
| Multi-stage aggregation | `COUNT`/`SUM`/`AVG` exist but composable pipelines (funnel, cohort, retention) are missing |
| Dashboard view | `kiwi-chart` blocks exist but no combined multi-widget dashboard layout |

## Proposed Milestones

1. ~~**Import mapping wizard**~~ ✅ — Field mapping UI with type coercion and preview.
2. ~~**Temporal DQL**~~ ✅ — `now()`, `days_ago()`, `days_since()`, `date()`, `BETWEEN`, date arithmetic.
3. ~~**Incremental import**~~ ✅ — `SyncScheduler` with periodic poll for `sync_enabled` connections.
4. **Multi-stage aggregation** — Pipeline chaining in DQL, funnel/retention templates.
5. **Dashboard view** — UI view combining multiple `kiwi-chart` + `kiwi-query` blocks as a single dashboard.

## Good First Issues

See the [Good First Issues](Good-First-Issues) page for issues tagged `uc:data-query`.
