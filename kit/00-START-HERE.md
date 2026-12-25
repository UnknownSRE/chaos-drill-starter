# Chaos Drill Starter

Can a client time out on an order that the database has already committed? This free game day follows a synthetic order through the graceful deletion of one serving Pod. You will check the gateway handoff and reconcile orders before calling the service healthy.

This is a complete drill, not a deployed lab. Bring an isolated staging cluster, an order service with a test database, synthetic traffic and monitoring. The result says nothing about forced termination or power loss.

## Before anyone touches the cluster

Staging first. The templates do not authorize a change. Replace placeholders in a working copy and review capacity, thresholds and rollback with your approvers. Keep real traffic out. Direct deletion bypasses the disruption budget. Have a second person verify the target name and UID.

Anyone can say “Stop the drill.” Read the red lines at the top of Runbook T3 aloud. If one applies, stop injection immediately and switch to T4. Stop even without a metric breach if visibility or communication fails. Never delete another Pod to see if the result repeats.

## Plan for about half a day

Allow separate time to build the environment and obtain approvals. The plan estimates 65 minutes for the drill itself, including reconciliation and review. Use the rest of the session for preparation and follow-up.

1. Brief the team. Read the Command Handbook Excerpt. In 01-Pod-Kill-and-Rebuild, review 01 Drill Plan and record the decision in 03 Review Record. The plan, log and summary come in both Markdown and Word; choose one copy of each to edit.
2. Rehearse. Assign roles in 02 Runbook, check T2 and complete Shared-Templates/Pre-Drill-Checklist.xlsx. Walk through T4 before injection. Cancel if a prerequisite is missing or the baseline fails.
3. Run. Follow T3 one step at a time. Record actions in 04 Operations Log and independent readings in Shared-Templates/Observation-Sheet.xlsx. Keep T4 open.
4. Close. Verify recovery and reconcile the original keys. Replace example results in 05 Drill Summary with your evidence. Finish within 48 hours, with an owner, due date and retest criteria for each fix.

## Other drills in the full kit

| Scenario | What it tests |
| --- | --- |
| 02 Node Drain | Can workloads move and volumes remount on a standby node? |
| 03 Network Latency Injection | Does a slow quote path exhaust the timeout budget? |
| 04 Network Packet Loss Injection | Can payment retries avoid duplicate charges? |
| 05 DNS Failure | Can quotes fall back when the primary lookup returns SERVFAIL? |
| 06 Dependency Timeout | What happens to checkout when the risk service stalls? |
| 07 Database Connection Exhaustion | How does a test replica behave when its pool fills? |
| 08 Cache Avalanche | Can the origin cope when catalog keys expire together? |
| 09 Disk Full | Do blocked log writes stall requests? |
| 10 Clock Skew | Do credentials and leases behave correctly under clock offsets? |
| 11 Configuration Rollback | Can a rollout undo a connection pool sizing error? |
| 12 Gateway Rate Limiting | Are quotas isolated and excess requests rejected with 429? |
| Bonus: Nginx + Keepalived Active-Standby Failover | Does the standby take over the virtual IP and fail back cleanly? |

## Get the full kit

I made this starter from my Chaos Engineering Drill Kit. The full kit includes all 12 core drills plus the bonus, the complete handbook, Postmortem Template and Quarterly Schedule. Regular price: $39. Code LAUNCH29 brings it to $29 while available. The code may expire.

https://yumeng7.gumroad.com/l/rivexd

Free sample license: Use internally. Share the Gumroad link rather than re-uploading the ZIP or republishing its contents.
