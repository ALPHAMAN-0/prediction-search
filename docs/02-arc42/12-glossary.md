# 12. Glossary

This section defines the terms used in the code and in these docs, sorted alphabetically.

| Term | Definition |
|------|------------|
| ADR | Architecture decision record. A short note on one decision, in MADR format. See [section 9](09-architecture-decisions.md). |
| Activity boost | A small score bonus for markets with volume. Added only when a market already scores above 6. |
| App Router | The Next.js 14 routing model. Pages and route handlers live under `app/`. |
| Arbitrage (here) | The same event priced differently on two platforms. The app shows the gap. It does not trade. |
| ArbitrageGroup | The shape returned for one arbitrage group: fingerprint, canonical title, markets and spread. |
| arc42 | A template for architecture documentation with 12 sections. This folder is one. |
| C4 model | A set of diagram levels (context, container, component, code) for software architecture. See [C4 model](../03-c4-model/README.md). |
| Cache TTL | Time to live of the in-memory market list. 60 seconds. |
| Client component | A React component marked `"use client"`. It runs in the browser. |
| Closes within | A filter on the closing date, in days. Options: any, 7, 30, 90 and 365 days. |
| Container (C4) | A part that runs or stores data on its own: the Web UI, the Predictry server, or the browser storage. Not the same as a Docker container. |
| Coverage bonus | Score added in proportion to the share of query tokens found in the title. |
| Fingerprint | A short key built from a market title. Markets with the same key are grouped as one event. |
| FR and NFR | Functional requirement and non-functional requirement. See the [RTM](../05-rtm/README.md). |
| Gamma API | Polymarket's public market data API. The adapter reads it. |
| MADR | Markdown Architectural Decision Records, the ADR format used here. See [ADR index](../04-adr/README.md). |
| Manifold | Manifold Markets, one of the three platforms. The adapter reads its binary markets. |
| Market | One tradeable question with YES and NO outcomes. |
| Mermaid | A text format for diagrams. GitHub renders it. |
| NO price | The price of the NO outcome, from 0 to 1. |
| NormalizedMarket | The one shape every adapter produces. Defined in `lib/types.ts`. |
| Public search | Polymarket's server-side text search. Used for each typed query. |
| Route handler | A function in an `app/api` route file that serves JSON. |
| RTM | Requirements traceability matrix. Links each requirement to design, code and tests. |
| Spread | The highest YES price minus the lowest YES price in an arbitrage group. |
| Stopword | A common word, such as "the" or "will", that is ignored in search. |
| Synonym expansion | Adding related search terms, such as "bitcoin" for "btc". Based on a fixed table. |
| TTL | Time to live. How long a cached value is kept. |
| Watchlist | The set of saved market IDs. Kept in the browser. |
| YES probability | The YES price, read as the market's implied chance of the event. |

**Evidence:** `lib/types.ts`, `lib/match.ts`, `lib/aggregator.ts`, `lib/useWatchlist.ts`, `components/Filters.tsx`, `README.md`
