---
status: accepted
date: 2026-10-11
decision-makers: project maintainers
---

# Anonymous watchlist in localStorage

## Context and Problem Statement

Users want to keep a short list of markets to check later. The README says "Anonymous watchlist, saved in localStorage, no account" and "no login required". The app has no database and no accounts. Where should the watchlist be stored?

## Decision Drivers

* No login, passwords or accounts.
* No personal data stored on the server.
* The server does not need the list to answer a search.

## Considered Options

* Watchlist in browser localStorage, as a JSON array of market IDs
* Server-side accounts
* Cookies
* Server-side storage without accounts (anonymous ID)

## Decision Outcome

Chosen option: "Watchlist in browser localStorage", because it needs no login and no server storage, and the server does not need the list. We store the watchlist as a JSON array of market IDs in the browser's localStorage, under the key `predictry:watchlist:v1`. The hook `useWatchlist` in `lib/useWatchlist.ts` reads and writes it.

### Consequences

* Good, because no personal data is stored on the server.
* Good, because there is no login code and no session code.
* Good, because the `v1` suffix leaves room for a new format later.
* Bad, because the list is per browser and per site. Clearing browser data removes it.
* Bad, because the Watchlist tab shows only saved markets that are in the list the page has loaded (see R-10 in [section 11](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because if storage is blocked, the hook catches the error and the watchlist does not save. The user is not told.

### Confirmation

`lib/useWatchlist.ts` is the only code that reads or writes the key, and it makes no request to the server. No automated test covers it (see the [RTM](../05-rtm/README.md), FR-12 and NFR-03).

## Pros and Cons of the Options

### Server-side accounts

* Good, because the list follows the user across browsers.
* Bad, because it needs login, passwords or tokens, and a database.
* Neutral, because the README rules out login and the repo has no database.

### Cookies

* Good, because the browser sends them with each request, so the server could read them.
* Bad, because of size limits, and cookies are sent on every request.
* Neutral, because the repo does not state why it was not chosen (inferred). The server does not need the list, so localStorage is enough.

### Server-side storage without accounts (anonymous ID)

* Good, because it works across devices if the ID is kept.
* Bad, because it still needs a database and a way to keep the ID.
* Neutral, because the repo does not state why it was not chosen (inferred). It conflicts with the no-database rule.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `lib/useWatchlist.ts`, `components/MarketCard.tsx`, `app/page.tsx`, `README.md`. The first commit that added `lib/useWatchlist.ts` is dated 2026-10-11. The original reasoning was not recorded; points marked (inferred) are reconstructed.
