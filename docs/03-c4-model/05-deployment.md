# C4 deployment diagram: local development

The repo has no hosting file (no Dockerfile, compose file, `vercel.json`, `netlify.toml`, `Procfile`, Kubernetes manifest or CI deploy job). Production hosting is not defined. This diagram shows how the app runs on a developer machine, from the README steps `npm install` and `npm run dev`.

```mermaid
flowchart TB
    subgraph machine ["Developer machine [Deployment node: local machine]"]
        browser["<b>Web UI</b><br/>[Container: React 18 in the browser]<br/>Search page"]
        server["<b>Predictry server</b><br/>[Container: Next.js dev server on port 3000]<br/>Route handlers and in-memory market cache"]
    end
    poly["<b>Polymarket Gamma API</b><br/>[External System]"]
    kal["<b>Kalshi Trade API</b><br/>[External System]"]
    man["<b>Manifold Markets API</b><br/>[External System]"]

    browser -->|"Calls the JSON API using<br/>[HTTP to localhost]"| server
    server -->|"Reads market data using<br/>[HTTPS]"| poly
    server -->|"Reads market data using<br/>[HTTPS]"| kal
    server -->|"Reads market data using<br/>[HTTPS]"| man

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class browser,server c4container
    class poly,kal,man c4external
    style machine fill:none,stroke:#444444
```

Production hosting is unknown. Running `npm run build` and then `npm run start` needs a Node.js host that can make outbound HTTPS calls (inferred from the code). The app also needs no environment variable, so the diagram has no configuration node.

**Evidence:** `package.json`, `README.md`, `next.config.js`, `.gitignore`
