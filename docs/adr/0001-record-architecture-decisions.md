# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the date this record was written.

## Context

The repo had no decision records. Choices such as the in-memory cache, the keyless data sources and the keyword search were visible only in the code. The README describes some of them, but parts of it no longer match the code. Future changes need a place to explain why a choice was made.

## Decision

We record architecture decisions as short ADRs in `docs/adr/`, using the Nygard format from adr.github.io. Each ADR is one Markdown file, numbered in order, and is never rewritten once accepted.

## Alternatives Considered

### Alternative 1: Keep decisions only in the README
- **Pros**: One file. Nothing extra to maintain.
- **Cons**: The README is a product description. It already disagrees with the code on scoring weights and sources. Decisions get lost in the text.
- **Why not**: The README mixes product text and design choices. It has no status or history per decision (inferred).

### Alternative 2: Decisions in a wiki or issue tracker
- **Pros**: Easy to edit. Good for discussion.
- **Cons**: Lives outside the repo, so it drifts from the code and is not part of code review.
- **Why not**: The repo has no wiki or tracker in use that the code shows (inferred).

## Consequences

### Positive
- Each decision has a status and a date, and links to its code.
- Reviewers can see the reason for a change in the same pull request.

### Negative
- Every significant change needs a short extra note.

### Risks
- ADRs can go stale if no one writes a new one when a decision changes. The docs rules in `docs/README.md` require a new ADR for each new decision.
