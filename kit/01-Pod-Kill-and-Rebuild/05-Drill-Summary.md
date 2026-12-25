# Pod Kill and Rebuild Drill Summary

| Author |  | Release date | <release date> |
| --- | --- | --- | --- |
| Reviewer |  | Version | V1.0 |

> Note: This is a Drill Summary template. All values are examples (marked “(example)”). Replace them with measurements after the drill. `<...>` indicates a field to complete.

## 1. Drill Overview

| Item | Details |
| --- | --- |
| Drill time | <drill date> (example drill window) |
| Scenario | Directly delete one ready order-api Pod. Observe how the old instance handles in-flight orders, when the gateway stops routing traffic to it, and when the replacement replica starts receiving traffic. |
| Participating roles | Drill Commander/Operator/Business Verification/Monitoring Watch: <name> |
| Overall conclusion | Conclusion (example): After deletion of one order instance, the old endpoint drained within 6 s and the remaining two replicas took over all new writes. The replacement process completed its first order at 43 s. During the fault window, the order success rate was 99.8%, with no duplicate orders. Individual checks of 100 business keys spanning the window found no unresolved orders. Old sessions took 38 s to release, exceeding the internal cleanup objective. This drill verified only normal termination, not sudden loss of connectivity to a node. |


## 2. Objectives Met

| Objective | Status | Evidence |
| --- | --- | --- |
| At least 2 replicas remain able to serve traffic at all times after deletion | Met (example) | <evidence reference> |
| The old UID leaves the ready endpoint list within 10 s | Met (example) | <evidence reference> |
| The new UID is ready and receives its first order within 60 s of deletion | Met (example) | <evidence reference> |
| During the fault, order success rate ≥99.5% and P95 ≤350 ms | Met (example) | <evidence reference> |
| Reconcile 100 in-flight and replay samples: 0 duplicate orders and 0 unresolved orders | Met (example) | <evidence reference> |


## 3. Key Metric Data

| Metric | Threshold | Measured value | Verdict |
| --- | --- | --- | --- |
| Minimum ready endpoints | ≥2 | 2 | Pass |
| Traffic drain time | ≤10 s | 6 s | Pass |
| Time to first order on new instance | ≤60 s | 43 s | Pass |
| Order success rate | ≥99.5% | 99.8% | Pass |
| Order P95 | ≤350 ms | 286 ms | Pass |
| Duplicate orders | 0 | 0 | Pass |
| Unresolved orders | 0 | 0 | Pass |
| Old connection release time | ≤30 s | 38 s | Fail |


### Traffic Handoff and Recovery Timeline (example)

| Time | Event | Responsibility/phase |
| --- | --- | --- |
| T+0 s | One ready Pod deleted; remaining 2 replicas take over new writes | Phase: Fault injection |
| T+6 s | Old endpoint finishes draining (threshold ≤10 s) | Phase: Observation |
| T+38 s | Old connections released (threshold ≤30 s, not met) | Phase: Observation/evaluation |
| T+43 s | Replacement instance completes its first order (threshold ≤60 s); reconciliation of 100 business keys finds no duplicate or unresolved orders | Phase: Recovery/reconciliation |


## 4. Issues and Risks Identified

### 1. Slow Release of Old Sessions

- Symptom: Old connections took 38 s to release
- Impact: Old and new pools briefly competed for connection capacity
- Likely root cause: The shutdown hook did not explicitly close idle connections

### 2. Slow First Order on the New Instance

- Symptom: The instance completed its first order 4 s after becoming ready
- Impact: Higher latency for the first batch of requests
- Likely root cause: The order mapping cache loaded only after a request arrived

### 3. Slow Traffic Drain on the Old Endpoint

- Symptom: The gateway was still routing orders to the old endpoint 5 s after deletion
- Impact: Less time to finish in-flight requests
- Likely root cause: The gateway updates its upstream list in batches

## 5. Improvements

| No. | Improvement | Responsible role | Due date | Acceptance method |
| --- | --- | --- | --- | --- |
| 1 | Explicitly close idle pooled connections on exit | Application developer | <due date> | Release all old sessions within 30 s |
| 2 | Load the order mapping cache before the instance becomes ready | Application developer | <due date> | Complete the first order within 2 s of readiness |
| 3 | Shorten the gateway upstream list refresh interval | Gateway on-call | <due date> | Stop routing orders to the old endpoint within 3 s of deletion |


## 6. Conclusion and Next Steps

Conclusion (example): After deletion of one order instance, the old endpoint drained within 6 s and the remaining two replicas took over all new writes. The replacement process completed its first order at 43 s. During the fault window, the order success rate was 99.8%, with no duplicate orders. Individual checks of 100 business keys spanning the window found no unresolved orders. Old sessions took 38 s to release, exceeding the internal cleanup objective. This drill verified only normal termination, not sudden loss of connectivity to a node.

1. The next day, sanitize and archive the key reconciliation results for the 100 orders.
2. Before the next rollout, check shutdown hook logs to confirm that old connections were reclaimed.
3. Retest three times within one week under the same load. Compare the time until the new instance first receives traffic.
