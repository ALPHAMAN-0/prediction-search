# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Q["Quality of Predictry"] --> Rel["Relevance"]
    Q --> Fresh["Freshness"]
    Q --> Resp["Responsiveness"]
    Q --> Deg["Graceful degradation"]
    Q --> Priv["Privacy and simplicity"]
    Rel --> Rel1["Exact phrase and synonyms rank first"]
    Fresh --> Fresh1["Data at most 60 seconds old"]
    Resp --> Resp1["Typed query to results under 100 ms target"]
    Deg --> Deg1["One failing source does not empty the page"]
    Priv --> Priv1["No login and no server-side user data"]
```

## Quality scenarios

The IDs match the requirements in the [traceability matrix](../requirements/traceability-matrix.md).

| ID | Quality | Scenario | Measure | Status |
|----|---------|----------|---------|--------|
| QS-01 | Relevance | A user searches "btc". The top result is a Bitcoin market. | Top title contains "bitcoin" or "btc". Checked by hand with `scripts/benchmark-runner.mjs`. | Unverified (needs a live run) |
| QS-02 | Freshness | A request arrives 61 seconds after the last fetch. | The cache is refreshed. TTL is 60000 ms in `lib/aggregator.ts`. | Implemented (code) |
| QS-03 | Responsiveness | A user searches a common word. | README target: under 100 ms. No timing is in the repo. | Unverified |
| QS-04 | Degradation | Kalshi returns an error. | Polymarket and Manifold results still appear. The Kalshi list is empty. | Implemented (code) |
| QS-05 | Privacy | A user saves a market to the watchlist. | The ID is saved in the browser only. No request is sent to the server. | Implemented (code) |
| QS-06 | Input bounds | A client asks for 10,000 results. | `limit` is clamped to 200. | Implemented (code) |

## Notes

- The README gives the scoring weights. They differ from the code. Section 11 lists the differences. The code values are the ones used.
- No performance test or load test exists in the repo. QS-03 cannot be confirmed from static reading.
