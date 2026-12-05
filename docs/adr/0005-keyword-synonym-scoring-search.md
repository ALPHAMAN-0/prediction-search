# ADR-0005: Keyword and synonym scoring for search

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

Users type short, plain-English queries, such as "btc", "Fed rate cut" or "Super Bowl". Market titles use different words for the same thing. The README promises "semantic expansion". The code comment in `lib/match.ts` says "lightweight, no external deps". Polymarket's public search is used for long-tail topics.

## Decision

We rank markets in `lib/match.ts` with token matching, a fixed synonym table (`SYNONYMS`), and weighted scores for title, tag, category and phrase hits. Markets with no title hit get a heavy penalty.

## Alternatives Considered

### Alternative 1: Embeddings and vector search
- **Pros**: Matches meaning, not only words.
- **Cons**: A model, an index, and a cost per query.
- **Why not**: Not stated in the repo (inferred). `package.json` has no model or vector dependency.

### Alternative 2: External search engine (for example Elasticsearch or Meilisearch)
- **Pros**: Mature ranking and typo handling.
- **Cons**: A service to run and keep in sync.
- **Why not**: Not stated in the repo (inferred). The data is an in-memory list, so a service adds little.

### Alternative 3: Use Polymarket public search only
- **Pros**: Already ranked by Polymarket. No local scoring.
- **Cons**: Covers only one platform. Kalshi and Manifold would be missing.
- **Why not**: Cross-platform search is the core feature. The code uses Polymarket search only as an extra source for long-tail topics.

## Consequences

### Positive
- Easy to read and to tune: change a weight or add a synonym.
- The benchmark queries in `scripts/BENCHMARK.md` test specific behaviour.
- No extra service and no extra cost.

### Negative
- Synonyms are maintained by hand. The table covers politics, finance, sports, tech and weather.
- Scoring runs over every cached market on each query.
- Typos and unlisted synonyms are not matched.

### Risks
- The README weights differ from the code. The code values are the ones in use. See R-02 in [section 11](../architecture/11-risks-and-technical-debt.md).
- Response time is not measured in the repo. See R-14.
