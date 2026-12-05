# arc42 architecture documentation

Predictry is one Next.js 14 application. A React page calls three route handlers under `app/api`. The handlers fetch public market lists from Polymarket, Kalshi and Manifold Markets. They keep the merged list in memory for 60 seconds and rank the markets with keyword scoring. There is no database and no login. Each section below covers one arc42 topic.

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Requirements and their status are in the [traceability matrix](../requirements/traceability-matrix.md).
