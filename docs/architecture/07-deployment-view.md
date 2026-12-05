# 7. Deployment view

## Build and run

The scripts in package.json are the only run commands in the repo.

| Step | Command | Result |
|------|---------|--------|
| Install | `npm install` | Installs from package-lock.json. |
| Develop | `npm run dev` | Next.js dev server. The README says it serves on port 3000. |
| Build | `npm run build` | Next.js production build. |
| Run production | `npm run start` | Serves the production build. |
| Lint | `npm run lint` | Calls `next lint`. No ESLint config file is in the repo, so this step may ask for setup (inferred). |
| Benchmark | `node scripts/benchmark-runner.mjs` | Run by hand against a running server. It defaults to port 3210. |

## Deployment artefacts

Not applicable for container or hosting files: the repo has no Dockerfile, no compose file, no Vercel config file and no CI workflow. The hosting target is not defined in the repo. The app needs a Node.js host that can run `next start` and make outbound HTTPS calls (inferred from the code).

```mermaid
flowchart LR
    Dev["Developer machine"] -->|"npm run dev"| DevServer["Next dev server port 3000"]
    Host["Node host"] -->|"npm run build then npm run start"| Prod["Next production server"]
    Prod -->|"outbound HTTPS"| Upstream["Polymarket Kalshi and Manifold APIs"]
    Browser["User browser"] -->|"HTTPS"| Prod
```

## Configuration

The app reads no environment variables. Configuration lives in code:

| Setting | Where | Value |
|---------|-------|-------|
| Cache TTL | `lib/aggregator.ts` | 60 seconds |
| Search limit | `app/api/search/route.ts` | Default 60, clamped to 1 to 200 |
| Upstream page size | `lib/sources/polymarket.ts`, `lib/sources/kalshi.ts`, `lib/sources/manifold.ts` | 500 per request |
| Arbitrage spread | `lib/aggregator.ts` | 0.02 |
| Image hosts | `next.config.js` | Any HTTPS host |

The benchmark script reads one variable: `BASE`. It sets the server URL and defaults to localhost on port 3210. It is not used by the app.

No secret is needed to run the app. No `.env` file is in the repo.

## Runtime state

The market cache is in memory in each Node process. Each instance has its own copy. A restart empties the cache. A new instance fetches the upstream data on its first request (inferred from the code).

Node version: no version is pinned in the repo. There is no `engines` field and no version file.
