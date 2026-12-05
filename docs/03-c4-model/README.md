# C4 model: architecture diagrams

The C4 model (https://c4model.com, by Simon Brown) shows the architecture as a set of maps at different zoom levels: first the whole system, then its containers, then the components inside one container. These diagrams are the single source for the diagrams in [arc42](../02-arc42/README.md).

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | Predictry as one box, its user and the external market APIs | Everyone |
| 2 | [Container](02-container.md) | The web UI, the Next.js server and the browser storage, and how they talk | Technical people |
| 3 | [Component](03-component.md) | The route handlers, market aggregator, matching and source adapters inside the server, and the UI components | Developers |
| 4 | [Code](04-code.md) | The core data types (`NormalizedMarket`, `ArbitrageGroup`) | Developers |
| + | [Deployment](05-deployment.md) | Where the parts run in local development | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow points one way and has a label: what it does, and the protocol or technology.
3. Every diagram has a heading that says its level and scope, and this legend applies to all of them.
4. No diagram has more than about 15 elements. The component level is split by container.
5. Names are the same on every level, in arc42, in the ADRs and in the RTM. The names are: End user, Predictry, Web UI, Predictry server, Browser localStorage, Polymarket Gamma API, Kalshi Trade API, Manifold Markets API.
6. Only what the code shows is drawn. An arrow that is platform behaviour, such as the browser running the bundle, is marked `(inferred)` in its label.

**Evidence:** `app/`, `components/`, `lib/`, `next.config.js`, `package.json`
