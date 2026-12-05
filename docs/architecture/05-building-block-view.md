# 5. Building block view

## Level 1: whole system

```mermaid
flowchart TB
    Page["Home page app/page.tsx"] --> Components["UI components components/"]
    Page --> Watch["Watchlist hook lib/useWatchlist.ts"]
    Page --> SearchAPI["Search route app/api/search/route.ts"]
    Page --> ArbAPI["Arbitrage route app/api/arbitrage/route.ts"]
    SearchAPI --> Agg["Aggregator lib/aggregator.ts"]
    ArbAPI --> Agg
    MarketAPI["Market route app/api/market/id/route.ts"] --> Agg
    HealthAPI["Health route app/api/health/route.ts"] --> Agg
    SearchAPI --> Match["Matching lib/match.ts"]
    ArbAPI --> Match
    Agg --> Sources["Source adapters lib/sources/"]
    Agg --> Match
    Sources --> Upstream["Upstream market APIs"]
    Components --> Format["Formatting lib/format.ts"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Home page | One client page. Search box, filters, tabs for results, arbitrage and watchlist. | `app/page.tsx` |
| Root layout | HTML shell, page metadata, global CSS import. | `app/layout.tsx` |
| Global styles | Tailwind base and custom CSS. | `app/globals.css` |
| UI components | Search box, filter panel, market card, arbitrage list. | `components/` |
| Search API | Merges cached and remote markets, filters, scores, returns JSON. | `app/api/search/route.ts` |
| Arbitrage API | Returns up to 50 arbitrage groups. | `app/api/arbitrage/route.ts` |
| Market API | Returns one market and its arbitrage group, or 404. | `app/api/market/[id]/route.ts` |
| Health API | Returns the total market count and the count per platform. | `app/api/health/route.ts` |
| Aggregator | Holds the merged list in memory for 60 seconds. | `lib/aggregator.ts` |
| Source adapters | Fetch and normalise Polymarket, Kalshi and Manifold data. | `lib/sources/` |
| Matching | Tokenizer, synonyms, scoring, arbitrage fingerprint, filters. | `lib/match.ts` |
| Types | Shared `NormalizedMarket` and `ArbitrageGroup` shapes. | `lib/types.ts` |
| Formatting | Platform labels and colours, percent, money and date text. | `lib/format.ts` |
| Watchlist hook | Saved market IDs in localStorage. | `lib/useWatchlist.ts` |
| Benchmark script | Runs 10 fixed queries against a running server and grades the top hit. Run by hand. | `scripts/benchmark-runner.mjs` |

Note: `lib/types.ts` allows a `metaculus` platform value. No adapter for it exists.

## Level 2: data and matching

```mermaid
flowchart LR
    Agg["aggregator getAllMarkets"] -->|"five parallel pages"| PM["polymarket fetchPolymarket"]
    Agg -->|"one request"| KA["kalshi fetchKalshi"]
    Agg -->|"one request"| MF["manifold fetchManifold"]
    PM --> Infer["inferCategory keyword rules"]
    Search["search route"] -->|"typed query"| PS["polymarket searchPolymarket"]
    Search --> Expand["match expandQuery"]
    Search --> Score["match scoreMarket"]
    Search --> Filter["match applyFilters"]
    Arb["arbitrage routes"] --> Detect["match detectArbitrage"]
```

| Block | Responsibility | Source path and entry point |
|-------|----------------|-----------------------------|
| Cache and merge | 60-second TTL. Concatenates Polymarket, Kalshi and Manifold lists. | `lib/aggregator.ts`: `getAllMarkets`, `getArbitrageOpportunities` |
| Polymarket adapter | Five sorted pages of 500, de-duplicated by ID. Parses outcome prices. | `lib/sources/polymarket.ts`: `fetchPolymarket` |
| Polymarket search | Server-side public search for a typed query, 30 results max. | `lib/sources/polymarket.ts`: `searchPolymarket` |
| Category rules | Keyword regular expressions, first match wins, else "Other". | `lib/sources/polymarket.ts`: `inferCategory` |
| Kalshi adapter | Open markets, first 500. Price is last trade, else bid and ask midpoint. | `lib/sources/kalshi.ts`: `fetchKalshi` |
| Manifold adapter | Binary markets only, first 500 by 24-hour volume. | `lib/sources/manifold.ts`: `fetchManifold` |
| Tokenizer and synonyms | Lowercase, strip symbols, drop stopwords, expand synonyms. | `lib/match.ts`: `tokenize`, `expandQuery`, `SYNONYMS` |
| Scoring | Phrase, token, coverage and volume scoring. | `lib/match.ts`: `scoreMarket` |
| Arbitrage | Groups markets by fingerprint and keeps groups with two platforms and a spread of at least 0.02. | `lib/match.ts`: `detectArbitrage` |
| Filters | Platform, category, YES range, volume and closing time. | `lib/match.ts`: `applyFilters` |

## Frontend components

| Component | Responsibility | Source path |
|-----------|----------------|-------------|
| SearchBar | Input, Enter to search, suggestion chips, and the slash key focuses the input. | `components/SearchBar.tsx` |
| Filters | Platform, category, YES range presets and sliders, closing time. | `components/Filters.tsx` |
| MarketCard | One market: platform badge, title, probability bar, volume, bookmark. | `components/MarketCard.tsx` |
| ArbitrageList | Up to six arbitrage cards with platform prices and spread. | `components/ArbitrageList.tsx` |
