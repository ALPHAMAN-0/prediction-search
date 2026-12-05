# 6. Runtime view

Three scenarios cover the main behaviour. Each diagram follows the code in the named files.

## Scenario 1: a user searches

The page sends the query and the filters to `GET /api/search`. The route reads the cached market list. It also asks Polymarket's public search for the query. Then it filters and scores the merged list.

```mermaid
sequenceDiagram
    participant U as User
    participant P as Home page
    participant S as Search route
    participant A as Aggregator
    participant PM as Polymarket API
    participant KA as Kalshi API
    participant MF as Manifold API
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
- If an upstream call fails, that source returns an empty list. The search still returns the other sources.

## Scenario 2: arbitrage groups

`GET /api/arbitrage` returns up to 50 groups. The search route returns up to 20 groups when the page sends `arbitrage=1`. The page shows the first six.

```mermaid
sequenceDiagram
    participant U as User
    participant P as Home page
    participant R as Arbitrage route
    participant A as Aggregator
    participant M as Match module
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

The fingerprint is the first 12 sorted, unique tokens of the title, after removing dates, dollar amounts and the word "will". Two markets with the same fingerprint are treated as the same event.

## Scenario 3: saving to the watchlist

The watchlist lives only in the browser. The server is not involved.

```mermaid
sequenceDiagram
    participant U as User
    participant C as Market card
    participant H as Watchlist hook
    participant L as Browser localStorage
    U->>C: clicks the bookmark icon
    C->>H: toggle market ID
    H->>H: add or remove ID in the set
    H->>L: save all IDs under key predictry watchlist v1
    H-->>C: new set of saved IDs
    C-->>U: bookmark shows filled or empty
```

On load, the hook reads the same key. The Watchlist tab shows saved markets only if they are in the list the page loaded. That list comes from `GET /api/search?limit=200` with no query. See [R-10 in section 11](11-risks-and-technical-debt.md).
