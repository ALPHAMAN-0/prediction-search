# 12. Glossary

| Term | Meaning in this repo |
|------|----------------------|
| Arbitrage (here) | The same event priced differently on two platforms. The app shows the gap. It does not trade. |
| Activity boost | A small score bonus for markets with volume. Added only when a market already scores above 6. |
| App Router | The Next.js 14 routing model. Pages and route handlers live under `app/`. |
| ArbitrageGroup | The shape returned for one arbitrage group: fingerprint, canonical title, markets and spread. |
| Coverage bonus | Score added in proportion to the share of query tokens found in the title. |
| Cache TTL | Time to live of the in-memory market list. 60 seconds. |
| Client component | A React component marked `"use client"`. It runs in the browser. |
| Closes within | A filter on the closing date, in days. Options: any, 7, 30, 90 and 365 days. |
| Fingerprint | A short key built from a market title. Markets with the same key are grouped as one event. |
| Gamma API | Polymarket's public market data API. The adapter reads it. |
| Manifold | Manifold Markets, one of the three platforms. The adapter reads its binary markets. |
| Market | One tradeable question with YES and NO outcomes. |
| NO price | The price of the NO outcome, from 0 to 1. |
| NormalizedMarket | The one shape every adapter produces. Defined in `lib/types.ts`. |
| Public search | Polymarket's server-side text search. Used for each typed query. |
| Route handler | A function in an `app/api` route file that serves JSON. |
| Spread | The highest YES price minus the lowest YES price in an arbitrage group. |
| Stopword | A common word, such as "the" or "will", that is ignored in search. |
| Synonym expansion | Adding related search terms, such as "bitcoin" for "btc". Based on a fixed table. |
| Watchlist | The set of saved market IDs. Kept in the browser. |
| YES probability | The YES price, read as the market's implied chance of the event. |
| ADR | Architecture decision record. A short note on one decision. |
| arc42 | A template for architecture documentation with 12 sections. |
| Mermaid | A text format for diagrams. GitHub renders it. |
| RTM | Requirements traceability matrix. Links each requirement to design, code and tests. |
| FR and NFR | Functional requirement and non-functional requirement. |
| TTL | Time to live. How long a cached value is kept. |
