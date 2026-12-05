# C4 Level 2: Container, Predictry

This diagram zooms into Predictry and shows its three containers: the web UI that runs in the browser, the Next.js server that runs on Node.js, and the browser's localStorage. It is for technical people.

```mermaid
flowchart TB
    user(["<b>End user</b><br/>[Person]<br/>Searches markets in a browser"])
    subgraph boundary ["Predictry [Software System]"]
        ui["<b>Web UI</b><br/>[Container: React 18 client components, in the browser]<br/>Search page, filters, results, arbitrage and watchlist tabs"]
        server["<b>Predictry server</b><br/>[Container: Next.js 14 on Node.js]<br/>JSON route handlers, in-memory market cache and source adapters"]
        storage[("<b>Browser localStorage</b><br/>[Container: Web Storage]<br/>Watchlist as a JSON array of market IDs")]
    end
    poly["<b>Polymarket Gamma API</b><br/>[External System]<br/>Market lists and public search"]
    kal["<b>Kalshi Trade API</b><br/>[External System]<br/>Open markets"]
    man["<b>Manifold Markets API</b><br/>[External System]<br/>Binary markets"]

    user -->|"Uses<br/>[HTTPS]"| ui
    ui -->|"Calls the search, arbitrage, market and health endpoints using<br/>[JSON/HTTPS]"| server
    ui -->|"Reads and writes the watchlist using<br/>[Web Storage API]"| storage
    server -->|"Reads and searches market data using<br/>[HTTPS/JSON]"| poly
    server -->|"Reads open markets using<br/>[HTTPS/JSON]"| kal
    server -->|"Reads binary markets using<br/>[HTTPS/JSON]"| man

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class user c4person
    class ui,server,storage c4container
    class poly,kal,man c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| End user | Person | Web browser | Uses the search page |
| Web UI | Container | React 18, Tailwind CSS, lucide-react | Renders the page and sends search, filter and arbitrage requests. Interactive files start with `"use client"` |
| Predictry server | Container | Next.js 14 (App Router), Node.js, TypeScript | Serves the JSON API, keeps the merged market list for 60 seconds and calls the three market APIs |
| Browser localStorage | Container (data store) | Web Storage | Keeps the watchlist under the key `predictry:watchlist:v1` |
| Polymarket Gamma API | External system | HTTPS JSON | Polymarket markets and public search |
| Kalshi Trade API | External system | HTTPS JSON | Kalshi open markets |
| Manifold Markets API | External system | HTTPS JSON | Manifold binary markets |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| End user | Web UI | Searches, filters and saves markets | HTTPS |
| Web UI | Predictry server | Calls `GET /api/search`, `GET /api/arbitrage`, `GET /api/market/[id]` and `GET /api/health` | JSON over HTTP(S) |
| Web UI | Browser localStorage | Reads and writes the watchlist | Web Storage API |
| Predictry server | Polymarket Gamma API | Fetches five sorted market pages and runs public search per typed query | HTTPS, JSON |
| Predictry server | Kalshi Trade API | Fetches open markets (first 500) | HTTPS, JSON |
| Predictry server | Manifold Markets API | Fetches binary markets (first 500 by 24-hour volume) | HTTPS, JSON |

The server container does not write to disk or to a database. Its only state is the in-memory cache in each Node process.

**Evidence:** `app/page.tsx`, `app/api/search/route.ts`, `app/api/arbitrage/route.ts`, `app/api/market/[id]/route.ts`, `app/api/health/route.ts`, `lib/aggregator.ts`, `lib/useWatchlist.ts`, `lib/sources/polymarket.ts`, `lib/sources/kalshi.ts`, `lib/sources/manifold.ts`
