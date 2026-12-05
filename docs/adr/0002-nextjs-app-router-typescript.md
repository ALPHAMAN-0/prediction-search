# ADR-0002: Next.js App Router with TypeScript

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The app needs one search page and a small JSON API. Both use the same market data types and the same matching code. The project is small, with about 25 source files. `package.json` pins `next` at 14.2.15 and uses React 18. `tsconfig.json` sets `strict` to true. The API routes sit in `app/api/`, next to the page.

## Decision

We build the UI and the JSON API as one Next.js 14 application. It uses the App Router and TypeScript in strict mode.

## Alternatives Considered

### Alternative 1: Single-page React app with a separate API server
- **Pros**: The front end and the back end can be deployed apart.
- **Cons**: Two projects, two deploys, and a shared-types package or copy.
- **Why not**: Not stated in the repo. For a single small app, one project is simpler (inferred).

### Alternative 2: Pages Router
- **Pros**: Older, widely used pattern in Next.js.
- **Cons**: Separate API folder and different data-loading functions.
- **Why not**: Not stated in the repo. The code uses `app/` and route handlers, so the App Router was chosen (inferred).

## Consequences

### Positive
- One repo, one build, one deploy target.
- Shared types in `lib/types.ts` are used by both the UI and the API.
- Route handlers can set `runtime` and `dynamic` per route, as the API routes do.

### Negative
- The server code and the client components are in one project, so the `"use client"` boundary must be kept in mind.
- The project depends on Next.js behaviour for caching, which is why every upstream fetch sets `cache` to `no-store`.

### Risks
- Next.js major version upgrades may change routing or caching. The version is pinned in `package.json`, so upgrades are a deliberate step.
