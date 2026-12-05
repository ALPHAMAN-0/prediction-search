---
status: accepted
date: 2026-10-11
decision-makers: project maintainers
---

# Public market APIs without keys

## Context and Problem Statement

The app needs live market lists and prices from Polymarket, Kalshi and Manifold Markets. The adapter files call public endpoints with no authentication header, and the app reads no environment variable. The README says the app needs "no login required". Which data sources should the app use, and how should they be accessed?

## Decision Drivers

* Cross-platform comparison is the core feature.
* No secret should need to be stored or rotated.
* Each platform should be easy to change on its own.

## Considered Options

* Public, keyless market APIs, one adapter per platform
* Paid data vendor
* Scraping the platform websites
* One platform only

## Decision Outcome

Chosen option: "Public, keyless market APIs, one adapter per platform", because it gives the cross-platform view without secrets to manage, and each platform is isolated in one file in `lib/sources/`. Each adapter converts its data into the shared `NormalizedMarket` shape from `lib/types.ts`.

### Consequences

* Good, because there is no secret to store, rotate or leak. The repo has no secret.
* Good, because each platform is isolated in one file. A change in one API touches one file.
* Good, because adding a platform means adding one adapter.
* Bad, because the app depends on endpoints that the repo does not control. Their terms and stability are not stated in the repo.
* Bad, because Kalshi and Manifold results are capped at 500 per request, with no paging.

### Confirmation

`lib/sources/polymarket.ts`, `lib/sources/kalshi.ts` and `lib/sources/manifold.ts` call public endpoints with no key header, and no file under `app/` or `lib/` reads `process.env`.

## Pros and Cons of the Options

### Paid data vendor

* Good, because it has stable contracts and support.
* Bad, because it has a cost and an API key to manage.
* Neutral, because the repo does not state why it was not chosen (inferred). The app has no budget or key handling.

### Scraping the platform websites

* Good, because it works without an API.
* Bad, because it is fragile to page changes and is often against terms of use.
* Neutral, because the repo does not state why it was not chosen (inferred). The adapters parse JSON responses.

### One platform only

* Good, because the code is simpler and there is one data format.
* Bad, because it misses the cross-platform price comparison, which is the main feature.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `lib/sources/polymarket.ts`, `lib/sources/kalshi.ts`, `lib/sources/manifold.ts`, `lib/types.ts`. The first commit that added the adapters is dated 2026-10-11. The original reasoning was not recorded; points marked (inferred) are reconstructed. The endpoints are hard-coded (see R-15 in [section 11](../02-arc42/11-risks-and-technical-debt.md)).
