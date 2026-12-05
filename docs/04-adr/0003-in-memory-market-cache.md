---
status: accepted
date: 2026-10-11
decision-makers: project maintainers
---

# In-memory market cache with 60 second TTL

## Context and Problem Statement

Each upstream market list is large. The README says the responses exceed 2 MB. The app should show fresh prices, but it should not call three APIs on every keystroke. The repo has no database, and the README says "Zero DB" and "in-memory with a 60s cache". How should the merged market list be kept between requests?

## Decision Drivers

* Prices should be at most about a minute old.
* Upstream responses are large, so repeated calls are costly.
* No database or extra service should be needed.

## Considered Options

* In-memory cache in `lib/aggregator.ts` with a 60 second TTL
* Next.js fetch cache
* Database (for example Postgres)
* External cache such as Redis

## Decision Outcome

Chosen option: "In-memory cache with a 60 second TTL", because the data is public and short-lived, and the Next.js fetch cache is not used for responses of this size (the README gives the size as the reason). The app caches the normalised list instead of the raw responses.

We keep the merged, normalised market list in a module-level variable in `lib/aggregator.ts`. It stays for 60 seconds. When it expires, `getAllMarkets` fetches all three sources in parallel.

### Consequences

* Good, because there is no database, no cache service and no extra setup.
* Good, because prices are at most about 60 seconds old.
* Good, because each request within 60 seconds of the last fetch does not call upstream.
* Bad, because each Node process has its own cache, so several instances fetch upstream separately.
* Bad, because a restart empties the cache, and the next request waits for three fetches.
* Bad, because when the cache is empty, parallel requests each start the three fetches. The code has no in-flight lock (see R-05 in [section 11](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because upstream calls have no timeout (see R-06 in [section 11](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`lib/aggregator.ts` defines `TTL_MS` as 60 seconds and `getAllMarkets` returns the cached list while it is fresh. No automated test covers this (see the [RTM](../05-rtm/README.md), NFR-01).

## Pros and Cons of the Options

### Next.js fetch cache

* Good, because it is built into the framework and needs no custom code.
* Bad, because the README says the responses exceed 2 MB, and the code sets `cache` to `no-store` on each upstream call to avoid the per-fetch cache.

### Database (for example Postgres)

* Good, because it survives restarts and can be shared between instances.
* Bad, because it needs a server to run, a schema to keep, and a connection string to protect.
* Neutral, because the repo does not state why it was not chosen. The README says "Zero DB" (inferred reason: the data is public and short-lived).

### External cache such as Redis

* Good, because it can be shared between instances.
* Bad, because it is another service to run.
* Neutral, because the repo does not state why it was not chosen (inferred). The app has no such dependency.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `lib/aggregator.ts`, `lib/sources/polymarket.ts`, `README.md`. The first commit that added `lib/aggregator.ts` is dated 2026-10-11. The original reasoning was not recorded; points marked (inferred) are reconstructed.
