# 7. Deployment view

This section describes how the app is built and run. The repo defines only local run commands. Production hosting is not defined.

## Infrastructure

The repo has no Dockerfile, no compose file, no Vercel config file, no CI workflow and no hosting file. The hosting target is not defined in the repo. The app needs a Node.js host that can run `next start` and make outbound HTTPS calls (inferred from the code).

Diagram: [C4 deployment diagram](../03-c4-model/05-deployment.md), which shows the local development setup.

## Environments

| Environment | How it is reached | Source |
|-------------|-------------------|--------|
| Local development | `npm run dev`. The README says the server listens on port 3000. | `README.md`, `package.json` |
| Local production build | `npm run build`, then `npm run start` | `package.json` |
| Production | Not defined in the repo | Not applicable: no hosting file |

## Build and run

The scripts in `package.json` and the README are the only run commands in the repo.

| Step | Command | Result |
|------|---------|--------|
| Install | `npm install` | Installs from `package-lock.json`. |
| Develop | `npm run dev` | Next.js dev server. The README says it serves on port 3000. |
| Build | `npm run build` | Next.js production build. |
| Run production | `npm run start` | Serves the production build. |
| Lint | `npm run lint` | Calls `next lint`. No ESLint config file is in the repo, so this step may ask for setup (inferred). |
| Benchmark | `node scripts/benchmark-runner.mjs` | Run by hand against a running server. It defaults to port 3210. |

## Configuration

The app reads no environment variables. Configuration lives in code:

| Setting | Where | Value |
|---------|-------|-------|
| Cache TTL | `lib/aggregator.ts` | 60 seconds |
| Search limit | `app/api/search/route.ts` | Default 60, clamped to 1 to 200 |
| Upstream page size | `lib/sources/polymarket.ts`, `lib/sources/kalshi.ts`, `lib/sources/manifold.ts` | 500 per request |
| Arbitrage spread | `lib/aggregator.ts` | 0.02 |
| Image hosts | `next.config.js` | Any HTTPS host |

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| `BASE` | Read by `scripts/benchmark-runner.mjs` only. Sets the server URL. Defaults to localhost on port 3210. | No. It is not used by the app. |

No secret is needed to run the app. No `.env` file is in the repo. The `.gitignore` excludes `.env*.local` files.

## Runtime state

The market cache is in memory in each Node process. Each instance has its own copy. A restart empties the cache. A new instance fetches the upstream data on its first request (inferred from the code).

Node version: no version is pinned in the repo. There is no `engines` field and no version file.

**Evidence:** `package.json`, `README.md`, `next.config.js`, `.gitignore`, `lib/aggregator.ts`, `app/api/search/route.ts`, `lib/sources/`, `scripts/benchmark-runner.mjs`
