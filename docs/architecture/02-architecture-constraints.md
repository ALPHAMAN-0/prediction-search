# 2. Architecture constraints

## Technical constraints

| Constraint | Detail | Source |
|------------|--------|--------|
| Framework | Next.js 14.2.15 with the App Router. React 18 and TypeScript 5. | package.json |
| Language mode | TypeScript strict mode. | tsconfig.json |
| Runtime | Route handlers set `runtime` to `nodejs`. The API is not an edge function. | app/api/search/route.ts |
| Dynamic routes | Route handlers set `dynamic` to `force-dynamic`. Responses are not statically cached. | app/api/search/route.ts |
| No database | The repo has no database client, no schema and no migrations. | Whole repo (inspection) |
| No authentication | No auth library and no auth code. The API is public. | README.md, Whole repo (inspection) |
| No API keys | The upstream sources are read without keys. The app reads no environment variables. | lib/sources/polymarket.ts, lib/sources/kalshi.ts, lib/sources/manifold.ts |
| Upstream cache rule | Upstream calls use `cache: "no-store"`. The README says the responses are larger than 2 MB, which is above the Next.js fetch cache limit for this use. | README.md, lib/sources/polymarket.ts |
| No search engine | The search uses a hand-written tokenizer and scorer. It has no external search dependency. | lib/match.ts |
| Images | Next image remote patterns allow any HTTPS host. | next.config.js |

## Organisational constraints

Not applicable: the repo shows no team process, branch rules or release process.

## Conventions

| Convention | Detail | Source |
|------------|--------|--------|
| Path alias | The `@` import alias maps to the repo root. | tsconfig.json |
| Client components | Interactive components start with the `"use client"` directive. | app/page.tsx, components/MarketCard.tsx |
| Styling | Tailwind CSS utility classes. The icon set is lucide-react. | package.json, tailwind.config.ts |
| Module layout | Upstream adapters live in `lib/sources/`. Shared logic lives in `lib/`. | Repo layout |

## Legal and product constraints

The app shows a "Not financial advice" note in its footer. The README carries the same disclaimer. The app does not place trades and does not hold funds.
