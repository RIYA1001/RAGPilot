# Technology stack

RAGPilot is a browser-first Agentic RAG & Data Optimization Platform for individuals, developers, researchers and businesses. It will provide two user modes on one responsive website, with shared processing services. The objective is useful downloadable outcomes and measurable storage and retrieval improvements, not a simulated dashboard.

**Status:** Architecture and dependencies are established; product implementation remains to be verified. See [SETUP.md](SETUP.md) for the local baseline, [MODELS.md](MODELS.md) for model candidates, [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md) for module boundaries and [BENCHMARKS.md](BENCHMARKS.md) for evaluation.

## Application dependencies

Versions below are the installed versions reported by the owner on 2026-12-15, not required exact manifest ranges. `package.json` and `package-lock.json` are authoritative for installation. No additional dependency installation is required merely to match this table.

| Package | Installed version | Responsibility |
|---|---|---|
| `@sveltejs/kit` | 3.5.3 | Application routes, SSR and trusted server endpoints |
| `svelte` | 5.61.1 | Reactive UI |
| `typescript` | 6.0.3 | Type-safe domain and application logic |
| `vite` | 8.4.3 | Development and build tooling |
| `tailwindcss` | 4.3.5 | Responsive styling and design tokens |
| `@tailwindcss/forms`, `@tailwindcss/typography` | 0.5.11, 0.5.4 | Form and document styling |
| `@lucide/svelte` | 1.92.0 | Consistent UI icons |
| `clsx`, `tailwind-merge` | 2.1.1, 3.7.3 | Conditional and merged CSS classes |
| `chart.js` | 4.6.3 | Measured performance visualizations |
| `@huggingface/transformers` | 4.3.2 | Browser-local embeddings and supported inference |
| `@mlc-ai/web-llm` | 0.2.89 | Optional local generative AI with compatible WebGPU |
| `@langchain/core` | 1.5.5 | Typed tools and model abstractions |
| `@langchain/langgraph` | 1.8.1 | Stateful optimization graph and bounded execution loops |
| `@langchain/textsplitters` | 1.0.2 | Chunking utilities, subject to tokenizer validation |
| `@orama/orama` | 3.1.18 | Local keyword, vector and hybrid retrieval (not Orama Cloud) |
| `idb` | 8.0.4 | IndexedDB access and versioned local records |
| `pdfjs-dist` | 6.5.438 | Text-based PDF extraction |
| `mammoth` | 1.13.1 | DOCX extraction |
| `papaparse` | 5.7.2 | CSV parsing |
| `read-excel-file` | 9.3.28 | Read-only XLSX ingestion |
| `fflate` | 0.8.4 | ZIP export and bounded archive import |
| `jspdf`, `jspdf-autotable` | 4.2.1, 5.0.9 | Downloadable PDF reports and tables |
| `zod` | 4.6.7 | Runtime input, tool and export validation |
| `dompurify` | 3.5.1 | Sanitization of untrusted HTML when rendering is needed |
| `oauth4webapi` | 3.8.9 | OAuth 2.0 / OIDC protocol operations |
| `jose` | 6.3.1 | JWT signing and validation |
| `@octokit/rest` | 22.0.1 | GitHub REST operations |
| `@octokit/auth-app` | 8.3.1 | Server-only GitHub App authorization |
| `@sveltejs/adapter-cloudflare` | 10.0.1 | Cloudflare production build |
| `wrangler` | 4.172.1 | Cloudflare bindings, local development and deployment tooling |

Use `@lucide/svelte` and `oauth4webapi`, not the deprecated `lucide-svelte` or `arctic` packages.

## Development and testing

| Technology | Installed version |
|---|---|
| Vitest | 5.1.2 |
| Playwright / @playwright/test | 1.66.0 |
| @vitest/browser-playwright | 5.1.2 |
| vitest-browser-svelte | 3.1.0 |
| ESLint | 10.17.0 |
| Prettier | 3.10.3 |
| svelte-check | 4.8.0 |

Keep existing plugins and configurations unless a verified compatibility issue requires a change. Confirm runtime support for Node and align type definitions with actual supported deployment/runtime APIs; installed Node and `@types/node` versions need not automatically match a Cloudflare Worker runtime.

## Native browser capabilities

| Capability | Responsibility |
|---|---|
| Web Workers | Off-main-thread parsing, embedding and optimization where supported |
| IndexedDB | Account/workspace-scoped records, metadata, state and indexes |
| OPFS | Authorized large local files and serialized index artifacts |
| Web Crypto | SHA-256 file/content hashing and secure cryptography |
| WebGPU / WebAssembly | Supported local AI inference |
| Cache Storage / runtime cache | Public model artifact caching |
| Performance API | Indexing, retrieval and end-to-end timing |
| Storage API | Storage quota/usage estimates, not exact process RAM |
| File and Blob APIs | File selection, byte-preserving exports and downloads |

Use native parsing for TXT, JSON, Markdown and supported source-code text. Do not add SheetJS, a second vector database or overlapping RAG frameworks without a demonstrated need.

## Infrastructure and trust boundaries

- **Browser:** files, extracted text, chunks, embeddings, Orama indexes, searches, agent memory, optimization candidates and benchmark results.
- **Cloudflare Workers with Static Assets:** hosting, authentication, sessions, authorization and bounded GitHub requests.
- **Cloudflare D1:** minimal account/session/ownership metadata; no documents, model weights, user prompts or embeddings.
- **Public model artifact hosts:** on-demand download of verified compatible model files, not remote inference. Never send user text as part of model download requests.
- **GitHub API:** explicitly authorized read-only repository ingestion; private content may transit an authorized proxy but must not be retained or logged server-side.

Keep server secrets out of client bundles and browser-only packages out of server execution. Verify the browser-compatible LangGraph entry point and worker compatibility against the installed version before implementation.

## Cost, licensing and privacy

Use free-to-use model artifacts with verified licences, open-source libraries, free APIs within quotas, Cloudflare free-tier resources and available free CI allowances. No paid inference API, cloud vector storage, GPU hosting, required Docker/Python/Ollama or automatic paid upgrades. Codex is for development, not a runtime dependency.

Free tiers and model hosts have limits; do not promise unlimited usage or zero cost at arbitrary scale. Preserve local/guest features when account services are unavailable. No mandatory cloud sync or remote inference API for browser-local documents.

RAGPilot's existing proprietary licence remains unchanged; a free-to-use application is not automatically open-source. Respect third-party licences and notices. JWT does not encrypt or isolate local storage by itself; enforce application namespaces and server ownership checks, and explain shared-device limitations.

## References

- [SvelteKit](https://svelte.dev/docs/kit)
- [Cloudflare SvelteKit deployment](https://developers.cloudflare.com/workers/framework-guides/web-apps/sveltekit/)
- [Cloudflare D1](https://developers.cloudflare.com/d1/)
- [Cloudflare Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/)
- [Orama](https://docs.orama.com/docs/orama-js)
- [LangGraph JS](https://docs.langchain.com/oss/javascript/langgraph/overview)
- [GitHub Apps](https://docs.github.com/en/apps)
