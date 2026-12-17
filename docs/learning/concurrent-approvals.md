# Concurrent approvals: what the code does and what is not yet proven

Status: findings from reading the code at commit 57a8941 (v0.3.0, public main). Re-verified on 2026-12-17. The race test described below is **not written yet**.

## Question

Two approvers click **Approve** on the same `SUBMITTED` record at the same moment. What should happen, and does SecureFlow do it?

## Desired behavior

Exactly one request succeeds (200). The other is rejected with a conflict (409). The record ends up `APPROVED` by the winner, with one `APPROVE_RECORD` audit row.

## What the code does today

- `repository.transition_record` runs a single conditional statement: `UPDATE records SET status = ?, ... WHERE id = ? AND status = ?`, then treats `rowcount != 1` as a lost race.
- `app.approve_record` does not read the record first. It calls `transition_record` and returns 409 if nothing was updated.
- Because the check and the write are one atomic database step, there is no read-then-write gap for a second request to slip into.

## Gaps found (verified by reading, not yet fixed)

| Gap | Evidence |
|-----|----------|
| No test fires two requests at once. The 409 path is untested. | No threading or parallel test in `tests/` |
| Only one approver is seeded, so "approver A vs approver B" cannot be tested as written. | `DEMO_USERS` in `db.py` |
| Creating a record has no idempotency key or uniqueness constraint, so a double-click or client retry creates two records. | `records` table in `db.py`, `add_record` in `app.py` |
| Audit rows are written on a separate connection after the state change, so a crash in between leaves state without an audit row. | `log_audit` in `repository.py` |
| The loser of a race leaves no audit row, because only 401 and 403 are audited. | `audit_http_exception` in `app.py` |
| The UI does not disable buttons while a request is in flight. | `ui.py` |

## Why a passing race test proves little

If a developer replaced the conditional update with "read the row, check the status in Python, then update unconditionally", a race test would fail only when both requests land between the read and the write. Most runs would pass. So:

1. 100 green runs do not prove the absence of a race.
2. A test must be shown to fail against deliberately broken code before its green result means anything.

## Planned test (next pull request)

- API level, two threads released together with a `threading.Barrier`, each with its own login session.
- Assert: one 200 and one 409; the database row is `APPROVED` by the winner; exactly one `APPROVE_RECORD` audit row.
- Prove it can go red: inject the read-then-update defect, run the test, record what happens, restore the code.

## Sources checked

- Kleppmann, *Designing Data-Intensive Applications*, transactions chapter (chapter 7 in the 2017 edition, chapter 8 in the 2nd edition).
- Stripe, [Idempotent requests](https://docs.stripe.com/api/idempotent_requests).
- SQLite, [Isolation in SQLite](https://sqlite.org/isolation.html).
