# 5. Building block view

This section describes the source files that make up the app, level by level. The C4 diagrams are in the [C4 model](../03-c4-model/README.md).

## Level 1: whole system

The whole system is one Next.js app. Its containers are the Web UI (runs in the browser), the Predictry server (Next.js route handlers on Node.js) and the browser's localStorage. See [C4 Level 2: Container](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Home Page | One client page. Search box, filters, tabs for results, arbitrage and watchlist. | `app/page.tsx` |
| Root layout | HTML shell, page metadata, global CSS import. | `app/layout.tsx` |
| Global styles | Tailwind base and custom CSS. | `app/globals.css` |
| UI components | Search Bar, Filters, Market Card, Arbitrage List. | `components/` |
| Search Route | Merges cached and remote markets, filters, scores, returns JSON. | `app/api/search/route.ts` |
| Arbitrage Route | Returns up to 50 arbitrage groups. | `app/api/arbitrage/route.ts` |
| Market Route | Returns one market and its arbitrage group, or 404. | `app/api/market/[id]/route.ts` |
| Health Route | Returns the total market count and the count per platform. | `app/api/health/route.ts` |
| Market Aggregator | Holds the merged list in memory for 60 seconds. | `lib/aggregator.ts` |
| Source adapters | Fetch and normalise Polymarket, Kalshi and Manifold data. | `lib/sources/` |
| Matching | Tokenizer, synonyms, scoring, arbitrage fingerprint, filters. | `lib/match.ts` |
| Types | Shared `NormalizedMarket` and `ArbitrageGroup` shapes. | `lib/types.ts` |
| Formatting | Platform labels and colours, percent, money and date text. | `lib/format.ts` |
| Watchlist hook | Saved market IDs in localStorage. | `lib/useWatchlist.ts` |
| Benchmark script | Runs 10 fixed queries against a running server and grades the top hit. Run by hand. | `scripts/benchmark-runner.mjs` |

`lib/types.ts` allows a `metaculus` platform value. No adapter for it exists.

## Level 2: server containers

Diagram: [C4 Level 3: Component](../03-c4-model/03-component.md), section "Predictry server".

```mermaid
flowchart TB
    Page["Home Page app/page.tsx"] --> Components["UI components components/"]
    Page --> Watch["Watchlist Hook lib/useWatchlist.ts"]
    Page --> SearchAPI["Search Route app/api/search/route.ts"]
    Page --> ArbAPI["Arbitrage Route app/api/arbitrage/route.ts"]
    SearchAPI --> Agg["Market Aggregator lib/aggregator.ts"]
    ArbAPI --> Agg
    MarketAPI["Market Route app/api/market/id/route.ts"] --> Agg
    HealthAPI["Health Route app/api/health/route.ts"] --> Agg
    SearchAPI --> Match["Matching lib/match.ts"]
    ArbAPI --> Match
    Agg --> Sources["Source adapters lib/sources/"]
    Agg --> Match
    Sources --> Upstream["Upstream market APIs"]
    Components --> Format["Formatting lib/format.ts"]
```

| Building block | Responsibility | Source path and entry point |
|----------------|----------------|-----------------------------|
| Market Aggregator | 60-second TTL. Concatenates Polymarket, Kalshi and Manifold lists. | `lib/aggregator.ts`: `getAllMarkets`, `getArbitrageOpportunities` |
| Polymarket Adapter | Five sorted pages of 500, de-duplicated by ID. Parses outcome prices. | `lib/sources/polymarket.ts`: `fetchPolymarket` |
| Polymarket public search | Server-side public search for a typed query, 30 results maximum. Errors return an empty list. | `lib/sources/polymarket.ts`: `searchPolymarket` |
| Category rules | Keyword regular expressions, first match wins, else "Other". | `lib/sources/polymarket.ts`: `inferCategory` |
| Kalshi Adapter | Open markets, first 500. Price is last trade, else bid and ask midpoint. | `lib/sources/kalshi.ts`: `fetchKalshi` |
| Manifold Adapter | Binary markets only, first 500 by 24-hour volume. | `lib/sources/manifold.ts`: `fetchManifold` |
| Tokenizer and synonyms | Lowercase, strip symbols, drop stopwords, expand synonyms. | `lib/match.ts`: `tokenize`, `expandQuery`, `SYNONYMS` |
| Scoring | Phrase, token, coverage and volume scoring. | `lib/match.ts`: `scoreMarket` |
| Arbitrage grouping | Groups markets by fingerprint and keeps groups with two platforms and a spread of at least 0.02. | `lib/match.ts`: `detectArbitrage` |
| Filters | Platform, category, YES range, 24-hour volume and closing time. | `lib/match.ts`: `applyFilters` |

## Level 2: Web UI components

Diagram: [C4 Level 3: Component](../03-c4-model/03-component.md), section "Web UI".

| Component | Responsibility | Source path |
|-----------|----------------|-------------|
| Search Bar | Input, Enter to search, suggestion chips, and the slash key focuses the input. | `components/SearchBar.tsx` |
| Filters | Platform, category, YES range presets and sliders, closing time (any, 7, 30, 90 or 365 days). | `components/Filters.tsx` |
| Market Card | One market: platform badge, title, probability bar, volume, bookmark, platform link. | `components/MarketCard.tsx` |
| Arbitrage List | Up to six arbitrage cards with platform prices and spread. | `components/ArbitrageList.tsx` |

**Evidence:** `app/page.tsx`, `app/layout.tsx`, `app/api/*/route.ts`, `app/api/market/[id]/route.ts`, `lib/aggregator.ts`, `lib/match.ts`, `lib/sources/*.ts`, `lib/types.ts`, `lib/format.ts`, `components/*.tsx`, `scripts/benchmark-runner.mjs`
