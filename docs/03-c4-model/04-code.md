# C4 Level 4: Code, core data types

This diagram shows the two shapes that the rest of the code passes around: the market record that every adapter produces, and the arbitrage group. It is for developers. The project has no database, so there are no ORM models or schema.

```mermaid
classDiagram
    class NormalizedMarket {
        +string id
        +Platform platform
        +string externalId
        +string title
        +string category
        +string url
        +number yesPrice
        +number noPrice
        +number volume24h
        +number totalVolume
        +number liquidity
        +string closesAt
        +string createdAt
        +string[] tags
    }
    class ArbitrageGroup {
        +string fingerprint
        +string canonicalTitle
        +number spread
    }
    class Platform {
        <<enumeration>>
        polymarket
        kalshi
        manifold
        metaculus
    }
    ArbitrageGroup "1" o-- "2..*" NormalizedMarket : contains
    NormalizedMarket "*" --> "1" Platform : from
```

## Elements

| Element | Type | Responsibility | Source path |
|---------|------|----------------|-------------|
| NormalizedMarket | Interface | One market in the shape every adapter produces. Prices are probabilities from 0 to 1. `description`, `volume24h`, `totalVolume`, `liquidity`, `closesAt` and `createdAt` are optional in the code and are left out of the diagram for clarity | `lib/types.ts` |
| ArbitrageGroup | Interface | One event with its markets and the gap between the highest and lowest YES price. `markets` holds the markets from at least two platforms | `lib/types.ts` |
| Platform | Type | The platform names. `metaculus` is allowed by the type, but no adapter produces it | `lib/types.ts` |

## Relationships

| From | To | Description | Multiplicity |
|------|----|-------------|--------------|
| ArbitrageGroup | NormalizedMarket | Contains the markets with the same title fingerprint | One group to two or more markets |
| NormalizedMarket | Platform | Is produced for one platform | Many markets to one platform |

**Evidence:** `lib/types.ts`, `lib/match.ts`, `lib/sources/polymarket.ts`, `lib/sources/kalshi.ts`, `lib/sources/manifold.ts`
