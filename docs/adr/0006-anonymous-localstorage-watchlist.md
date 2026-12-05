# ADR-0006: Anonymous watchlist in localStorage

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

Users want to keep a short list of markets to check later. The README says "Anonymous watchlist — saved in localStorage, no account" and "no login required". The app has no database and no accounts.

## Decision

We store the watchlist as a JSON array of market IDs in the browser's localStorage, under the key `predictry:watchlist:v1`. The hook `useWatchlist` in `lib/useWatchlist.ts` reads and writes it.

## Alternatives Considered

### Alternative 1: Server-side accounts
- **Pros**: The list follows the user across browsers.
- **Cons**: Login, passwords or tokens, and a database.
- **Why not**: The README rules out login. The repo has no database.

### Alternative 2: Cookies
- **Pros**: Sent with each request, so the server could read them.
- **Cons**: Size limits, and cookies are sent on every request.
- **Why not**: Not stated in the repo (inferred). The server does not need the list, so localStorage is enough.

### Alternative 3: Server-side storage without accounts (anonymous ID)
- **Pros**: Works across devices if the ID is kept.
- **Cons**: Still needs a database and a way to keep the ID.
- **Why not**: Not stated in the repo (inferred). It conflicts with the no-database rule.

## Consequences

### Positive
- No personal data is stored on the server.
- No login code and no session code.
- The `v1` suffix leaves room for a new format later.

### Negative
- The list is per browser and per site. Clearing browser data removes it.
- The Watchlist tab shows only saved markets that are in the list the page has loaded (see R-10 in [section 11](../architecture/11-risks-and-technical-debt.md)).

### Risks
- If storage is blocked, the hook catches the error and the watchlist does not save. The user is not told.
