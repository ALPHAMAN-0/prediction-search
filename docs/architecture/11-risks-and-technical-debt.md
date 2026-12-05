# 11. Risks and technical debt

Each item lists the evidence in the code and a suggested mitigation. Nothing here has been changed in the code.

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R-01 | No automated tests. | No test files and no test script in package.json. The only check is `scripts/benchmark-runner.mjs`, which needs a live server and live upstream APIs. | Add unit tests for `tokenize`, `scoreMarket`, `detectArbitrage` and `applyFilters` in `lib/match.ts`. Run them in CI. Keep the benchmark as a smoke check. |
| R-02 | README and code disagree. | README gives title hit 15, phrase 50, zero-title penalty 0.15, coverage 20 and "description hits 1 point". Code uses 25, 80, 0.05, 30 and no description token score (only the phrase check, +2). README says "top 200 Polymarket markets". Code fetches up to 2,500 before de-duplication. README search section omits Manifold. | Update the README in the same change as any scoring change. This documentation follows the code. |
| R-03 | Health route always says ok. | `app/api/health/route.ts` returns `ok: true` even when `total` is 0 because every source failed. | Return a failure status, or a `degraded` flag, when a source is empty. |
| R-04 | Unthrottled outbound calls per search. | Each typed query calls Polymarket public search. Search results are not cached. The API has no rate limit. | Cache results per normalised query for a short time. Add rate limiting at the host or proxy. |
| R-05 | Cold cache stampede. | `getAllMarkets` in `lib/aggregator.ts` stores the result only after all fetches finish. Parallel requests on an empty cache each start all three fetches. | Store the in-flight promise in the cache so that parallel callers wait for one fetch. |
| R-06 | No timeouts on upstream calls. | `fetch` calls in `lib/sources/` set no timeout. A hung upstream holds the request. | Add an `AbortSignal.timeout` to each fetch. |
| R-07 | Unused constant and partial pagination. | `MAX_PAGES` in `lib/sources/polymarket.ts` is never used. Kalshi reads only the first 500 open markets and does not follow a cursor. | Remove the constant or implement paging. Document the limit where it applies. |
| R-08 | Polymarket is all or nothing. | `fetchPolymarket` uses `Promise.all` over five pages. One failed page drops all Polymarket data. | Use `Promise.allSettled` and keep the pages that succeeded. |
| R-09 | Arbitrage can pair unrelated markets. | `fingerprint` in `lib/match.ts` uses the first 12 sorted tokens of the title. It does not check the direction (YES or NO) or the close dates. | Compare close dates and resolution text. Label results as "possible" in the UI. |
| R-10 | Watchlist tab shows only some saved markets. | The page loads `GET /api/search?limit=200` with no query. Saved markets outside the top 200 do not appear in the Watchlist tab. | Fetch saved markets by ID, or keep a snapshot of each saved market in localStorage. |
| R-11 | Upstream link used as is. | `lib/sources/manifold.ts` copies `m.url` from the API. `components/MarketCard.tsx` and `components/ArbitrageList.tsx` use it as an `href`. | Accept only HTTPS links to the known platform hosts. |
| R-12 | Lint script without config. | `npm run lint` calls `next lint`. No ESLint config file is in the repo (inferred). | Add a config, or remove the script. |
| R-13 | Port mismatch. | README says the dev server runs on port 3000. `scripts/benchmark-runner.mjs` defaults to port 3210. | Align the README and the script, or document the `BASE` variable. |
| R-14 | Search cost grows with market count. | `scoreMarket` runs for every cached market on each query. It builds regular expressions for each token variant. The repo has no timing data. | Measure with the benchmark. Compile patterns once per query. Pre-index tokens. |
| R-15 | Unofficial or changing upstream endpoints. | Endpoints are hard-coded in the adapters. Their stability is not documented in the repo. | Keep each adapter isolated (already done). Add a contract check for the fields the code uses. |
| R-16 | Naming and diagram drift. | The product is "Predictry" and the package is `prediction-search`. The README diagram shows a database and an auth provider, which the code does not have. `lib/types.ts` lists a `metaculus` platform with no adapter. | Fix the README diagram. Remove the unused platform value or add its adapter. |

## Secrets

No secret, token or key was found in the repo. The app reads no environment variables. No `.env` file exists.
