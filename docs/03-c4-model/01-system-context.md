# C4 Level 1: System context, Predictry

This diagram shows Predictry as one box, the person who searches with it, and the three public market APIs it reads. It is for everyone.

```mermaid
flowchart TB
    user(["<b>End user</b><br/>[Person]<br/>Searches prediction markets and compares prices"])
    app["<b>Predictry</b><br/>[Software System]<br/>One search bar across prediction markets"]
    poly["<b>Polymarket Gamma API</b><br/>[External System]<br/>Market lists and public text search"]
    kal["<b>Kalshi Trade API</b><br/>[External System]<br/>Open market list"]
    man["<b>Manifold Markets API</b><br/>[External System]<br/>Binary market list"]

    user -->|"Searches, filters and saves markets using<br/>[HTTPS]"| app
    app -->|"Reads market lists and runs public search using<br/>[HTTPS/JSON]"| poly
    app -->|"Reads open markets using<br/>[HTTPS/JSON]"| kal
    app -->|"Reads binary markets using<br/>[HTTPS/JSON]"| man

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class user c4person
    class app c4system
    class poly,kal,man c4external
```

The end user also follows the outbound links on each market card to the market page on its own platform. Those links leave the system and are not drawn.

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| End user | Person | Web browser | Searches, filters, compares prices and saves markets to the watchlist |
| Predictry | Software system | Next.js 14, React 18, TypeScript | Searches and ranks markets from three platforms in one list |
| Polymarket Gamma API | External system | HTTPS JSON | Source of Polymarket market lists and the public text search |
| Kalshi Trade API | External system | HTTPS JSON | Source of Kalshi open markets |
| Manifold Markets API | External system | HTTPS JSON | Source of Manifold binary markets |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| End user | Predictry | Searches, filters and saves markets | HTTPS |
| Predictry | Polymarket Gamma API | Reads market lists and runs public search | HTTPS, JSON |
| Predictry | Kalshi Trade API | Reads open markets | HTTPS, JSON |
| Predictry | Manifold Markets API | Reads binary markets | HTTPS, JSON |

The Polymarket base URL is `gamma-api.polymarket.com`, the Kalshi URL is `api.elections.kalshi.com` and the Manifold URL is `api.manifold.markets`. The app has no database and no login, so no other system appears here.

**Evidence:** `lib/sources/polymarket.ts`, `lib/sources/kalshi.ts`, `lib/sources/manifold.ts`, `components/MarketCard.tsx`, `README.md`
