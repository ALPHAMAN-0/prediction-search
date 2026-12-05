---
status: accepted
date: 2026-10-11
decision-makers: project maintainers
---

# Use Next.js App Router with TypeScript

## Context and Problem Statement

The app needs one search page and a small JSON API. Both use the same market data types and the same matching code. The project is small, with about 25 source files. `package.json` pins `next` at 14.2.15 and uses React 18. `tsconfig.json` sets `strict` to true. The API routes sit in `app/api/`, next to the page. Which framework and language should build the UI and the API?

## Decision Drivers

* The UI and the API share market types and matching code.
* The project is small, so one deployable unit is simpler to run.
* Type safety across the whole codebase.

## Considered Options

* Next.js App Router with TypeScript
* Single-page React app with a separate API server
* Next.js Pages Router

## Decision Outcome

Chosen option: "Next.js App Router with TypeScript", because it puts the UI and the JSON API in one project with one build and one deploy target, and the shared types in `lib/types.ts` serve both.

### Consequences

* Good, because there is one repository, one build and one deploy target.
* Good, because shared types in `lib/types.ts` are used by both the UI and the API.
* Good, because route handlers can set `runtime` and `dynamic` per route, as the API routes do.
* Bad, because server code and client components share one project, so the `"use client"` boundary must be kept in mind.
* Bad, because the project depends on Next.js caching behaviour, which is why every upstream fetch sets `cache` to `no-store`.
* Bad, because Next.js major version upgrades may change routing or caching. The version is pinned in `package.json`, so upgrades are a deliberate step.

### Confirmation

`package.json` pins `next` at 14.2.15, `tsconfig.json` sets `strict` to true, and the routes under `app/api/` set `runtime` and `dynamic` (for example `app/api/search/route.ts`).

## Pros and Cons of the Options

### Single-page React app with a separate API server

* Good, because the front end and the back end can be deployed apart.
* Bad, because it means two projects, two deploys, and a shared-types package or a copy of the types.
* Neutral, because the repo does not state why it was not chosen. For a single small app, one project is simpler (inferred).

### Next.js Pages Router

* Good, because it is an older, widely used pattern in Next.js.
* Bad, because it uses a separate API folder and different data-loading functions.
* Neutral, because the repo does not state why it was not chosen. The code uses `app/` and route handlers, so the App Router was chosen (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `package.json`, `tsconfig.json`, `app/api/search/route.ts`. The first commit that added `package.json` is dated 2026-10-11. The original reasoning was not recorded; points marked (inferred) are reconstructed.
