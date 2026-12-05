---
status: accepted
date: 2026-10-11
decision-makers: project maintainers
---

# Keyword and synonym scoring for search

## Context and Problem Statement

Users type short, plain-English queries, such as "btc", "Fed rate cut" or "Super Bowl". Market titles use different words for the same thing. The README promises "semantic expansion", and the code comment in `lib/match.ts` says "lightweight, no external deps". Polymarket's public search is used for long-tail topics. How should markets be matched to a query and ranked?

## Decision Drivers

* Short queries must find the right market, including synonyms such as "btc" for "bitcoin".
* The ranking should be easy to read and tune.
* No extra service or model should be needed.

## Considered Options

* Token matching, a hand-written synonym table and weighted scores
* Embeddings and vector search
* External search engine (for example Elasticsearch or Meilisearch)
* Polymarket public search only

## Decision Outcome

Chosen option: "Token matching, a hand-written synonym table and weighted scores", because it is explainable and tunable (change a weight or add a synonym) without a search service. We rank markets in `lib/match.ts` with token matching, a fixed synonym table (`SYNONYMS`), and weighted scores for title, tag, category and phrase hits. Markets with no title hit get a heavy penalty.

### Consequences

* Good, because it is easy to read and to tune: change a weight or add a synonym.
* Good, because the benchmark queries in `scripts/BENCHMARK.md` test specific behaviour.
* Good, because there is no extra service and no extra cost.
* Bad, because synonyms are maintained by hand. The table covers politics, finance, sports, tech and weather.
* Bad, because scoring runs over every cached market on each query (see R-14 in [section 11](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because typos and unlisted synonyms are not matched.
* Bad, because the README weights differ from the code. The code values are the ones in use (see R-02 in [section 11](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`lib/match.ts` holds `SYNONYMS` and `scoreMarket`. The benchmark in `scripts/benchmark-runner.mjs` runs ten fixed queries against a running server. It is run by hand. No automated test covers the scoring.

## Pros and Cons of the Options

### Embeddings and vector search

* Good, because it matches meaning, not only words.
* Bad, because it needs a model, an index and a cost per query.
* Neutral, because the repo does not state why it was not chosen (inferred). `package.json` has no model or vector dependency.

### External search engine (for example Elasticsearch or Meilisearch)

* Good, because it has mature ranking and typo handling.
* Bad, because it is a service to run and keep in sync.
* Neutral, because the repo does not state why it was not chosen (inferred). The data is an in-memory list, so a service adds little.

### Polymarket public search only

* Good, because Polymarket already ranks the results, and no local scoring is needed.
* Bad, because it covers only one platform. Kalshi and Manifold would be missing.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `lib/match.ts`, `app/api/search/route.ts`, `lib/sources/polymarket.ts`, `scripts/BENCHMARK.md`, `README.md`. The first commit that added `lib/match.ts` is dated 2026-10-11. The original reasoning was not recorded; points marked (inferred) are reconstructed. Response time is not measured in the repo (see R-14).
