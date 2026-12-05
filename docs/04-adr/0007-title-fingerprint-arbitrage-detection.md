---
status: accepted
date: 2026-10-11
decision-makers: project maintainers
---

# Detect arbitrage by a title fingerprint

## Context and Problem Statement

The app shows the same event priced differently on two platforms (the arbitrage view). The three platforms do not share an event identifier, and their titles use different wording. The app must decide which markets describe the same event, without storing any mapping of its own. How should the app group equivalent markets?

## Decision Drivers

* No stored mapping or manual upkeep of event pairs.
* The check runs on every request, so it must be cheap.
* The result is a lead for a user, not a trade signal, so some false matches are tolerable (inferred).

## Considered Options

* Title fingerprint: normalise the title, keep the first 12 sorted unique tokens, and group markets that share a fingerprint
* Manually curated list of equivalent markets (inferred alternative)
* Semantic matching with an embedding model (inferred alternative)

## Decision Outcome

Chosen option: "Title fingerprint", because it needs no stored mapping, no model and no manual upkeep, and it runs in memory on each request. The fingerprint removes the word "will", question marks, dates, dollar amounts and percentages, then keeps the first 12 sorted unique tokens of the title. Markets with the same fingerprint are treated as the same event. A group is kept when it has markets from at least two platforms and the spread between the highest and lowest YES price is at least 0.02.

### Consequences

* Good, because it is simple and needs no maintenance of event pairs.
* Good, because the groups are computed from the cached list, so no extra upstream call is made.
* Bad, because unrelated markets can share a fingerprint (see R-09 in [section 11](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because the fingerprint does not check the direction (YES or NO) or the close dates of the markets.
* Bad, because markets that describe the same event in different words get different fingerprints and are missed.

### Confirmation

`lib/match.ts` defines `fingerprint` and `detectArbitrage`, and `lib/aggregator.ts` calls them with a minimum spread of 0.02. No automated test covers the matching (see the [RTM](../05-rtm/README.md), FR-09).

## Pros and Cons of the Options

### Manually curated list of equivalent markets

* Good, because matches can be exact.
* Bad, because someone must maintain it as markets open and close.
* Neutral, because the repo does not state why it was not chosen (inferred).

### Semantic matching with an embedding model

* Good, because it can match different wording for the same event.
* Bad, because it needs a model, an index and a cost per query.
* Neutral, because the repo does not state why it was not chosen (inferred). `package.json` has no model dependency.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `lib/match.ts`, `lib/aggregator.ts`, `app/api/arbitrage/route.ts`, `app/api/market/[id]/route.ts`. The first commit that added `lib/match.ts` is dated 2026-10-11. The original reasoning was not recorded; points marked (inferred) are reconstructed. This decision is a new record: the code had no ADR for it. It was added on 2026-12-06 and continues the numbering after ADR-0006.
