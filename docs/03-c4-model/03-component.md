# C4 Level 3: Component, inside the Predictry server and the Web UI

This diagram zooms into the two containers that have internal structure: the Predictry server (route handlers, aggregator, matching and source adapters) and the Web UI (the page and its components). It is for developers. Each section below is one container.

## Predictry server

```mermaid
flowchart TB
    ui["<b>Web UI</b><br/>[Container: React 18]<br/>Search page and components"]
    subgraph serverBoundary ["Predictry server [Container: Next.js 14 on Node.js]"]
        searchRoute["<b>Search Route</b><br/>[Component: route handler]<br/>Merges, filters, scores and sorts markets for the search"]
        arbRoute["<b>Arbitrage Route</b><br/>[Component: route handler]<br/>Returns up to 50 arbitrage groups"]
        marketRoute["<b>Market Route</b><br/>[Component: route handler]<br/>Returns one market and its arbitrage group, or 404"]
        healthRoute["<b>Health Route</b><br/>[Component: route handler]<br/>Returns the market count per platform"]
        aggregator["<b>Market Aggregator</b><br/>[Component: TypeScript module]<br/>Keeps the merged list in memory for 60 seconds"]
        matching["<b>Matching</b><br/>[Component: TypeScript module]<br/>Tokenizes, expands synonyms, scores, groups arbitrage and filters"]
        polyAdapter["<b>Polymarket Adapter</b><br/>[Component: TypeScript]<br/>Fetches five sorted pages and runs public search"]
        kalAdapter["<b>Kalshi Adapter</b><br/>[Component: TypeScript]<br/>Fetches open markets and sets prices"]
        manAdapter["<b>Manifold Adapter</b><br/>[Component: TypeScript]<br/>Fetches binary markets and sets prices"]
    end
    poly["<b>Polymarket Gamma API</b><br/>[External System]"]
    kal["<b>Kalshi Trade API</b><br/>[External System]"]
    man["<b>Manifold Markets API</b><br/>[External System]"]

    ui -->|"GET /api/search using<br/>[JSON/HTTPS]"| searchRoute
    ui -->|"GET /api/arbitrage using<br/>[JSON/HTTPS]"| arbRoute
    ui -->|"GET /api/market/id using<br/>[JSON/HTTPS]"| marketRoute
    ui -->|"GET /api/health using<br/>[JSON/HTTPS]"| healthRoute
    searchRoute -->|"Gets the merged list from"| aggregator
    searchRoute -->|"Filters, expands and scores with"| matching
    searchRoute -->|"Runs public search for a typed query through"| polyAdapter
    arbRoute -->|"Gets the merged list from"| aggregator
    marketRoute -->|"Gets the merged list from"| aggregator
    healthRoute -->|"Gets the merged list from"| aggregator
    aggregator -->|"Fetches five sorted pages through"| polyAdapter
    aggregator -->|"Fetches open markets through"| kalAdapter
    aggregator -->|"Fetches binary markets through"| manAdapter
    aggregator -->|"Groups arbitrage with"| matching
    polyAdapter -->|"Reads markets using<br/>[HTTPS/JSON]"| poly
    kalAdapter -->|"Reads open markets using<br/>[HTTPS/JSON]"| kal
    manAdapter -->|"Reads binary markets using<br/>[HTTPS/JSON]"| man

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class ui c4container
    class searchRoute,arbRoute,marketRoute,healthRoute,aggregator,matching,polyAdapter,kalAdapter,manAdapter c4component
    class poly,kal,man c4external
    style serverBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Search Route | Component | Route handler | Merges cached and remote markets, filters, scores, sorts and returns JSON | `app/api/search/route.ts` |
| Arbitrage Route | Component | Route handler | Returns up to 50 arbitrage groups | `app/api/arbitrage/route.ts` |
| Market Route | Component | Route handler | Returns one market and its arbitrage group, or 404 | `app/api/market/[id]/route.ts` |
| Health Route | Component | Route handler | Returns the total market count and the count per platform | `app/api/health/route.ts` |
| Market Aggregator | Component | TypeScript | Holds the merged list for 60 seconds and calls the three adapters in parallel | `lib/aggregator.ts` |
| Matching | Component | TypeScript | Tokenizer, synonym table, scoring, arbitrage fingerprint and filters | `lib/match.ts` |
| Polymarket Adapter | Component | TypeScript | Fetches five sorted pages of 500 and public search results, and infers the category | `lib/sources/polymarket.ts` |
| Kalshi Adapter | Component | TypeScript | Fetches the first 500 open markets; price is last trade, else the bid and ask midpoint | `lib/sources/kalshi.ts` |
| Manifold Adapter | Component | TypeScript | Fetches the first 500 markets by 24-hour volume and keeps binary ones | `lib/sources/manifold.ts` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Web UI | Search Route | Sends the query, filters, limit and the arbitrage flag | JSON over HTTPS |
| Web UI | Arbitrage Route | Requests arbitrage groups for the Arbitrage tab | JSON over HTTPS |
| Web UI | Market Route | Requests one market by ID | JSON over HTTPS |
| Web UI | Health Route | Requests the status and market counts | JSON over HTTPS |
| Search Route | Market Aggregator | Gets the merged market list | In-process call |
| Search Route | Matching | Filters, expands the query and scores each market | In-process call |
| Search Route | Polymarket Adapter | Runs public search for the typed query (30 results maximum) | In-process call |
| Arbitrage Route | Market Aggregator | Gets the merged market list | In-process call |
| Market Route | Market Aggregator | Gets the merged market list | In-process call |
| Health Route | Market Aggregator | Gets the merged market list | In-process call |
| Market Aggregator | Polymarket Adapter | Fetches the market pages | In-process call |
| Market Aggregator | Kalshi Adapter | Fetches open markets | In-process call |
| Market Aggregator | Manifold Adapter | Fetches binary markets | In-process call |
| Market Aggregator | Matching | Groups markets into arbitrage groups with a minimum spread of 0.02 | In-process call |
| Polymarket Adapter | Polymarket Gamma API | Reads market pages and public search | HTTPS, JSON |
| Kalshi Adapter | Kalshi Trade API | Reads open markets | HTTPS, JSON |
| Manifold Adapter | Manifold Markets API | Reads binary markets | HTTPS, JSON |

**Evidence:** `app/api/search/route.ts`, `app/api/arbitrage/route.ts`, `app/api/market/[id]/route.ts`, `app/api/health/route.ts`, `lib/aggregator.ts`, `lib/match.ts`, `lib/sources/polymarket.ts`, `lib/sources/kalshi.ts`, `lib/sources/manifold.ts`

## Web UI

```mermaid
flowchart TB
    server["<b>Predictry server</b><br/>[Container: Next.js 14 route handlers]"]
    storage[("<b>Browser localStorage</b><br/>[Container: Web Storage]")]
    subgraph uiBoundary ["Web UI [Container: React 18 client components]"]
        home["<b>Home Page</b><br/>[Component: client component]<br/>Holds the query, tabs and filter state and loads results"]
        searchBar["<b>Search Bar</b><br/>[Component: React]<br/>Search input, Enter to search, suggestion chips, slash key focuses it"]
        filters["<b>Filters</b><br/>[Component: React]<br/>Platform, category, YES range and closing time"]
        card["<b>Market Card</b><br/>[Component: React]<br/>One market with prices, volume, bookmark and platform link"]
        arbList["<b>Arbitrage List</b><br/>[Component: React]<br/>Up to six arbitrage cards with platform prices and spread"]
        watch["<b>Watchlist Hook</b><br/>[Component: React hook]<br/>Reads and writes the saved market IDs"]
    end

    home -->|"Uses"| searchBar
    home -->|"Uses"| filters
    home -->|"Renders"| card
    home -->|"Renders"| arbList
    home -->|"Uses"| watch
    home -->|"Requests search and arbitrage data using<br/>[JSON/HTTPS]"| server
    card -->|"Toggles a saved market through"| watch
    watch -->|"Reads and writes<br/>[Web Storage API]"| storage

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class server,storage c4container
    class home,searchBar,filters,card,arbList,watch c4component
    style uiBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Home Page | Component | React client component | Holds the query, the tabs and the filter state; loads results and the watchlist tab | `app/page.tsx` |
| Search Bar | Component | React | Input, Enter to search, suggestion chips, and the slash key focuses the input | `components/SearchBar.tsx` |
| Filters | Component | React | Platform, category, YES range presets and sliders, closing time | `components/Filters.tsx` |
| Market Card | Component | React | One market: platform badge, title, probability bar, volume, bookmark, link | `components/MarketCard.tsx` |
| Arbitrage List | Component | React | Up to six arbitrage cards with platform prices and spread | `components/ArbitrageList.tsx` |
| Watchlist Hook | Component | React hook | Reads the saved IDs on load and writes them on each change | `lib/useWatchlist.ts` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Home Page | Search Bar | Passes the query and submit action | React props |
| Home Page | Filters | Passes the filter values and their setters | React props |
| Home Page | Market Card | Renders each result | React props |
| Home Page | Arbitrage List | Renders the arbitrage groups | React props |
| Home Page | Watchlist Hook | Reads the saved IDs and the toggle | React hook |
| Home Page | Predictry server | Requests `GET /api/search` and `GET /api/search?limit=200` for the Watchlist tab | JSON over HTTPS |
| Market Card | Watchlist Hook | Toggles a market in the watchlist | Function call |
| Watchlist Hook | Browser localStorage | Reads and writes the key `predictry:watchlist:v1` | Web Storage API |

**Evidence:** `app/page.tsx`, `components/SearchBar.tsx`, `components/Filters.tsx`, `components/MarketCard.tsx`, `components/ArbitrageList.tsx`, `lib/useWatchlist.ts`
