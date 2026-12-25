# Drill Command Handbook | Field excerpt

Adapted from the Drill Command Handbook for Pod Kill and Rebuild. The full handbook is in the paid Chaos Engineering Drill Kit. Use this excerpt for the briefing and keep the approved Runbook open alongside it. T3 governs execution; T4 governs rollback.

## Assign the four roles

Record names in T1 before the window opens. Ask each person to describe what they will watch and what they can do without waiting for permission. Everyone must be able to call a stop. The Drill Commander and Operator must be different people.

- Drill Commander: Confirm the baseline, give the order to begin and decide when the team can advance. Notify stakeholders and own the handoff if an incident starts. Do not run the injection commands yourself.
- Operator: Work down T3 and report the result of each step. Keep the approved rollback steps within reach. Do not skip a check, change a parameter or substitute a different target because the approved one is unavailable.
- Business Verification: Probe the order path independently. Compare the response with what the test database recorded. A successful command in the Operator’s terminal cannot tell you what happened to an order whose acknowledgment never arrived.
- Monitoring Watch: Follow gateway metrics, endpoint changes and alerts. Call a stop as soon as a red line is reached. You may also serve as Scribe. Record times as events happen; do not silence alerts or reconstruct the timeline afterward.

## Open the window and set the reporting rhythm

Before the window, the business on-call pauses rollouts and enables the synthetic tenant at T-30min. At T-5min the observer starts recording endpoint changes and order transactions. Confirm who is covering those duties and who will reconcile the keys when the replacement starts serving.

Ask each role to read back the baseline from their own evidence. Compare the original Pod UIDs with the ready endpoints. Check that the gateway is counting synthetic attempts, including failures. If a required signal is missing, do not start.

The Commander opens with “Drill window open, baseline confirmed” and orders “Inject S<n>.” Use the approved step identifier in place of the placeholder. Only the Operator acts on the order.

At each step the Operator reports “S<n> executed at <time>.” Business Verification reports what the client saw. Monitoring Watch reports the matching readings and any alerts. The Scribe records the evidence in the Operations Log. Wait for the Commander to confirm before advancing. A stop interrupts this sequence immediately.

## Read the stop lines aloud

Use the approved limits, not a dashboard’s default color. The following text comes from the Pod Kill and Rebuild plan, section 3.1.

If any sample shows fewer than 2 endpoints able to serve traffic, a second instance starts terminating, or 1 duplicate charge occurs, stop synthetic writes immediately. Do not delete another Pod. Also start recovery if the order success rate stays below 99% for 30 consecutive seconds, P95 exceeds 600 ms, or the replacement instance is still not ready 60 s after deletion. After the old instance exits, if database connection usage exceeds 85% of the limit for 20 s, rate-limit traffic first, then check connection establishment in the new pool. Do not restart instances in bulk.

Stop also if impact escapes scope, samples are insufficient, monitoring goes blind, communication fails, rollback becomes unreliable or the latest rollback time arrives. Write that time down before opening the window. Nobody needs to prove a cause before speaking up.

## Abort and recover

Say “Stop the drill.” Stop injection immediately. Do not debate the reason. The Commander orders rollback or a transition to incident response. The Scribe marks the stop time and trigger while the Operator switches to T4.

Pause synthetic orders and seal the key list. A deletion cannot be undone by issuing another one. Confirm the healthy original instances are serving, check for startup blockers and restore the approved replica count using T4. Verify rollout status. Check that the old pool has no sessions left and resolve unknown commits before restoring the scaling policy and resuming synthetic traffic in two stages.

If rollback fails or users remain affected, the Commander declares the transition to incident response. The on-call lead takes over. Give the lead the timeline, current impact and last confirmed rollback step. Record the handoff time and who took over separately in the summary. Participants now assist the response rather than continuing the experiment.

## Close on evidence

Have each role read back recovery evidence. Include the gateway results and reconciliation, not just replica counts. The Commander says “Rollback complete, recovery confirmed” and closes the window only when the evidence supports it. Do not inject again while recovery is unconfirmed.

Use one time zone throughout. Save sanitized command output and evidence references with query filters visible. Omit credentials, user data and internal topology. Give each improvement an owner, due date, acceptance method and retest scenario. Start the next review with overdue actions.
