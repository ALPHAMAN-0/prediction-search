# ADR-0004: Public market APIs without keys

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The app needs live market lists and prices from Polymarket, Kalshi and Manifold Markets. The adapter files call public endpoints with no authentication header. No environment variable is read by the app. The README says the app is "no login required".

## Decision

We read market data from public, keyless endpoints. Each platform has one adapter in `lib/sources/`. Each adapter converts its data into the shared `NormalizedMarket` shape from `lib/types.ts`.

## Alternatives Considered

### Alternative 1: Paid data vendor
- **Pros**: Stable contracts and support.
- **Cons**: Cost, and an API key to manage.
- **Why not**: Not stated in the repo (inferred). The app has no budget or key handling.

### Alternative 2: Scraping the platform websites
- **Pros**: Works without an API.
- **Cons**: Fragile to page changes. Often against terms of use.
- **Why not**: Not stated in the repo (inferred). The adapters parse JSON responses.

### Alternative 3: One platform only
- **Pros**: Simpler code and one data format.
- **Cons**: Misses the cross-platform price comparison, which is the main feature.
- **Why not**: The README makes cross-platform search the point of the product.

## Consequences

### Positive
- No secret to store, rotate or leak. The repo has no secret.
- Each platform is isolated in one file. A change in one API touches one file.
- Adding a platform means adding one adapter.

### Negative
- The app depends on endpoints that the repo does not control. Their terms and stability are not stated in the repo.
- Kalshi and Manifold results are capped at 500 per request, with no paging.

### Risks
- An endpoint change breaks one adapter. The adapter logs the error and returns an empty list, so the failure is quiet. See R-15 in [section 11](../architecture/11-risks-and-technical-debt.md).
