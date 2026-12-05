# 10. Quality requirements

This section turns the quality goals of section 1 into a tree and into scenarios that can be checked. The IDs match the requirements in the [traceability matrix](../05-rtm/README.md).

## Quality tree

```mermaid
flowchart TD
    Q["Quality of Predictry"] --> Rel["Relevance: functional suitability"]
    Q --> Fresh["Freshness: reliability"]
    Q --> Resp["Responsiveness: performance efficiency"]
    Q --> Deg["Graceful degradation: reliability"]
    Q --> Priv["Privacy and simplicity: security"]
    Q --> Bound["Bounded input: performance efficiency"]
    Rel --> QS01["QS-01 exact phrase and synonyms rank first"]
    Fresh --> QS02["QS-02 data at most 60 seconds old"]
    Resp --> QS03["QS-03 typed query to results under 100 ms target"]
    Deg --> QS04["QS-04 one failing source does not empty the page"]
    Priv --> QS05["QS-05 no request for a saved market"]
    Bound --> QS06["QS-06 result limit clamped to 200"]
```

## Quality scenarios

Each scenario runs from a source, through a stimulus, to a response. A measure is a real figure only where the repo states one. Otherwise it says `Target not defined` or `Not measured`.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Relevance | A user searches "btc". The top result is a Bitcoin market. | Top title contains "bitcoin" or "btc". Checked by hand with `scripts/benchmark-runner.mjs`. Not run in this documentation. Status: Unverified (needs a live run). | FR-03, FR-04 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-02 | Freshness | A request arrives 61 seconds after the last fetch. | The cache is refreshed. TTL is 60000 ms in `lib/aggregator.ts`. Status: Implemented (code). | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-03 | Responsiveness | A user searches a common word. | README target: under 100 ms. No timing is in the repo. Status: Unverified. | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-04 | Degradation | Kalshi returns an error. | Polymarket and Manifold results still appear. The Kalshi list is empty. Status: Implemented (code). | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-05 | Privacy | A user saves a market to the watchlist. | The ID is saved in the browser only. No request is sent to the server. Status: Implemented (code). | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-06 | Input bounds | A client asks for 10,000 results. | `limit` is clamped to 200. Status: Implemented (code). | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Notes

- The README gives the scoring weights. They differ from the code. Section 11 lists the differences (R-02). The code values are the ones used.
- No performance test or load test exists in the repo. QS-03 cannot be confirmed from static reading.
- A scenario is not a test. No automated test checks QS-01 to QS-06 (see the [RTM](../05-rtm/README.md), Gaps).

**Evidence:** `lib/aggregator.ts`, `lib/sources/polymarket.ts`, `lib/sources/kalshi.ts`, `lib/useWatchlist.ts`, `app/api/search/route.ts`, `scripts/benchmark-runner.mjs`, `README.md`
