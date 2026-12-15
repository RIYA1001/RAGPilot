# Project structure and architecture

This document describes planned responsibilities in the existing SvelteKit repository. Directory placeholders are not implemented features. Inspect the local working tree before adding files; preserve existing user changes. Route groups such as `(app)` do not change URLs.

## Architectural boundaries

```text
Browser UI (Standard / Developer / Interactive Demo)
    -> workspace services -> typed worker requests
    -> validate, hash, parse, normalize, chunk and embed
    -> local Orama baseline index -> retrieval and citations
    -> optimization graph -> candidate index -> evaluate
    -> approve / reject / rollback -> search and export
    -> IndexedDB / OPFS (workspace data)

Browser -> trusted SvelteKit server routes on Cloudflare
    -> OAuth / JWT / session and ownership verification
    -> D1 (account metadata only)
    -> authorized GitHub API reads
```

All modes share the same production engine. The optimizer runs during indexing or maintenance, not on every search request. Public model downloads are lazy-loaded. Deterministic functions remain usable without generative inference.

## Source modules

| Existing directory | Responsibility |
|---|---|
| `src/lib/components/` | App shell, navigation, mode and theme controls, forms, file lists, source previews, charts, progress and dialogs |
| `src/lib/ai/` | Model registry, capability detection, lazy inference adapters and model lifecycle |
| `src/lib/embeddings/` | Embedding batching, normalization, reuse and versioning |
| `src/lib/agents/` | Browser-compatible LangGraph orchestration, validated tools, state, checkpoints, budgets and decision summaries |
| `src/lib/rag/` | Tokenizer-aware chunking, hybrid retrieval, context construction, grounded answers and citations |
| `src/lib/vector-db/` | Workspace-scoped Orama schemas, metadata filters, serialization and index versions |
| `src/lib/parsers/` | PDF, DOCX, TXT, Markdown, CSV, JSON, XLSX and supported source-code extraction |
| `src/lib/optimizer/` | Exact file and chunk deduplication, near-duplicate review, incremental indexing, retrieval tuning, caching, candidates and rollback |
| `src/lib/storage/` | IndexedDB/OPFS, account and workspace boundaries, retention, quota handling, backup and deletion |
| `src/lib/benchmarks/` | Repeatable baseline/candidate evaluation, measurements and acceptance rules |
| `src/lib/workers/` | Typed browser worker messages, progress, cancellation, errors and resource cleanup |
| `src/lib/github/` | Browser import orchestration, code and commit-aware source metadata; no server secrets |
| `src/lib/exports/` | Real ZIP, CSV, JSON, PDF, index/config and backup exports |
| `src/lib/stores/` | Shared UI preferences, active workspace and transient state; no credentials |
| `src/lib/types/` | Domain types, schemas and worker/tool contracts |
| `src/lib/server/auth/` | OAuth/OIDC, JWT, sessions, CSRF and account lifecycle |
| `src/lib/server/db/` | D1 prepared queries, migrations-related access and ownership checks |
| `src/lib/server/github/` | GitHub App authorization and bounded read-only API operations |

Keep browser-only dependencies out of server execution and trusted server modules out of client bundles. Use shared services, not duplicated pipelines for each screen.

## Application routes

| Route directory | Planned functionality |
|---|---|
| `src/routes/` | Public landing page, product introduction and entry points |
| `src/routes/(app)/dashboard/` | Workspace overview |
| `src/routes/(app)/data-sources/` | My Files / Data Sources; select files and import repositories |
| `src/routes/(app)/knowledge-base/` | Documents, source references and index management |
| `src/routes/(app)/search/` | Smart Search / Semantic Search and grounded answers |
| `src/routes/(app)/optimizer/` | Cleanup & Optimize / AI Optimizer; recommendations and execution |
| `src/routes/(app)/benchmarks/` | Plain-language reports / detailed benchmark comparisons |
| `src/routes/(app)/exports/` | Downloads / developer exports |
| `src/routes/(app)/demo/` | Two integrated demo experiences with isolated synthetic data |
| `src/routes/(app)/developer/` | RAG configuration, model and index inspection, agent logs and local integration examples |
| `src/routes/(app)/settings/` | Theme, model cache, storage controls, privacy and account settings |
| `src/routes/auth/` | Sign-in, provider callbacks and logout |
| `src/routes/api/workspaces/` | Protected account/workspace metadata endpoints |
| `src/routes/api/github/` | Authorized repository import endpoints |

Add or adjust `+page.svelte`, `+layout.svelte`, `+server.ts` and related files as needed. Do not create empty routes solely to complete a directory checklist.

## Workspace and database boundaries

D1 planned tables: `users`, `oauth_identities`, `sessions`, `workspace_metadata` (minimal, only if needed), `user_preferences`, `github_installations`. Define primary keys, foreign keys, unique provider/subject identity, relevant indexes, expiry and revocation in versioned SQL migrations. Do not use email as the sole identity. Never store raw provider credentials unnecessarily; keep any required tokens server-side and protected.

Local storage domains: account/workspace, data sources, documents, original file metadata and authorized copies, parsed content, chunks, embeddings, source references, index manifests, optimization runs/checkpoints, benchmark records, search history/cache and export manifests. Use explicit owner/workspace scoping, versioned schemas and recoverable index updates. Store vectors once where safe and preserve all source references. Temporary sessions must avoid unnecessary persistence. Model cache is separate from workspace content.

On account switching/logout, cancel workspace jobs, clear memory and model conversation context, close storage handles and prevent stale account data from being displayed. JWT authenticates sessions; it does not encrypt IndexedDB or OPFS. No automatic cloud synchronization of document content.

## Fixtures, tests and release files

| Path | Responsibility |
|---|---|
| `static/sample-data/` | Synthetic Standard and Developer demo datasets, including genuine duplicate files |
| `tests/unit/` | Deterministic domain and service tests |
| `tests/e2e/` | Browser flows, downloads, account switching, responsive UI and failure states |
| `tests/fixtures/` | Reproducible test data and labelled source IDs |
| `migrations/` | D1 SQL migrations; account metadata only |
| `.github/workflows/` | Future least-privilege CI configuration |
| `wrangler.jsonc` or equivalent | Future Cloudflare deployment and local binding configuration |
| `.env.example` / `.dev.vars.example` | Placeholder-only configuration template for selected runtime |
| `AGENTS.md` | Concise durable project instructions, to be created during implementation |
| `docs/DEVELOPMENT_PROGRESS.md` | Single phase checkpoint and known blockers, to be created |
| `docs/ARCHITECTURE.md` | Detailed implementation decisions and validated security/schema boundaries, to be created if needed; reference this file rather than duplicating it |
| `docs/evidence/` | Compact evidence index, not raw session transcripts |

Use the existing docs as the source of truth for their respective topics. Do not commit, stage, push, create branches or deploy before explicit owner approval.
