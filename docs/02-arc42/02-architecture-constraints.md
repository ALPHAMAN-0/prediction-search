# 2. Architecture constraints

This section lists the technical, organisational and convention limits that shape the design.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Framework: Next.js 14.2.15 with the App Router. React 18 and TypeScript 5. | `package.json` |
| Language mode: TypeScript strict mode. | `tsconfig.json` |
| Runtime: route handlers set `runtime` to `nodejs`. The API is not an edge function. | `app/api/search/route.ts` |
| Dynamic routes: route handlers set `dynamic` to `force-dynamic`. Responses are not statically cached. | `app/api/search/route.ts` |
| No database: the repo has no database client, no schema and no migrations. | Whole repo (inspection) |
| No authentication: no auth library and no auth code. The API is public. | `README.md`, whole repo (inspection) |
| No API keys: the upstream sources are read without keys. The app reads no environment variables. | `lib/sources/polymarket.ts`, `lib/sources/kalshi.ts`, `lib/sources/manifold.ts` |
| Upstream cache rule: upstream calls use `cache: "no-store"`. The README says the responses are larger than 2 MB, which is above the Next.js fetch cache limit for this use. | `README.md`, `lib/sources/polymarket.ts` |
| No search engine: the search uses a hand-written tokenizer and scorer. It has no external search dependency. | `lib/match.ts` |
| Images: Next image remote patterns allow any HTTPS host. | `next.config.js` |
| Node.js version: not pinned. There is no `engines` field and no version file. | `package.json` (inspection) |

## Organisational constraints

Not applicable: the repo shows no team process, branch rules or release process.

## Conventions

| Convention | Background / evidence |
|------------|-----------------------|
| Path alias: the `@` import alias maps to the repo root. | `tsconfig.json` |
| Client components: interactive components start with the `"use client"` directive. | `app/page.tsx`, `components/MarketCard.tsx` |
| Styling: Tailwind CSS utility classes. The icon set is lucide-react. | `package.json`, `tailwind.config.ts` |
| Module layout: upstream adapters live in `lib/sources/`. Shared logic lives in `lib/`. | Repo layout |
| Lint: `npm run lint` calls `next lint`, but no ESLint config file is in the repo (inferred). | `package.json`, see R-12 in [section 11](11-risks-and-technical-debt.md) |

## Legal and product constraints

The app shows a "Not financial advice" note in its footer. The README carries the same disclaimer. The app does not place trades and does not hold funds.

**Evidence:** `package.json`, `tsconfig.json`, `next.config.js`, `tailwind.config.ts`, `app/page.tsx`, `lib/sources/`, `lib/match.ts`, `README.md`
