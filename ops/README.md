# Operations

## Task states
- `PLANNED` — defined but not started.
- `IN_PROGRESS` — work is actively being performed.
- `BLOCKED` — a dependency prevents progress.
- `NEEDS_APPROVAL` — owner decision required.
- `VERIFICATION` — output exists and is being checked.
- `DONE` — completed and verified.
- `FAILED` — attempted and failed; evidence should be recorded.

## Report format
Every report should include:
1. Reporting period and timestamp.
2. Work actually completed.
3. Evidence or repository paths.
4. Current stage and blockers.
5. Cost status (must remain ₹0).
6. Decisions or approvals needed.
7. Next concrete action.

## Truthfulness rule
Do not report a task as running in the background unless a persistent runtime or automation has actually been deployed and checked. Do not report an email as sent unless the email action returns success.
