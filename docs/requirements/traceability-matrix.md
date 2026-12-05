# Requirements traceability matrix

**Last reviewed:** 2026-12-05 (reconstructed from the code and the README)

## Where the requirements come from

- **README.md**: the features, the API table, the search method and the data freshness note. Most functional requirements come from here.
- **Code comments and behaviour**: where the README is silent, the requirement is marked `Inferred from code`.
- **Issues**: the repo has no issue export or tracker file. None were used.

The matrix covers 14 functional requirements (FR) and 7 non-functional requirements (NFR). Each has a design link, the code that implements it, and any test.

## Status legend

| Status | Meaning |
|--------|---------|
| Implemented | The code does what the requirement says. |
| Partial | The code does part of it, or has a known gap. |
| Not implemented | Described in the README or docs but missing in the code. |
| Unverified | Cannot be confirmed by reading the code. Needs a run or a measurement. |

## Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | One search query returns markets from Polymarket, Kalshi and Manifold. | README.md (Polymarket and Kalshi). Manifold from code. | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-public-market-apis-without-keys.md) | `app/api/search/route.ts`, `lib/aggregator.ts`, `lib/sources/polymarket.ts`, `lib/sources/kalshi.ts`, `lib/sources/manifold.ts` | None (no automated test) | Implemented |
| FR-02 | A typed query also searches Polymarket's server-side search, for long-tail topics. | Inferred from code (comment in the search route) | [§6](../architecture/06-runtime-view.md) | `app/api/search/route.ts`, `lib/sources/polymarket.ts` | None (no automated test) | Implemented |
| FR-03 | Query words are expanded with synonyms, for example "btc" to "bitcoin". | README.md ("Semantic expansion") | [ADR-0005](../adr/0005-keyword-synonym-scoring-search.md) | `lib/match.ts` | None (no automated test). Manual check: `scripts/benchmark-runner.mjs` | Implemented |
| FR-04 | Markets are ranked by title, tag, category and phrase matches. | README.md ("How search works") | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-keyword-synonym-scoring-search.md) | `lib/match.ts` | None (no automated test) | Implemented |
| FR-05 | Results can be filtered by platform. | README.md ("Faceted filters") | [§5](../architecture/05-building-block-view.md) | `lib/match.ts`, `components/Filters.tsx`, `app/api/search/route.ts` | None (no automated test) | Implemented |
| FR-06 | Results can be filtered by category. | README.md ("Faceted filters") | [§5](../architecture/05-building-block-view.md) | `lib/match.ts`, `components/Filters.tsx`, `lib/sources/polymarket.ts` | None (no automated test) | Implemented |
| FR-07 | Results can be filtered by YES probability range. | README.md ("Faceted filters") | [§5](../architecture/05-building-block-view.md) | `lib/match.ts`, `components/Filters.tsx` | None (no automated test) | Implemented |
| FR-08 | Results can be filtered by closing time in days. | README.md ("Faceted filters", time-to-close) | [§5](../architecture/05-building-block-view.md) | `lib/match.ts`, `components/Filters.tsx` | None (no automated test) | Implemented |
| FR-09 | Arbitrage groups show the same event priced differently on two platforms. | README.md | [§6](../architecture/06-runtime-view.md), [§11 R-09](../architecture/11-risks-and-technical-debt.md) | `lib/match.ts`, `app/api/arbitrage/route.ts`, `components/ArbitrageList.tsx` | None (no automated test) | Implemented |
| FR-10 | A single market and its related markets can be fetched by ID. | README.md (API table) | [§5](../architecture/05-building-block-view.md) | `app/api/market/[id]/route.ts` | None (no automated test) | Implemented |
| FR-11 | A health endpoint reports market counts per platform. | README.md (API table) | [§8](../architecture/08-crosscutting-concepts.md) | `app/api/health/route.ts` | None (no automated test) | Implemented |
| FR-12 | Markets can be saved to an anonymous watchlist kept in the browser. | README.md | [ADR-0006](../adr/0006-anonymous-localstorage-watchlist.md) | `lib/useWatchlist.ts`, `components/MarketCard.tsx`, `app/page.tsx` | None (no automated test) | Partial |
| FR-13 | Each market card links to the market on its own platform. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `components/MarketCard.tsx`, `components/ArbitrageList.tsx` | None (no automated test) | Implemented |
| FR-14 | A category is inferred from title, description and tags, because Polymarket does not return one. | README.md ("Infer a useful category") | [§4](../architecture/04-solution-strategy.md) | `lib/sources/polymarket.ts` | None (no automated test) | Implemented |
| NFR-01 | Market data is at most about 60 seconds old. | README.md ("Data freshness") | [§10](../architecture/10-quality-requirements.md), [ADR-0003](../adr/0003-in-memory-market-cache.md) | `lib/aggregator.ts` | None (no automated test) | Implemented |
| NFR-02 | A typed query returns scored results in under 100 ms. | README.md (tagline) | [§10](../architecture/10-quality-requirements.md) | `lib/match.ts`, `app/api/search/route.ts` | None (no automated test) | Unverified |
| NFR-03 | The app needs no login and keeps no user data on the server. | README.md ("no login required", "Zero DB, zero auth") | [ADR-0006](../adr/0006-anonymous-localstorage-watchlist.md) | `lib/useWatchlist.ts` | None (no automated test) | Implemented |
| NFR-04 | One failing upstream source does not stop the others. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `lib/sources/polymarket.ts`, `lib/sources/kalshi.ts`, `lib/sources/manifold.ts` | None (no automated test) | Implemented |
| NFR-05 | A search returns at most 200 results. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `app/api/search/route.ts` | None (no automated test) | Implemented |
| NFR-06 | The UI shows a "not financial advice" notice. | README.md (Disclaimer) | [§2](../architecture/02-architecture-constraints.md) | `app/page.tsx` | None (no automated test) | Implemented |
| NFR-07 | The layout adapts to small and large screens. | Inferred from code (responsive Tailwind classes) | [§8](../architecture/08-crosscutting-concepts.md) | `app/page.tsx`, `components/MarketCard.tsx` | None (no automated test) | Unverified |

## Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 14 |
| Non-functional requirements (NFR) | 7 |
| Total requirements | 21 |
| Requirements with automated tests | 0 |
| Implemented | 18 |
| Partial | 1 (FR-12) |
| Unverified | 2 (NFR-02, NFR-07) |
| Not implemented | 0 |

## Gaps

### Requirements without automated tests

All 21 requirements. The repo has no test files and no test script. `scripts/benchmark-runner.mjs` is a manual check. It needs a running server and live upstream APIs, and it is not run in any pipeline.

### Partial and unverified

- FR-12: the Watchlist tab shows only saved markets that are in the first 200 results loaded by the page. See R-10 in [section 11](../architecture/11-risks-and-technical-debt.md).
- NFR-02: no timing data is in the repo. See QS-03 in [section 10](../architecture/10-quality-requirements.md).
- NFR-07: needs a visual check in a browser.

### Documented features that differ from the code

- README "How search works" gives scoring weights of 15 (title), 50 (exact phrase), 0.15 (zero-title penalty) and 20 (coverage). The code uses 25, 80, 0.05 and 30. The code is used. See R-02 in [section 11](../architecture/11-risks-and-technical-debt.md).
- README says description hits score 1 point. The code gives no token score for description. Only an exact phrase match in the description adds 2.
- README architecture diagram shows a database and an auth provider. The code has neither. This is a documentation error, not a missing feature.
- README "Semantic expansion" is a fixed synonym table, not semantic matching.

### Features with no code

None found. The `MAX_PAGES` constant in `lib/sources/polymarket.ts` is unused. It is noted in R-07, not treated as a requirement.
