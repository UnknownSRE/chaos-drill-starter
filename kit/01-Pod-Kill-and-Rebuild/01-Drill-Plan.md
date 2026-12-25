# Pod Kill and Rebuild Drill Plan

| Author |  | Release date | <release date> |
| --- | --- | --- | --- |
| Reviewer |  | Version | V1.0 |

## 1. Overview
### 1.1 Drill Background

During order API rollouts, clients occasionally time out even though the database has already committed the order. After the old process receives a termination signal, the gateway may still reuse persistent connections to it while the new process’s connection pool is still warming up. Delete a Pod with the normal grace period to check whether the old process finishes handling accepted requests and whether the new instance stays out of rotation until it can accept orders. Results do not apply to power loss or forced termination.

### 1.2 Drill Objectives

1. At least 2 replicas remain able to serve traffic at all times after deletion
2. The old UID leaves the ready endpoint list within 10 s
3. The new UID is ready and receives its first order within 60 s of deletion
4. During the fault, order success rate ≥99.5% and P95 ≤350 ms
5. Reconcile 100 in-flight and replay samples: 0 duplicate orders and 0 unresolved orders

### 1.3 Notification List

| Recipient | Message | When to notify |
| --- | --- | --- |
| Business on-call | Pause order service rollouts and enable the synthetic tenant | T-30min |
| Observer | Start recording endpoint changes and order transactions | T-5min |
| Drill Commander | Read back the target Pod UID and the number of Pods to delete | T-1min |
| Data on-call | Verify replay idempotency keys and transaction outcomes | After the replacement replica starts serving traffic |


## 2. Drill Environment
### 2.1 Deployment Architecture

The drill gateway forwards synthetic orders to the order-api Service in the drill namespace. The Deployment of the same name manages three backend Pods, each on a different node. The gateway updates upstream connections based on readiness in EndpointSlice. Each Pod writes to the test order database through its own connection pool. Delete only one Pod currently serving traffic. Do not change the replica template, Service selector, or database routing. Keep the other two instances running and observe whether they continue accepting orders.

### 2.2 Equipment and Business Component Details

| Component | Location/purpose | Verification command | What to verify |
| --- | --- | --- | --- |
| Deployment | Maintain the order replica count | kubectl get deploy order-api -n drill -o wide | Check desired and available replica counts |
| Pod disruption budget (PDB) | Select order instances by label | kubectl get pdb order-api -n drill -o yaml | Check matching labels and allowed disruptions |
| EndpointSlice | Enable gateway backend discovery | kubectl get endpointslice -n drill -l kubernetes.io/service-name=order-api -o yaml | Check target UID and readiness |
| Order process | Run the termination hook on exit | kubectl get pod <pod-name> -n drill -o yaml | Check termination grace period and probe configuration |
| Synthetic traffic entry point | Probe the order query API | curl -fsS -w '%{time_total}' https://api.example.com/orders/<order-id> | Verify response content and total elapsed time |


### 2.3 Database Details

Before deletion, record order database session counts by application instance ID. For requests being committed, record the request key, transaction start time, and client acknowledgment. Once the old process stops accepting orders, it should commit or roll back outstanding transactions before releasing connections. The new instance gradually opens connections to reach the pool minimum. If the commit outcome is unknown, first look up the order by business key, then replay with the original idempotency key. Verify that the order ID matches across the order table, event table, and response. Do not infer a failed write from the client response code alone.

## 3. Drill Plan
### 3.1 Prerequisites

- [ ] Confirm that the current context points to the isolated cluster, the gateway admits only the test tenant, and real order traffic is zero.
- [ ] Record the original policy, fix the desired order-api replica count at 3, and pause autoscaling and rolling updates.
- [ ] Confirm that the three instances run on three different nodes. Defer deletion if any instance restarted in the last 10 min.
- [ ] Confirm that the PDB of the same name covers only these three replicas. Do not proceed if fewer than 1 disruption is allowed.
- [ ] Direct deletion bypasses the PDB. Have a second person verify the target name and UID. Confirm that only designated personnel have delete permission.
- [ ] Verify a termination grace period of 30 s, a traffic drain wait of 8 s, and an in-flight request limit of 15 s.
- [ ] Submit 20 synthetic orders per second. Cancel the drill if the success rate stays below 99.9% for 5 consecutive minutes.
- [ ] Save the idempotency keys for 100 orders spanning deletion. Log submissions and acknowledgments by instance.
- [ ] Confirm that each remaining replica can handle 15 orders per second and that the database has capacity for at least one new connection pool.
- [ ] Open a separate terminal to track old instance logs and endpoint changes. Synchronize clocks to keep timestamp error within 1 s.

Common stop conditions: If any sample shows fewer than 2 endpoints able to serve traffic, a second instance starts terminating, or 1 duplicate charge occurs, stop synthetic writes immediately. Do not delete another Pod. Also start recovery if the order success rate stays below 99% for 30 consecutive seconds, P95 exceeds 600 ms, or the replacement instance is still not ready 60 s after deletion. After the old instance exits, if database connection usage exceeds 85% of the limit for 20 s, rate-limit traffic first, then check connection establishment in the new pool. Do not restart instances in bulk.

### 3.2 Execution Plan

#### Step 01: Record the order replica baseline

- Responsible role: Observer
- Commands:

```bash
kubectl get pods -n drill -o wide
kubectl get deploy order-api -n drill -o yaml
```
- Expected result: All three order Pods are ready, none has a deletion timestamp, the controller’s current revision matches the desired revision, and each Pod’s node is visible.
- Pass criteria: Desired, updated, and available replica counts are all 3 across 3 nodes, with 0 new restarts in the last 10 min.

#### Step 02: Calibrate the synthetic order entry point

- Responsible role: Business on-call
- Commands:

```bash
date -u
curl -fsS -w '\n%{http_code} %{time_total}\n' https://api.example.com/orders/<order-id>
```
- Expected result: The query returns the preloaded order ID, the gateway can trace the backend instance, and submission and acknowledgment volumes are stable on the synthetic order dashboard.
- Pass criteria: Capture at least 6000 orders over 5 consecutive minutes, with a success rate of at least 99.9% and baseline P95 no higher than 200 ms.

#### Step 03: Verify the disruption budget and deletion target

- Responsible role: Drill Commander
- Commands:

```bash
kubectl get pdb order-api -n drill -o yaml
kubectl get pod <pod-name> -n drill --show-labels
kubectl get pod <pod-name> -n drill -o jsonpath='{.metadata.uid}'
```
- Expected result: The PDB selector matches the target and the other two healthy instances. The target runs the current version. The old UID is recorded to distinguish Pods with the same name.
- Pass criteria: The PDB exists, 3 replicas are healthy, at least 1 disruption is allowed, and two people confirm that only the Pod with the 1 specified UID will be deleted.

#### Step 04: Monitor traffic drain and request completion

- Responsible role: Observer
- Commands:

```bash
kubectl get endpointslice -n drill -l kubernetes.io/service-name=order-api -w -o yaml &
kubectl logs -n drill <pod-name> -c <container> -f --timestamps
```
- Expected result: A separate terminal continuously displays ready endpoints and the old instance’s order logs. Before deletion, the backend UID can be looked up by in-flight request key.
- Pass criteria: The initial ready endpoints have 3 distinct UIDs. The target received at least 1 order in the last 10 s. Log timestamps differ by no more than 1 s.

#### Step 05: Delete one serving instance once

- Responsible role: Operator
- Commands:

```bash
date -u
kubectl delete pod <pod-name> -n drill --wait=false
```
- Expected result: The API accepts one normal deletion request. The old instance enters its grace period and starts refusing new orders. The replica controller detects the shortfall and creates a new Pod.
- Pass criteria: Only 1 original replica has a deletion event. No force flag was used. Neither of the Pods with the other 2 original UIDs is terminating.

#### Step 06: Measure time to drain the old endpoint

- Responsible role: Observer
- Commands:

```bash
date -u
kubectl get endpointslice -n drill -l kubernetes.io/service-name=order-api -o yaml
```
- Expected result: The old endpoint becomes unready or is removed. The gateway stops routing new orders to it. In-flight requests on existing connections still complete normally.
- Pass criteria: The old UID leaves the ready set within 10 s of the deletion request. At least 2 endpoints remain ready throughout. The old endpoint receives 0 new orders after draining.

#### Step 07: Track connection establishment on the new instance

- Responsible role: Operator
- Commands:

```bash
kubectl get pods -n drill -l app=order-api -o wide
kubectl wait -n drill --for=condition=Ready pod/<new-pod> --timeout=60s
kubectl logs -n drill <new-pod> --timestamps --tail=80
```
- Expected result: The new instance has a different UID. The probe passes after order database pool initialization and cache warmup. The first successful order appears in the logs.
- Pass criteria: Within 60 s of the deletion request, the new instance is ready and completes at least 1 order, with 0 pool creation failures.

#### Step 08: Assess order performance while short one replica

- Responsible role: Business on-call
- Commands:

```bash
kubectl logs -n drill -l app=order-api --since=3m --prefix --tail=-1
curl -fsS -w '\n%{time_total}\n' https://api.example.com/orders/<order-id>
```
- Expected result: The other two instances temporarily share the extra load. Gateway metrics still count failed requests before the old instance exited, even after its logs disappear.
- Pass criteria: From deletion until the replica count first returns to three, the gateway order success rate is at least 99.5% and end-to-end P95 is no higher than 350 ms.

#### Step 09: Restore the original replica count

- Responsible role: Operator
- Commands:

```bash
kubectl scale deployment/order-api -n drill --replicas=3
kubectl rollout status deployment/order-api -n drill --timeout=120s
kubectl get pdb order-api -n drill
```
- Expected result: The controller maintains the originally approved replica count. The new instance continues serving traffic. The PDB allows disruptions again after the old instance releases connections.
- Pass criteria: Restore 3 available replicas within 120 s. The PDB allows at least 1 disruption. The old instance has 0 active sessions remaining.

#### Step 10: Replay and reconcile using the original idempotency keys

- Responsible role: Data on-call
- Commands:

```bash
curl -fsS -H 'Idempotency-Key: <request-key>' -H 'Content-Type: application/json' --data-binary @<payload-file> https://api.example.com/orders
curl -fsS https://api.example.com/orders/<order-id>
```
- Expected result: Replay each sample with its original request body and idempotency key. Duplicate submissions return the original order ID. Event records match the final business state.
- Pass criteria: Reconcile 100 idempotency keys spanning the window. Each key has exactly 1 order ID and 1 success event, with 0 duplicate writes and 0 unresolved transactions.

### 3.3 Rollback Plan

1. Pause synthetic orders immediately, seal the request key list, and do not issue a second deletion request.
2. Run kubectl get pods -n drill -o wide to confirm that the two healthy original instances are still serving traffic.
3. Use kubectl describe pod <new-pod> -n drill to check whether the image, quota, or probes are blocking startup.
4. Run kubectl scale deploy/order-api -n drill --replicas=3 to restore the original replica count.
5. Run kubectl rollout status deploy/order-api -n drill to confirm Deployment recovery.
6. Confirm that the old pool’s session count is zero. Resolve each order with an unknown commit outcome. Restore the scaling policy, then resume synthetic traffic in two stages.

### 3.4 Risk Assessment

| Risk | Impact | Control |
| --- | --- | --- |
| Direct Pod deletion bypasses the PDB | Concurrent maintenance could leave no replicas serving traffic | Freeze rollouts and manually verify the disruption budget |
| Gateway reuses old persistent connections | New orders go to a terminating process | Track when the old UID last received an order |
| Probe passes before warmup finishes | Connections may time out on the first batch of orders | Count the instance as available only after its first successful order |
| Transaction commits but acknowledgment is lost | Replay could create duplicate transaction records | Retry with the original idempotency key and verify the event table |
| Old logs disappear after Pod deletion | Process termination order cannot be determined | Export timestamped logs to external storage in advance |

