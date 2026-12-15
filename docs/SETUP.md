# Local setup and verification

Use the existing RAGPilot SvelteKit project: https://github.com/RIYA1001/RAGPilot. Do not scaffold another project or reinstall each individual dependency.

## Verified baseline reported by the owner (2026-12-15)

| Check | Result |
|---|---|
| Node.js | v26.15.0 |
| npm | 11.21.3 |
| npm dependency inventory | Present; `$app@ extraneous` reported |
| `npm audit` | 0 vulnerabilities reported |
| `npm run check` | 0 errors and 0 warnings |
| `npm run build` | Passed, including Cloudflare adapter |
| SSR build time | 1.45 s, as reported by Vite |
| Client build time | 851 ms, as reported by Vite |
| Lint and automated tests | Not yet verified in the supplied output |
| Model loading / RAG / authentication / live deployment | Not yet verified |

These are scaffold/environment results, not evidence that the planned product features work. Audit results apply to the installed dependency snapshot at the time of checking.

The observed `$app@ extraneous` entry should be inspected alongside SvelteKit-generated aliases and the lockfile; do not delete it or force dependency changes without evidence. The successful build does not establish real browser-model compatibility. Verify Node compatibility with installed tooling and select a supported LTS runtime for CI if necessary; do not change a working local environment without cause.

## Run the existing installation

From the project root:

```powershell
npm run dev -- --open
```

Default local development URL: http://localhost:5173 (check the actual Vite output).

For a clean checkout or when dependencies genuinely need restoration:

```powershell
npm ci
```

`npm ci` replaces node_modules using the existing lockfile. It is not required now if the current installation works. Preserve the manifest, lockfile and package install-script approvals. Review any newly requested lifecycle scripts before allowing them.

## Verification commands

```powershell
node -v
npm -v
npm ls --depth=0
npm audit
npm run check
npm run lint
npm run build
```

When tests are implemented, install the Playwright browser binaries if not already available:

```powershell
npx playwright install
npm run test:unit -- --run
npx playwright test
```

Inspect the actual test configuration and ensure product tests are discovered. Do not claim scaffold tests validate the finished application. For a local build preview:

```powershell
npm run preview
```

Use the Cloudflare-supported local runtime when verifying D1 bindings and Worker-specific behavior; Vite preview alone is not a deployed Cloudflare integration test.

## Configuration and secrets (implementation phase)

Guest mode, local processing and both demos must work without external credentials. Authentication and authorized private GitHub imports must display a clear disabled state until configured.

During implementation, create a placeholder-only `.env.example` or `.dev.vars.example` for the chosen runtime, with documented variable names such as APP_ORIGIN, JWT_SECRET (or signing key configuration), GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, GITHUB_CLIENT_ID, GITHUB_CLIENT_SECRET, GITHUB_APP_ID and GITHUB_APP_PRIVATE_KEY. Add other variables only if actually used. A webhook secret is needed only if webhooks are implemented.

Keep real development values in ignored local secret files and production values in Cloudflare secrets. Never expose private keys or credentials in browser code or evidence logs. Configure D1 through a Wrangler binding, not a client database credential. No automatic provisioning or paid resources.

## Deployment readiness (later)

The Cloudflare adapter and Wrangler are already installed. Do not run the Svelte add-on again. Codex should implement and validate Wrangler configuration, versioned D1 migrations, environment templates and CI configuration before release.

Follow the [Cloudflare SvelteKit guide](https://developers.cloudflare.com/workers/framework-guides/web-apps/sveltekit/) and [D1 documentation](https://developers.cloudflare.com/d1/). The intended target is Workers with Static Assets on a free subdomain, not a second Pages project. Check applicable free-tier limits and bundle sizes.

Do not create a remote database, authenticate deployment tooling, apply remote migrations, deploy, enable billing or create GitHub resources until the owner approves. Local migration testing is permitted once the local binding is configured.

## Git and evidence policy

All development is local and uncommitted until the owner explicitly authorizes Git operations. Do not stage, commit, push, stash, reset, clean, create branches or open PRs. Preserve user changes. Read-only Git commands are allowed:

```powershell
git status --short
git diff --stat
git check-ignore -v -- .svelte-kit/ .cloudflare/
```

Generated output and real credentials must be ignored; the lockfile, source, migrations and documentation should remain trackable. If generated files were already tracked, ignoring them does not untrack them; report that situation rather than changing the Git index.

Keep original Codex sessions and screenshots outside the repository. Maintain a concise progress/evidence index with actual timestamps, available model/effort/token metadata, capabilities, commands, results and limitations. Do not invent missing information or repeatedly feed raw logs back into Codex.
