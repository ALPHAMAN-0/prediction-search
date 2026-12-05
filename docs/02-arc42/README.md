# arc42 architecture documentation

Predictry is one Next.js 14 application. A React page (the Web UI) calls four route handlers under `app/api`. The handlers fetch public market lists from Polymarket, Kalshi and Manifold Markets. They keep the merged list in memory for 60 seconds and rank the markets with keyword scoring. There is no database and no login. The C4 diagrams that show this are in the [C4 model](../03-c4-model/README.md), and the decisions behind it are in the [ADR index](../04-adr/README.md).

| § | Section | Summary |
|---|---------|---------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | What the search does for a user, and its four quality goals in priority order |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Next.js 14 and TypeScript, no database, no keys, no login, no test suite |
| 3 | [Context and scope](03-context-and-scope.md) | The user and the three market APIs, and what is out of scope |
| 4 | [Solution strategy](04-solution-strategy.md) | One Next.js app, a 60-second in-memory cache, keyless sources, keyword search |
| 5 | [Building block view](05-building-block-view.md) | Every source file and its responsibility, with the component tables |
| 6 | [Runtime view](06-runtime-view.md) | Three scenarios: a search, the arbitrage view and the watchlist |
| 7 | [Deployment view](07-deployment-view.md) | Local run commands, no hosting file, and the configuration (no variables needed) |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Input checks, error handling, caching, storage, security notes |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The seven ADRs, with status and date |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and six checkable quality scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Seventeen items, most important first, with evidence and mitigation |
| 12 | [Glossary](12-glossary.md) | Terms used in the code and in these docs |

## Quick tour

For a ten-minute overview, read section 1 (goals), section 3 (context), section 4 (strategy) and section 5 (building blocks). Then read the [C4 Level 2 container view](../03-c4-model/02-container.md).

Requirements and their status are in the [traceability matrix](../05-rtm/README.md).
