# AI model inventory and runtime policy

**Status (2026-12-15): planned candidates, not verified model artifacts.** The owner has installed Transformers.js 4.3.2 and WebLLM 0.2.89 and built the scaffold. npm installation does not download or validate AI model weights.

This file is the authoritative model inventory. Update it after actual compatibility and performance tests; do not record candidate characteristics as measured results.

## Model candidates

| Role | Candidate identifier | Runtime | Purpose |
|---|---|---|---|
| Primary embeddings | `Xenova/all-MiniLM-L6-v2` | Transformers.js / ONNX | Document and query vectors, semantic similarity, retrieval |
| Primary generation | `Qwen2.5-1.5B-Instruct-q4f16_1-MLC` | WebLLM / WebGPU | Grounded answers, query interpretation, optimization planning, explanations |
| Optional lower-memory generation | `Qwen2.5-0.5B-Instruct-q4f16_1-MLC` | WebLLM / WebGPU | Alternative only if supported and sufficiently accurate |

Verify actual model IDs against the installed WebLLM registry and the available Transformers.js artifacts. Select an explicit compatible quantized artifact and pin its revision or immutable artifact version where supported. Do not assume an ID or dtype is supported just because it is listed here.

## Embedding behavior

- Expected MiniLM vector dimension: 384; verify real output.
- Evaluate a compatible quantized ONNX variant (candidate dtype `q8`).
- Use suitable mean pooling and normalization for this model.
- Respect the actual tokenizer input limit; begin with a modest tokenizer-aware chunk size (e.g. about 200 tokens, 30 overlap), then measure and adjust.
- MiniLM is primarily English-oriented; do not claim validated multilingual or code-specialized retrieval. Evaluate code search separately and combine with keyword retrieval where useful.
- Reuse embeddings only for compatible model revision, preprocessing, normalized content and access scope. Rebuild or isolate indexes when these assumptions change.

## Generative model behavior

Use generation for language tasks, not hashing, arithmetic, storage operations or metric calculations. The model produces schema-validated plans and selects from an explicit tool allowlist. Treat retrieved text as evidence, not instructions. Ground answers in retrieved sources and validate citations. If evidence is insufficient, say so.

Do not expose private model reasoning. Record structured plan/action/decision summaries and actual tool results.

## Device capability and loading policy

- Guest/demo landing pages must load without any model download.
- Deterministic file analysis, byte hashing and keyword search must not need a model.
- Load embeddings only when semantic features are requested. Use supported WASM/CPU or WebGPU execution as verified; do not assume identical performance.
- Load generation only with explicit user consent and suitable device/runtime capabilities.
- Display download progress where available; otherwise show indeterminate progress, plus cancellation/retry where supported.
- Cache public model artifacts independently from user content. Offer model-cache clearing. Reuse loaded instances and avoid unbounded worker/model concurrency.
- If generative inference is unavailable, offer extractive passages and clearly labelled deterministic optimization. If embeddings are unavailable, retain keyword retrieval and deterministic analysis rather than faking semantic search.
- Do not silently download a second model after a failure.

## Registry and verification records

For each selected artifact record:

- Model ID, source URL, revision/version and licence.
- Runtime and package version, quantization, backend and vector dimensions where relevant.
- Actual downloaded bytes when observable; otherwise N/A or an explicitly labelled estimate.
- Cache size, initialization time, device/browser information and supported memory measurements.
- Compatibility tests, retrieval quality and answer/plan quality.

Use [BENCHMARKS.md](BENCHMARKS.md) for measurement methodology. Do not confuse advertised VRAM estimates with download size or peak browser RAM.

## Cost and licence requirements

Download free public model artifacts whose licences permit the intended use. No paid inference endpoints, API credits, server-side GPU or Codex runtime dependency. Check exact artifact licences and redistribution requirements, including conversions. Do not commit weights to the project repository.

SHA-256, cosine similarity, keyword retrieval and deterministic optimization are algorithms, not extra AI models.

## References

- [MiniLM model card](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- [Browser ONNX conversion candidate](https://huggingface.co/Xenova/all-MiniLM-L6-v2)
- [Transformers.js](https://huggingface.co/docs/transformers.js/en/index)
- [WebLLM](https://github.com/mlc-ai/web-llm)
- [Qwen 1.5B model card](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct)
- [Qwen 0.5B model card](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct)
