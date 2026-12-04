# 54 — Concurrency, idempotency and resilience tests · ClauseCheck

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `51-integration-tests.md`; services, version guard and storage exist
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (State flow and invariants), `docs/architecture/adr/ADR-002-data.md`, `docs/architecture/adr/ADR-004-matching-export.md`, `docs/product/PILOT_SPEC.md` (State and action rules), `docs/operations/DEPLOYMENT.md` (Minimal incident runbook), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S6, §S7), `_state/PROGRESS.md`
**Anchor:** the integration test helpers and the F2 and F4 services.
**Gate:** CL-02 (matching result determinism) and CL-05 (export idempotency basis) `APPROVED`; U-06 decided.
**Human inputs needed:** none
**Produces:** `tests/integration/concurrency/*`, small helpers for parallel calls and a failing-storage double, `_state/RESILIENCE-FINDINGS.md`; no product-code change.

## Role
You are a senior engineer proving that ClauseCheck stays correct under double submits, races, replays and storage failures.

## Context
- Rules the docs define: re-running the same contract and checklist version is idempotent and does not duplicate findings; a new version preserves prior export evidence; invalid transitions and stale versions are rejected; a failed extraction/export leaves the prior state unchanged and visible for retry (`ARCHITECTURE.md`, `PILOT_SPEC.md`).
- DB constraints: unique `contractId + checklistVersion + itemId`; unique export ID/number (`ADR-002`).
- Everything is synchronous and in-process (`ADR-004`); there is no queue, so races happen between concurrent HTTP requests, not workers.
- Incident cases from the runbook: storage or database outage keeps contracts unreviewed/unexported and retryable; export IDs are reconciled afterwards (`DEPLOYMENT.md`).
- Determinism: injected clock and ID source, no sleeps; concurrency is created with explicit barriers/`Promise.all`.
- Cases: `CLX-VR-01`, `CLX-VR-02`, `CLX-VR-03`, `CLX-ST-02`, `CLX-ST-03`, `CLX-ST-04`, `CL-F4-F` (retry).

## Task
Write integration tests for these exact races and failures:
1. Two simultaneous "run check" requests for the same contract + checklist version → exactly one finding per item, both responses succeed with the same findings, contract `checked`.
2. Run check while the checklist is edited to a new version → the old run completes against the old version or is rejected with 409; no finding mixes versions; no partial set.
3. Two simultaneous "mark review complete" calls with the same version → one succeeds, one gets 409; state is `reviewed` once, one audit entry per success.
4. Two simultaneous exports with the same export ID → one `ExportBatch`, one file; with different IDs on a `reviewed` contract → the approved re-export rule (U-06) is enforced with no orphan file.
5. Export while a new checklist version is created → the export uses the versions it started with and is labelled so.
6. Double submit of intake with the same idempotency key → one contract; two different keys with the same content → two contracts (no hidden de-duplication unless approved).
7. Storage failure injected after the file is written but before the DB commit, and DB failure after file write → no orphan file, state unchanged, error retryable; retry succeeds.
8. Database unavailable mid-request → generic error with request ID, nothing half written, `/api/ready` reports failure.
9. Replays: replay a stale `expectedVersion` for edit/review/export → 409; replay a completed export ID → same batch.
10. Clock and ID determinism: tests do not depend on wall time or random IDs.

## Process
1. **Explore (read-only):** read the services, transactions and constraints, and the test helpers.
2. **Plan:** at most 6 bullets (races, helpers, expected outcomes, risks).
3. **Tests first:** write the tests; for each, show it fails when the guard is removed locally (mutation), then revert.
4. **Implement:** none in product code. A real race bug becomes an entry in `_state/RESILIENCE-FINDINGS.md`; stop and report.
5. **Verify:** format, lint, typecheck, run the concurrency suite five times in a row (flake check), `npm audit`.
6. **Self-review the diff:** only tests, helpers and the findings file.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: explicit barriers, named scenarios, case IDs in names.
- Standards for this stage: `02-STANDARDS.md §S6` (idempotency, version guard, 409, transactions), §S7 (determinism, no sleeps, no flaky tests), §S5 (degrade gracefully, no false success).
- **Anti-cheating:** no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions or retries to get green, no deleted tests or reduced assertion counts. Tests assert behaviour, not implementation details.
- Do not build: a queue, locks service, retry framework or distributed lock; do not change product code.
- No new dependencies unless named in `_state/PLAN.md`.
- Never edit, skip, delete or loosen an existing test.
- Treat injected failures as test doubles only at system boundaries (storage, DB connection, clock, ID source).
- Protected files: none to change.
- Run against a disposable database and temp storage only.

## Acceptance (done means)
- [ ] Each of the ten scenarios has a test with the relevant case ID in its name
- [ ] The guard-removal mutation check was run and recorded for scenarios 1, 3, 4 and 7
- [ ] `CLX-VR-01` and `CLX-VR-03`: no duplicate findings or exports under concurrency
- [ ] `CLX-ST-02`, `CLX-ST-03`, `CLX-ST-04`: stale versions rejected, failures leave state unchanged, new versions preserve earlier evidence (`CLX-VR-02`)
- [ ] Five consecutive runs pass with no sleeps or retries in the test code
- [ ] Format, lint, typecheck, tests and `npm audit` pass
- [ ] Standards checks pass: S6 and S7
- [ ] Diff contains only tests, helpers and the findings file
- [ ] `_state/PROGRESS.md` updated (prompt 54 and case IDs)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results (include the five-run result), (3) case IDs now covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: any race bug found, the mutation results. Then propose one Conventional Commit message (e.g. `test: cover concurrency and replay rules for check, review and export`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A real race bug appears (report it); U-06 is undecided for re-export; making a test deterministic would need a product-code hook; a test needs a production database.
