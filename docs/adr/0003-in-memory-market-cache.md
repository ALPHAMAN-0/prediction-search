# ADR-0003: In-memory market cache with 60 second TTL

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

Each upstream market list is large. The README says the responses exceed 2 MB. The app should show fresh prices, but it should not call three APIs on every keystroke. The repo has no database. The README says "Zero DB" and "in-memory with a 60s cache".

## Decision

We keep the merged, normalised market list in a module-level variable in `lib/aggregator.ts`. It stays for 60 seconds. When it expires, `getAllMarkets` fetches all three sources in parallel.

## Alternatives Considered

### Alternative 1: Next.js fetch cache
- **Pros**: Built into the framework. No custom code.
- **Cons**: The README says the responses exceed 2 MB. The code sets `cache` to `no-store` on each upstream call to avoid the per-fetch cache.
- **Why not**: The README gives the size as the reason for not using it. The app caches the normalised list instead.

### Alternative 2: Database (for example Postgres)
- **Pros**: Survives restarts. Shared between instances.
- **Cons**: A server to run, a schema to keep, and a connection string to protect.
- **Why not**: Not stated in the repo. The README says "Zero DB" (inferred reason: the data is public and short-lived).

### Alternative 3: External cache such as Redis
- **Pros**: Shared between instances.
- **Cons**: Another service to run.
- **Why not**: Not stated in the repo (inferred). The app has no such dependency.

## Consequences

### Positive
- No database, no cache service, no extra setup.
- Prices are at most about 60 seconds old.
- Each request after the first one within 60 seconds does not call upstream.

### Negative
- Each Node process has its own cache. Several instances fetch upstream separately.
- A restart empties the cache, and the next request waits for three fetches.

### Risks
- When the cache is empty, parallel requests each start the three fetches. The code has no in-flight lock. See R-05 in [section 11](../architecture/11-risks-and-technical-debt.md).
- Upstream calls have no timeout. See R-06.
