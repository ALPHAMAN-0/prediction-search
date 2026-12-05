# 4. Solution strategy

The strategy is a small, stateless-looking app with one in-memory cache. Every choice below is backed by an ADR.

| Area | Choice | Why (short) | ADR |
|------|--------|-------------|-----|
| Framework | One Next.js 14 app: UI and JSON API in one project, TypeScript | One deploy, one language, no separate API server | [ADR-0002](../adr/0002-nextjs-app-router-typescript.md) |
| Data store | None on disk. A module-level cache holds the merged market list for 60 seconds | Freshness without a database | [ADR-0003](../adr/0003-in-memory-market-cache.md) |
| Data sourcing | Public, keyless market APIs, one adapter file per platform | No secrets to manage, each platform isolated | [ADR-0004](../adr/0004-public-market-apis-without-keys.md) |
| Search | Token matching, a hand-written synonym table and weighted scores | Explainable and tunable without a search service | [ADR-0005](../adr/0005-keyword-synonym-scoring-search.md) |
| User state | Watchlist in browser localStorage | No accounts, no server storage | [ADR-0006](../adr/0006-anonymous-localstorage-watchlist.md) |
| Records | ADRs in this repo | Decisions travel with the code | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

## Other choices (no ADR)

- Styling with Tailwind CSS (inferred: utility classes are used throughout the components). Small scope, so no ADR.
- Arbitrage detection by a title fingerprint (`fingerprint` and `detectArbitrage` in lib/match.ts). It is a heuristic. See [section 11](11-risks-and-technical-debt.md).
- Category inference by keyword rules in `inferCategory` in lib/sources/polymarket.ts. Polymarket does not return a category, so the app guesses one.

Links in this section point to the matching ADR files.
