# 3. Context and scope

## Business context

| Partner | Input to the system | Output from the system |
|---------|--------------------|------------------------|
| User | Typed queries, filter choices, watchlist clicks | Ranked market cards, arbitrage groups, links |
| Polymarket | Open market list (Gamma API) and public search results | Outbound links to `polymarket.com` market pages |
| Kalshi | Open market list (trade API, `api.elections.kalshi.com`) | Outbound links to `kalshi.com` market pages |
| Manifold Markets | Binary market list (`api.manifold.markets`) | Outbound links to the Manifold market URL |

The app is a read-only aggregator. It does not write to any platform.

## Technical context

```mermaid
flowchart LR
    User["User browser"] -->|"HTTPS page and JSON API"| App["Predictry Next.js app"]
    App -->|"market list and public search"| Poly["Polymarket Gamma API"]
    App -->|"open market list"| Kalshi["Kalshi trade API"]
    App -->|"binary market list"| Manifold["Manifold Markets API"]
    User -->|"outbound links"| Poly
    User -->|"outbound links"| Kalshi
    User -->|"outbound links"| Manifold
```

The browser calls the app's own endpoints: `GET /api/search`, `GET /api/arbitrage`, `GET /api/market/[id]` and `GET /api/health`. The server calls the three upstream APIs over HTTPS. Each upstream call has a `user-agent` header that names the app.

## Scope

In scope: the search, filter, arbitrage, watchlist and health features in [section 5](05-building-block-view.md).

Out of scope, as the code shows: trading, user accounts, storage of user data on the server, and price history.
