# Model inventory

Status as of 2026-12-15: **planned, not downloaded, installed, or tested**. npm installs runtimes, not model weights. This is the single reference for models; update it when model revisions and measurements are verified.

| Role | Model / runtime identifier | Runtime | Status |
|---|---|---|---|
| Embeddings (primary) | `Xenova/all-MiniLM-L6-v2` | Transformers.js, ONNX, candidate dtype `q8` | Planned |
| Generation and agent reasoning (primary) | `Qwen2.5-1.5B-Instruct-q4f16_1-MLC` | WebLLM / WebGPU | Planned |
| Lower-memory generation candidate | `Qwen2.5-0.5B-Instruct-q4f16_1-MLC` | WebLLM / WebGPU | Optional; test accuracy first |

## References

- [MiniLM model card](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) and [browser ONNX conversion](https://huggingface.co/Xenova/all-MiniLM-L6-v2). 384-dimensional embeddings; primarily English. Use mean pooling and normalization. Long inputs require tokenizer-aware chunking.
- [Transformers.js documentation](https://huggingface.co/docs/transformers.js/en/index).
- [WebLLM supported model list](https://webllm.mlc.ai/models/) and [runtime requirements](https://webllm.mlc.ai/docs/user/get_started.html). The listed estimated VRAM for the 1.5B and 0.5B q4f16 variants is 1.6 GB and 945 MB respectively, not download size. Confirm identifiers in the installed runtime and device shader support before use.
- [Qwen 1.5B model card](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct); [Qwen 0.5B model card](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct). Verify licenses for exact model artifacts and keep notices before redistribution.

## Loading policy

Use public model downloads with no inference API key. Lazy-load and cache model weights, display progress and request consent before large downloads. No LLM is needed for file hashing or basic search; embeddings enable semantic search; generation requires compatible WebGPU. If unsupported, provide extractive source results and deterministic optimization, not fake AI answers. Do not automatically download the fallback model. Store model cache separately from user data. Do not commit weights to Git.

## Update on each model change

Record exact revision/hash, runtime package version, license, quantization, actual transferred bytes, cache size, cold/warm latency, peak memory if measurable, retrieval recall and answer quality. Changing embedding model/dimension requires a separate index or re-indexing. SHA-256 and cosine similarity are algorithms, not additional AI models.
