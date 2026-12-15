# Benchmark and acceptance plan

Use reproducible synthetic PDF/text/CSV and code fixtures, known source labels, separate tuning and held-out queries. Compare baseline and candidate on the same hardware/browser/model versions and dataset. Run repeated cold and warm trials; do not mix cached results with uncached results.

| Metric | Measurement |
|---|---|
| File savings | Bytes excluded from approved duplicate-free ZIP collection; originals unchanged |
| Index storage | Serialized index bytes plus metadata and references; report model cache separately |
| Retrieval latency | p50/p95 of embedding and search separately, plus end-to-end latency |
| Generation | First-token latency and total answer time; report separately from retrieval |
| Memory | Supported browser measurement or controlled external profiling; otherwise N/A |
| Model download | Actual transferred bytes, cold load time, cache size |
| Retrieval quality | Recall@K, Precision@K, MRR using labeled source IDs |
| Answer quality | Correctness and source grounding on held-out questions |
| Agent | Iterations, tool calls, wall time, rejected configurations |

Start with 10 and 100 files, scale to 1,000 if device allows. Baseline keeps normal chunk embeddings; candidate deduplicates identical chunks and preserves all source references, then evaluates configuration changes. Never merge access boundaries. Use a bounded plan → execute → evaluate → accept/rollback graph. Keep originals unchanged, require review for near-duplicates, and isolate candidate indexes until accepted. Report both performance gains and regressions; do not fabricate metrics. Test logout/account switching, guest mode, offline/cache behavior, export/import, unsupported WebGPU and storage quota errors.
