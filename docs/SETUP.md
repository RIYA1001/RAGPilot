# Minimal setup commands

Use the existing SvelteKit project; only run `npx sv create ragpilot` if you have not created it yet. Choose TypeScript, Tailwind CSS (both plugins), Vitest, Playwright, npm. Do not reinstall the same CLI add-ons.

## Core packages

```bash
npm install lucide-svelte
npm install @huggingface/transformers @mlc-ai/web-llm
npm install @langchain/core @langchain/langgraph zod
npm install @orama/orama idb
npm install pdfjs-dist mammoth papaparse read-excel-file fflate
npm install -D @types/papaparse
```

## Account and GitHub integration (when implementing)

```bash
npm install jose arctic @octokit/auth-app
```

Use native fetch for GitHub REST. Register OAuth clients/GitHub App and configure server-side secrets separately; never put real secrets in Git.

## Deployment (when ready)

```bash
npx sv add sveltekit-adapter
npm install -D wrangler
```

Choose Cloudflare. If already configured, skip adapter installation. Follow the current [Cloudflare guide](https://developers.cloudflare.com/workers/framework-guides/web-apps/sveltekit/) for Wrangler configuration and D1 binding. Create D1 only when implementing account features. Do not create paid resources.

## Check and run

```bash
npx playwright install
npm run check
npm run build
npm run dev -- --open
```

If testing add-ons were skipped, run `npx sv add vitest playwright` first. Commit `package-lock.json` after verifying dependencies. Commands and model IDs are planning references; no npm install or browser build was executed for this scaffold.
