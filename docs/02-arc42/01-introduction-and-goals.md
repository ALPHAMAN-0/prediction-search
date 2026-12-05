# 1. Introduction and goals

This section says what Predictry is for, the features that matter most, and the quality goals in priority order.

## Purpose

Predictry gives one search bar for prediction markets. A user types a plain-English question, such as "Fed rate cut" or "btc", and sees matching markets from Polymarket, Kalshi and Manifold Markets in one list. Each card shows the YES and NO prices and a link to the market on its own platform. No login is needed.

## Key features

- One query searches all three platforms. Polymarket also gets a server-side search for long-tail topics. ([RTM FR-01](../05-rtm/README.md#functional-requirements), FR-02)
- Synonym expansion, for example "btc" to "bitcoin". ([FR-03](../05-rtm/README.md#functional-requirements))
- Relevance ranking. ([FR-04](../05-rtm/README.md#functional-requirements))
- Filters for platform, category, YES probability range and closing time. ([FR-05](../05-rtm/README.md#functional-requirements) to FR-08)
- Cross-platform arbitrage view. It lists the same event priced differently on two platforms. ([FR-09](../05-rtm/README.md#functional-requirements))
- Anonymous watchlist saved in the browser. ([FR-12](../05-rtm/README.md#functional-requirements))

The full list of requirements, with status and tests, is in the [RTM](../05-rtm/README.md).

## Top quality goals

| Priority | Quality goal | Motivation | Related requirement |
|----------|--------------|------------|---------------------|
| 1 | Relevance | The best matching markets come first. The ranking is the core of the search. | FR-04 ([RTM](../05-rtm/README.md#functional-requirements)) |
| 2 | Freshness | Market data is at most about 60 seconds old. The README states this. | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Simplicity | No account, no database and no server-side user data. The README states this. | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Responsiveness | The README targets results in under 100 ms. This is not measured in the repo. | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

Details are in [section 10](10-quality-requirements.md).

## Stakeholders

| Role | Interest |
|------|----------|
| End user (inferred) | Finds markets quickly and compares prices across platforms. |
| Repository owner (inferred) | Maintains the app and this documentation. The repo names no other maintainers. |
| Upstream platforms | Publish the market data. The app reads it and links users back to them. |

## Scope note

The README says the app searches "Polymarket + Kalshi". The code also fetches Manifold Markets. This documentation follows the code.

The README disclaimer applies: "Not financial advice. Prediction markets can be illiquid and prices can be stale."

**Evidence:** `README.md`, `app/page.tsx`, `lib/aggregator.ts`, `lib/sources/manifold.ts`, `lib/match.ts`, `lib/useWatchlist.ts`
