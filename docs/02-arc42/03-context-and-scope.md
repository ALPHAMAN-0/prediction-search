# 3. Context and scope

This section shows who uses Predictry, which external APIs it talks to, and where the system's boundary lies.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| End user | Typed queries, filter choices, watchlist clicks | Ranked market cards, arbitrage groups, links |
| Polymarket | Open market list (Gamma API) and public search results | Outbound links to `polymarket.com` market pages |
| Kalshi | Open market list (trade API, `api.elections.kalshi.com`) | Outbound links to `kalshi.com` market pages |
| Manifold Markets | Binary market list (`api.manifold.markets`) | Outbound links to the Manifold market URL |

The app is a read-only aggregator. It does not write to any platform.

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Browser to the app: `GET /api/search`, `GET /api/arbitrage`, `GET /api/market/[id]`, `GET /api/health` | HTTP(S), JSON | Page requests from the Web UI |
| App to Polymarket Gamma API: market list and public search | HTTPS, JSON | `gamma-api.polymarket.com` |
| App to Kalshi Trade API: open markets | HTTPS, JSON | `api.elections.kalshi.com` |
| App to Manifold Markets API: binary markets | HTTPS, JSON | `api.manifold.markets` |
| Browser to platforms: outbound market links | HTTPS | Links on each market card |
| Browser to browser storage: watchlist | Web Storage API | Key `predictry:watchlist:v1` |

The browser calls the app's own endpoints. The server calls the three upstream APIs over HTTPS. Each upstream call has a `user-agent` header that names the app. The app reads no endpoint from an environment variable: the URLs are in the adapter files.

Diagram: [C4 Level 1: System Context](../03-c4-model/01-system-context.md) and [C4 Level 2: Container](../03-c4-model/02-container.md).

## Scope

In scope: the search, filter, arbitrage, watchlist and health features in [section 5](05-building-block-view.md).

Out of scope, as the code shows: trading, user accounts, storage of user data on the server, and price history.

**Evidence:** `lib/sources/polymarket.ts`, `lib/sources/kalshi.ts`, `lib/sources/manifold.ts`, `app/api/search/route.ts`, `app/api/arbitrage/route.ts`, `app/api/market/[id]/route.ts`, `app/api/health/route.ts`, `lib/useWatchlist.ts`
