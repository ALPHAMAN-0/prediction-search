# 4. Solution strategy

This section explains the main technology choices and how they meet the quality goals in section 1. The strategy is a small app with one in-memory cache and no database. Each major choice links to its ADR.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Framework: one deployable unit for the page and the JSON API | One Next.js 14 app with the App Router, UI and API in one project, TypeScript in strict mode | [ADR-0002](../04-adr/0002-nextjs-app-router-typescript.md) |
| Freshness (quality goal 2) | A module-level cache holds the merged market list for 60 seconds. No database | [ADR-0003](../04-adr/0003-in-memory-market-cache.md) |
| Data sourcing: three platforms, no secrets | Public, keyless market APIs, one adapter file per platform | [ADR-0004](../04-adr/0004-public-market-apis-without-keys.md) |
| Relevance (quality goal 1) | Token matching, a hand-written synonym table and weighted scores | [ADR-0005](../04-adr/0005-keyword-synonym-scoring-search.md) |
| Arbitrage: same event on two platforms | Group markets by a title fingerprint and keep groups with a spread of at least 0.02 | [ADR-0007](../04-adr/0007-title-fingerprint-arbitrage-detection.md) |
| Simplicity and privacy (quality goal 3): user state | Watchlist in browser localStorage. No accounts, no server storage | [ADR-0006](../04-adr/0006-anonymous-localstorage-watchlist.md) |
| Records: decisions travel with the code | ADRs in `docs/04-adr/`, in MADR format | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |
| Top-level decomposition | Client UI, server route handlers, a shared aggregator and matching layer, one adapter per source | [C4 Level 2](../03-c4-model/02-container.md) |
| Responsiveness (quality goal 4) | Scoring runs in memory over the cached list. The result limit is at most 200 | [section 10](10-quality-requirements.md) |
| Deployment | Not defined in the repo. The app runs with `npm run dev` or `npm run build` and `npm run start` | [section 7](07-deployment-view.md) |

## Other choices (no ADR)

- Styling with Tailwind CSS (inferred: utility classes are used throughout the components). Small scope, so no ADR.
- Category inference by keyword rules in `inferCategory` in `lib/sources/polymarket.ts`. Polymarket does not return a category, so the app guesses one. The Kalshi and Manifold adapters reuse the same rules.
- Polymarket is read as five sorted pages of 500 (by 24-hour volume, total volume, start date, end date and liquidity), so that long-tail markets are not hidden by the busiest sports markets. The code comment says this. The pages are merged and de-duplicated by ID.

Links in this section point to the matching ADR files.

**Evidence:** `package.json`, `lib/aggregator.ts`, `lib/match.ts`, `lib/useWatchlist.ts`, `lib/sources/polymarket.ts`, `docs/04-adr/`
