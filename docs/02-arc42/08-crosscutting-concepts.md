# 8. Crosscutting concepts

This section describes the concepts that cut across the building blocks: input checks, errors, caching, data shape and security.

## Authentication and authorisation

Not applicable: there are no accounts, no login and no roles. The README says "no login required". All API routes are public. Anyone who can reach the server can call them.

## Input validation

| Input | Rule | Where |
|-------|------|-------|
| `q` | Trimmed. Tokenised into lowercase words of two or more characters, stopwords removed. | `app/api/search/route.ts`, `lib/match.ts` |
| `limit` | Parsed as an integer, default 60, clamped to 1 to 200. | `app/api/search/route.ts` |
| `minYes`, `maxYes`, `minVolume24h`, `closesWithinDays` | Parsed as numbers. Invalid values are ignored. | `app/api/search/route.ts` |
| `platform`, `category` | Compared as strings. Not checked against a list. A bad value returns no results. | `lib/match.ts` |
| `id` in the market route | Decoded from the URL and matched to a known market. Unknown IDs return 404. | `app/api/market/[id]/route.ts` |
| Regex input | Escaped before use in a regular expression. | `lib/match.ts` (`escapeRegex`) |

## Error handling

- Each upstream adapter catches its own errors, logs them with `console.error`, and returns an empty list. One failing source does not stop the others.
- `searchPolymarket` catches all errors silently and returns an empty list.
- The Polymarket adapter runs five page requests together. If any one fails, the whole Polymarket list is empty (see R-08 in [section 11](11-risks-and-technical-debt.md)).
- Route handlers do not wrap `getAllMarkets`. An unexpected throw there returns a server error.
- The page shows the error text when the search request fails.

## Logging

Only `console.error` calls in the source adapters. There is no request log, no structured log and no metrics. The health route is the only status signal.

## Caching

| Cache | Scope | Lifetime | Where |
|-------|-------|----------|-------|
| Merged market list | Per Node process | 60 seconds | `lib/aggregator.ts` |
| Upstream HTTP responses | Not cached by Next.js | Per request | `cache: "no-store"` in each adapter |
| Search results for a query | Not cached | Per request | `app/api/search/route.ts` |

The search route does not cache its results. Each typed query makes one outbound call to Polymarket.

## Persistence

- Server: none. Nothing is written to disk or to a database.
- Browser: the watchlist is stored in localStorage under the key `predictry:watchlist:v1`. The version suffix allows a future format change.

## Data model

All markets are converted to one shape, `NormalizedMarket`, in `lib/types.ts`. Prices are probabilities from 0 to 1. The YES price is the main value. The NO price is `1 - YES` for Kalshi and Manifold, and the normalised outcome price for Polymarket. The class diagram is in [C4 Level 4](../03-c4-model/04-code.md).

## Security notes

- No secrets are in the repo. The app reads no environment variables.
- Upstream requests send a `user-agent` header that names the app.
- React escapes text output. There is no `dangerouslySetInnerHTML` in the components.
- Market links come from upstream data. The Manifold link is used as it is. See R-11 in [section 11](11-risks-and-technical-debt.md).
- There is no rate limit and no security header setup in the repo.
- The repo history contains code that was added and later removed. See R-17 in [section 11](11-risks-and-technical-debt.md).

## Internationalisation

Not applicable beyond the basics: the page is in English (`lang` is `en` in `app/layout.tsx`). Dates use the browser locale through `toLocaleDateString(undefined, ...)` in `lib/format.ts`. No translation files exist.

## Styling and UI

Tailwind CSS utility classes with a custom colour set in `tailwind.config.ts`. Icons come from lucide-react. The layout uses responsive grid classes at the `sm`, `lg` and `xl` breakpoints.

## Testing

No automated test exists. The repo has no test files and no test script. The only check is the manual benchmark in `scripts/benchmark-runner.mjs`, which needs a running server and live upstream APIs (see R-01 in [section 11](11-risks-and-technical-debt.md)).

## Monitoring

Not applicable beyond the health route: `GET /api/health` returns the total market count and the count per platform. It does not report a failure when a source is empty. See R-03 in [section 11](11-risks-and-technical-debt.md).

**Evidence:** `app/api/search/route.ts`, `app/api/market/[id]/route.ts`, `app/api/health/route.ts`, `lib/match.ts`, `lib/aggregator.ts`, `lib/types.ts`, `lib/useWatchlist.ts`, `lib/format.ts`, `app/layout.tsx`, `tailwind.config.ts`, `app/page.tsx`, `components/`
