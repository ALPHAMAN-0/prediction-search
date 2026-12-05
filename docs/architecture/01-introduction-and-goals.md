# 1. Introduction and goals

## Purpose

Predictry gives one search bar for prediction markets. A user types a plain-English question, such as "Fed rate cut" or "btc", and sees matching markets from Polymarket, Kalshi and Manifold Markets in one list. Each card shows the YES and NO prices and a link to the market on its own platform. No login is needed.

## Key features

- One query searches all three platforms. Polymarket also gets a server-side search for long-tail topics. ([RTM FR-01](../requirements/traceability-matrix.md), FR-02)
- Synonym expansion, for example "btc" to "bitcoin". ([FR-03](../requirements/traceability-matrix.md))
- Relevance ranking. ([FR-04](../requirements/traceability-matrix.md))
- Filters for platform, category, YES probability range and closing time. ([FR-05](../requirements/traceability-matrix.md) to FR-08)
- Cross-platform arbitrage view. It lists the same event priced differently on two platforms. ([FR-09](../requirements/traceability-matrix.md))
- Anonymous watchlist saved in the browser. ([FR-12](../requirements/traceability-matrix.md))

## Top quality goals

| Priority | Goal | What it means here | Source |
|----------|------|--------------------|--------|
| 1 | Relevance | The best matching markets come first. | [lib/match.ts](../../lib/match.ts) |
| 2 | Freshness | Market data is at most about 60 seconds old. | README.md, [lib/aggregator.ts](../../lib/aggregator.ts) |
| 3 | Simplicity | No account, no database, no server-side user data. | README.md |
| 4 | Responsiveness | The README targets results in under 100 ms. This is not measured in the repo. | README.md |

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
