---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the current design were hard to recover. The choices of an in-memory cache, keyless data sources and keyword search were visible only in the code. The README describes some of them, but parts of it no longer match the code. Future changes need a place to explain why a choice was made. How should decisions be recorded so that they stay next to the code and are easy to review?

## Decision Drivers

* Decisions must sit in the repository, next to the code they describe.
* A record must show the options that were considered, not only the result.
* The format must be plain text that a reviewer can read in a diff.

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code, and has a well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

Commits (or pull requests) that change the architecture include a new ADR, and the [ADR index](README.md) lists every record.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `docs/adr/` history in git, `docs/README.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

This record replaces the 2026-12-05 Nygard-format record that was first written under the name `0001-record-architecture-decisions.md`. That earlier version stays in git history. The decisions made before this record are in ADR-0002 to ADR-0007. See the [ADR index](README.md). MADR: https://adr.github.io/madr/
