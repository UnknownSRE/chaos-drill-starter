# Pod Kill and Rebuild Operations Log

| Author |  | Release date | <release date> |
| --- | --- | --- | --- |
| Reviewer |  | Version | V1.0 |

## 1. Basic Information

| Item | Details |
| --- | --- |
| Drill theme | Pod Kill and Rebuild |
| Drill time | <start> – <end> |
| Drill Commander/Operator/Business Verification/Monitoring Watch | <name> / <name> / <name> / <name> |
| Ticket number | <number> |

## 2. Execution Log

| ID | Step | Start time | Completion time | Actual result | Verdict |
| --- | --- | --- | --- | --- | --- |
| S1 | Record the order replica baseline |  |  |  | <pass/fail> |
| S2 | Calibrate the synthetic order entry point |  |  |  | <pass/fail> |
| S3 | Verify the disruption budget and deletion target |  |  |  | <pass/fail> |
| S4 | Monitor traffic drain and request completion |  |  |  | <pass/fail> |
| S5 | Delete one serving instance once |  |  |  | <pass/fail> |
| S6 | Measure time to drain the old endpoint |  |  |  | <pass/fail> |
| S7 | Track connection establishment on the new instance |  |  |  | <pass/fail> |
| S8 | Assess order performance while short one replica |  |  |  | <pass/fail> |
| S9 | Restore the original replica count |  |  |  | <pass/fail> |
| S10 | Replay and reconcile using the original idempotency keys |  |  |  | <pass/fail> |

## 3. Key Metrics Log

| Metric | Threshold | Measured value | Verdict |
| --- | --- | --- | --- |
| Minimum ready endpoints | ≥2 |  |  |
| Traffic drain time | ≤10 s |  |  |
| Time to first order on new instance | ≤60 s |  |  |
| Order success rate | ≥99.5% |  |  |
| Order P95 | ≤350 ms |  |  |
| Duplicate orders | 0 |  |  |
| Unresolved orders | 0 |  |  |
| Old connection release time | ≤30 s |  |  |

## 4. Exceptions and Response

<Record each symptom, detection time, response action, and recovery time. Enter “None” if there were no exceptions.>

## 5. Conclusions by Objective

| Objective | Conclusion | Evidence reference |
| --- | --- | --- |
| At least 2 replicas remain able to serve traffic at all times after deletion | <met/not met> |  |
| The old UID leaves the ready endpoint list within 10 s | <met/not met> |  |
| The new UID is ready and receives its first order within 60 s of deletion | <met/not met> |  |
| During the fault, order success rate ≥99.5% and P95 ≤350 ms | <met/not met> |  |
| Reconcile 100 in-flight and replay samples: 0 duplicate orders and 0 unresolved orders | <met/not met> |  |
