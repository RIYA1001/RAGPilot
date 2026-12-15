# Technology stack — revised

Single SvelteKit TypeScript app. No paid inference or cloud vector storage. New full-stack deployment targets Cloudflare Workers with Static Assets (rather than a separate Pages project + Worker); this follows the current [Cloudflare SvelteKit guide](https://developers.cloudflare.com/workers/framework-guides/web-apps/sveltekit/).

| Component | Technology | Phase |
|---|---|---|
| Frontend and server routes | SvelteKit + TypeScript | Core |
| Styling | Tailwind CSS, typography and forms plugins | Core |
| Icons | lucide-svelte | Core |
| Embeddings | all-MiniLM-L6-v2 | Core |
| Model inference | @huggingface/transformers | Core |
| Generative AI | @mlc-ai/web-llm + Qwen | Core (lazy) |
| Agentic workflows | @langchain/langgraph, @langchain/core, zod | Core |
| RAG pipeline | Custom TypeScript; tokenizer-aware chunking | Core |
| Vector and hybrid search | @orama/orama (local, not Orama Cloud) | Core |
| Persistent storage | IndexedDB via idb; native OPFS | Core |
| Background work | Native Web Workers | Core |
| Document parsing | pdfjs-dist, mammoth, papaparse, read-excel-file | Core |
| ZIP export | fflate | Core |
| Reports | Native HTML/print, CSV/JSON; chart.js later if needed | Core |
| GitHub | REST API via native fetch; @octokit/auth-app for authorized App installations | Later |
| OAuth / JWT | arctic + jose; secure cookies, CSRF controls | Later |
| Account database | Cloudflare D1 (metadata only) | Later |
| Backend / hosting | Cloudflare Workers with Static Assets, adapter-cloudflare, wrangler | Deployment |
| Testing | Vitest + Playwright via Svelte CLI | Core |
| CI/CD | GitHub Actions | Deployment |
| Measurement | Performance API, Storage API, custom retrieval metrics | Core |

`read-excel-file` is intentionally chosen over SheetJS for read-only XLSX ingestion. Native APIs replace extra utility packages. Use browser-safe `@langchain/langgraph/web` and verify the installed version in a real browser build. Keep browser-only dependencies out of SSR and server-only secrets out of client bundles.

## Data and security

Original files (if copied), extracted text, vectors, agent checkpoints and benchmark results remain in local workspace storage. D1 holds user IDs, account and workspace metadata only. Local data is not automatically synced across devices or encrypted by login. Partition by verified account + workspace, lock access on logout/account switches, and test cross-account isolation. Use secure HTTP-only cookies, server-side ownership checks and CSRF protections. Sanitize untrusted content or render it as text; treat documents and repositories as untrusted input. Never expose GitHub App private keys or OAuth client secrets. Read-only repository permissions initially; no auto-commits or destructive operations. Respect API and free-tier quotas.

## References

- [Orama](https://docs.orama.com/docs/orama-js)
- [LangGraph JS](https://docs.langchain.com/oss/javascript/langgraph/thinking-in-langgraph)
- [SvelteKit adapters](https://svelte.dev/docs/kit/adapters)
- [Cloudflare D1 with SvelteKit](https://developers.cloudflare.com/d1/examples/d1-and-sveltekit/)
- [Model inventory](MODELS.md)
