# 6. Runtime view

This section follows three scenarios through the code: a search, the arbitrage view, and saving to the watchlist. The participant names match the [C4 model](../03-c4-model/README.md).

## Scenario 1: a user searches

The page sends the query and the filters to `GET /api/search`. The route reads the cached market list. If the query is not empty, it also asks Polymarket's public search for the query. Then it filters and scores the merged list.

```mermaid
sequenceDiagram
    participant U as End user
    participant P as Web UI
    participant S as Search Route
    participant A as Market Aggregator
    participant PM as Polymarket Gamma API
    participant KA as Kalshi Trade API
    participant MF as Manifold Markets API
    U->>P: types query and presses Enter
    P->>S: GET search with q, filters, limit and arbitrage 1
    S->>A: getAllMarkets
    alt cache empty or older than 60 seconds
        A->>PM: five sorted market pages
        A->>KA: open markets
        A->>MF: binary markets
    end
    A-->>S: merged list
    S->>PM: public search for the query
    S->>S: merge by ID, filter, score, sort
    S-->>P: JSON with results, counts, expanded terms and arbitrage groups
    P-->>U: result cards and arbitrage cards
```

Notes from the code:

- The `expanded` list in the response comes from `expandQuery`. The page shows the first eight terms.
- With no query, results are sorted by 24-hour volume. Scoring is skipped.
- A query with a score of 0 is dropped.
- A result is kept only if it scores above zero. The limit defaults to 60 and is clamped to 1 to 200.
- If an upstream call fails, that source returns an empty list. The search still returns the other sources.

**Evidence:** `app/api/search/route.ts`, `lib/aggregator.ts`, `lib/match.ts`, `lib/sources/polymarket.ts`, `app/page.tsx`

## Scenario 2: arbitrage groups

`GET /api/arbitrage` returns up to 50 groups. The search route returns up to 20 groups when the page sends `arbitrage=1`. The page shows the first six.

```mermaid
sequenceDiagram
    participant U as End user
    participant P as Web UI
    participant R as Arbitrage Route
    participant A as Market Aggregator
    participant M as Matching
    U->>P: opens the Arbitrage tab
    P->>R: GET arbitrage
    R->>A: getAllMarkets
    A-->>R: merged list
    R->>M: detectArbitrage with min spread 0.02
    M->>M: group by title fingerprint
    M->>M: keep groups with two platforms and spread of at least 0.02
    M-->>R: groups sorted by spread
    R-->>P: count and up to 50 groups
    P-->>U: cards with platform prices and spread
```

The fingerprint is the first 12 sorted, unique tokens of the title, after removing dates, dollar amounts and the word "will". Two markets with the same fingerprint are treated as the same event (see [ADR-0007](../04-adr/0007-title-fingerprint-arbitrage-detection.md)).

**Evidence:** `app/api/arbitrage/route.ts`, `app/api/search/route.ts`, `lib/match.ts`, `lib/aggregator.ts`, `components/ArbitrageList.tsx`

## Scenario 3: saving to the watchlist

The watchlist lives only in the browser. The server is not involved.

```mermaid
sequenceDiagram
    participant U as End user
    participant C as Market Card
    participant H as Watchlist Hook
    participant L as Browser localStorage
    U->>C: clicks the bookmark icon
    C->>H: toggle market ID
    H->>H: add or remove ID in the set
    H->>L: save all IDs under key predictry:watchlist:v1
    H-->>C: new set of saved IDs
    C-->>U: bookmark shows filled or empty
```

On load, the hook reads the same key. The Watchlist tab shows saved markets only if they are in the list the page loaded. That list comes from `GET /api/search?limit=200` with no query. See R-10 in [section 11](11-risks-and-technical-debt.md).

**Evidence:** `lib/useWatchlist.ts`, `components/MarketCard.tsx`, `app/page.tsx`
