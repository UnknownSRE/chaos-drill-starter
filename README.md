# Chaos Drill Starter

What happens to an order if a Pod exits after commit but before the client sees a response? This free sample helps a team follow the order, not just the replica count.

Free download: https://yumeng7.gumroad.com/l/enxczr

## Quickstart

1. Read `kit/00-START-HERE.md` and the command excerpt. Make a private working copy outside this repository. You supply the staging service, test database, gateway and synthetic traffic.
2. Fill in the plan and assign the roles. Agree on the stop lines, get approval in the review record and rehearse Runbook T4 before starting T3.
3. Check prerequisites and record the baseline. Run only the approved steps. Log commands and independent observations. Reconcile the original keys before writing the summary.

## Safety

Use isolated staging with no real orders. Direct Pod deletion bypasses the disruption budget. Verify the target UID with another person. Anyone can stop the drill. On a red line or loss of visibility, stop injection and switch to T4. Do not delete another Pod. Never commit filled-in logs or sensitive data.

## Files

```text
.
├── 00-START-HERE.{md,docx}
├── 00-Drill-Command-Handbook-Excerpt.{md,docx}
├── 01-Pod-Kill-and-Rebuild/
│   ├── 01-Drill-Plan.{md,docx}
│   ├── 02-Runbook.xlsx
│   ├── 03-Review-Record.xlsx
│   ├── 04-Operations-Log.{md,docx}
│   └── 05-Drill-Summary.{md,docx}
└── Shared-Templates/
    ├── Pre-Drill-Checklist.xlsx
    └── Observation-Sheet.xlsx
```

## Sample license

Use internally. Share the Gumroad link rather than re-uploading the ZIP or republishing the templates. This is a sample of the paid [Chaos Engineering Drill Kit](https://yumeng7.gumroad.com/l/rivexd) — 12 core scenarios plus a bonus failover drill, launch code LAUNCH29.
