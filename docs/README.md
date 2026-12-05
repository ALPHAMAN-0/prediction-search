# Predictry: documentation

Predictry (package name `prediction-search`) is one search bar across prediction markets. It searches Polymarket, Kalshi and Manifold Markets and shows prices side by side. The app is a Next.js 14 and TypeScript project with no database and no login.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files sit outside this folder. They were not changed by this documentation.

- [README.md](../README.md): the product README, with its feature list, API table and run steps. Some of its numbers differ from the code; see [RTM](05-rtm/README.md) and [arc42 §11](02-arc42/11-risks-and-technical-debt.md).
- [scripts/BENCHMARK.md](../scripts/BENCHMARK.md): the ten manual search checks that the benchmark script runs.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `0fa0135` | Whole repository. Migrated from the 2026-12-05 layout to the five pillars. |
