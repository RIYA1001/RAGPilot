# Benchmark and acceptance plan

**Status:** Product benchmarks have not yet been run. Successful scaffold build and type checking are recorded in [SETUP.md](SETUP.md); they are not RAG performance results. Never present sample values, targets or estimates as measured improvements.

## Objectives and measurements

| Metric | Method |
|---|---|
| Original file size | Sum actual selected file bytes |
| Potential duplicate-file savings | Sum bytes of excluded exact copies in an approved cleaned collection; original files remain unchanged |
| Retained file size | Sum original bytes of retained files |
| ZIP archive size | Actual exported archive bytes; report compression separately from deduplication |
| Index storage | Serialized index bytes plus required metadata, shared vectors and source references; avoid double-counting |
| Model download | Actual transferred bytes if observable; distinguish estimates, cache bytes and advertised VRAM |
| Model initialization | Cold and warm wall-clock time, separately |
| Indexing and embedding | Total duration, throughput, generated and reused embedding counts |
| Retrieval latency | Query embedding, search/ranking and total retrieval separately; p50 and p95, with sample count |
| Generation | First-token and total answer time, separate from retrieval |
| End-to-end | Complete query duration, including applicable model initialization |
| Memory | Supported browser measurement or controlled external profiling; otherwise N/A |
| Retrieval quality | Recall@K, Precision@K, MRR on labelled relevant sources |
| Answer quality | Correctness, source grounding and appropriate abstention on labelled questions |
| Context size | Actual tokenizer-based token counts where supported |
| Cache | Valid hits, misses and invalidation behavior |
| Agent | Wall-clock time, attempts, tool calls, accepted/rejected candidates and overhead |

Report unavailable data as N/A. Label browser storage estimates and memory proxies explicitly. Report actual original-device storage reclaimed only if it is independently measured; excluding files from a ZIP does not delete original files.

## Fixtures and evaluation data

Use synthetic, reproducible files with no real personal or confidential data:

- Standard demo: ten files spanning documents, structured records and notes; include two groups of genuinely byte-identical copies, an older policy and similar but materially different content.
- Developer demo: documents, structured records and code, repeated chunks, conflicting versions and labelled retrieval questions.
- Scale tests: approximately 10, 100 and 1,000 files when the device allows; optional 10,000-file stress test. Generate large fixtures from a documented seed rather than committing huge data sets.

Target approximately 100 meaningful labelled queries where feasible, including paraphrases, numerical questions, code search, version conflicts and insufficient-evidence cases. Split tuning, validation and held-out test queries. Keep held-out answers out of optimization decisions. Record fixture hashes, expected source IDs and dataset version.

## Fair comparison protocol

1. Record device, browser/OS, runtime/model versions, quantization, configuration, dataset version and evaluation query set.
2. Build a baseline index using ordinary chunking and retrieval, without candidate deduplication. Preserve source identities.
3. Run baseline retrieval and, when supported, answer generation on fixed queries.
4. Build an isolated candidate with selected optimization changes. Retain the active baseline for rollback.
5. Repeat evaluation on the same data and queries, under comparable conditions. Hold model identity constant unless evaluating a model change explicitly.
6. Separate downloads, cold initialization, warm runs, cached queries and uncached queries. Record sample counts and repeat trials; avoid p99 conclusions from small samples.
7. Report gains, regressions, optimization overhead and acceptance/rejection reason. Run held-out final evaluation after configuration selection.

Use `performance.now()` for local timings, worker events for phase boundaries and actual serialized byte lengths for index and file measurements. Compare equivalent complete indexes, not just vector arrays. If comparing a model change, report both the old and new model quality and size rather than attributing gains solely to deduplication.

## Quality metrics

For each labelled query, evaluate relevant canonical source IDs and preserve provenance when deduplication creates aliases. Define whether scores are per chunk or per document; use the same unit throughout. Prevent duplicate copies from artificially inflating scores. Aggregate per-query metrics consistently.

- Recall@K = relevant sources retrieved in top K / total relevant sources.
- Precision@K = relevant sources retrieved in top K / K (document how fewer than K results are handled).
- MRR = mean reciprocal rank of the first relevant result; zero when none is retrieved.
- For questions without labelled relevant sources, evaluate abstention separately rather than dividing by zero.
- Answer correctness: compare against known expected facts or deterministic structured-data results, and verify citation grounding separately.
- Reduction (%) = (baseline - candidate) / baseline × 100 for positive baseline values. Report N/A for zero baseline.

For user files without ground truth, use explicitly labelled consistency/proxy metrics, not claimed ground-truth accuracy. Do not silently accept potentially destructive recommendations based on proxy scores.

## Acceptance policy

- Preserve all valid source references, document ownership and access boundaries.
- Require at least one measured improvement in the selected objective and reject unacceptable regressions.
- Suggested starting tolerance: no more than 2 percentage points lower Recall@K on labelled validation queries, configurable and reported with query count; this is a policy target, not a measured result.
- Near-duplicates and possible outdated/conflicting information require user review; never merge or delete automatically.
- Keep candidate indexes isolated until acceptance; support rejection, cancellation and rollback.
- Default to a bounded maximum of three candidate attempts, with time and resource budgets.
- Report no beneficial optimization when the data does not support one.

## Functional and security verification

Include parser failures, source references, actual exported ZIP contents, account/workspace isolation, logout, guest mode, model cache behavior, unsupported WebGPU, quota errors, cancellation, restoration and incremental indexing. Distinguish mock-provider tests from real model/browser and OAuth/GitHub integration checks.

## Reporting and evidence

For every benchmark run retain a run ID, actual timestamp, configuration, fixture version, trial counts, measured values, quality outcomes, warnings and acceptance decision. Export JSON/CSV and a readable PDF or dashboard report with actual results. Record the test environment and any unavailable metrics. Preserve raw benchmark artifacts and Codex sessions privately; use a compact evidence index in the repository. Do not claim improvement until reproducibly measured.
