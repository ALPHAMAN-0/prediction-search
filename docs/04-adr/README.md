# Architecture Decision Records

This folder records the significant technical decisions of Predictry in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-nextjs-app-router-typescript.md) | Next.js App Router with TypeScript | accepted | 2026-10-11 |
| [0003](0003-in-memory-market-cache.md) | In-memory market cache with 60 second TTL | accepted | 2026-10-11 |
| [0004](0004-public-market-apis-without-keys.md) | Public market APIs without keys | accepted | 2026-10-11 |
| [0005](0005-keyword-synonym-scoring-search.md) | Keyword and synonym scoring for search | accepted | 2026-10-11 |
| [0006](0006-anonymous-localstorage-watchlist.md) | Anonymous watchlist in localStorage | accepted | 2026-10-11 |
| [0007](0007-title-fingerprint-arbitrage-detection.md) | Detect arbitrage by a title fingerprint | accepted | 2026-10-11 |

Dates for ADR-0002 to ADR-0007 are the date the code first appeared in git (2026-10-11). They are not the dates the decisions were taken, which the repo does not record. ADR-0002 to ADR-0007 were backfilled from the code. ADR-0007 was added on 2026-12-06.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and include it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is merged, and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
