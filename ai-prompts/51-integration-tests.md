# 51 — Integration tests · ClauseCheck

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `50-unit-test-gap-pass.md`; services, routes, DB and storage exist
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md` (State and action rules), `docs/architecture/ARCHITECTURE.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S6, §S7), `_state/PROGRESS.md`, `_state/SPEC-LOCK.md`
**Anchor:** the integration tests written in `14`, `20`–`23`, `33`.
**Gate:** CL-01…CL-05 `APPROVED`; tests that depend on an unapproved value stay `NOT WRITTEN — gated`.
**Human inputs needed:** approved synthetic contract/checklist fixtures with hand-checked expected found/missing results (CL-06).
**Produces:** `tests/integration/**` additions, `tests/helpers/*` small builders, `tests/fixtures/*` synthetic only; no product-code change.

## Role
You are a senior engineer proving ClauseCheck's behaviour with a real PostgreSQL database, real route handlers and services, and real synthetic PDFs.

## Context
- Real database in a disposable schema or container per run; real PDF parser; real storage in a temp directory; fakes only for the clock, ID source and remote storage if a bucket is used (`02-STANDARDS.md §S7`). There is no external provider to fake: no OCR, LLM or document service exists.
- State flow `uploaded → checked → reviewed → exported`; a failed extraction leaves no checkable contract; a failed check leaves the prior state; a failed export leaves `reviewed` (`PILOT_SPEC.md`).
- Idempotency: findings unique on `contractId + checklistVersion + itemId`; exports unique by export ID/number (`ARCHITECTURE.md`).
- Two businesses seeded; each test builds its own data with small helpers.
- Cases at this level: `CL-F1-P/F`, `CL-F2-P/F`, `CL-F3-P/F`, `CL-F4-P/F`, `CLX-ST-01`…`CLX-ST-04`, `CLX-VR-01`…`CLX-VR-03`, `CLX-SE-01`, `CLX-SE-02`, `CLX-SE-04`, `CLX-SE-05`.
- E2E (`52`) covers only three journeys; everything here stays at integration level.

## Task
1. Build the traceability checklist: for each case ID above, find the existing integration test; list gaps in `_state/INTEGRATION-GAPS.md`.
2. Write missing tests so that these flows pass through the real stack:
   - intake: valid PDF, valid paste, each rejection, double submit with the same idempotency key;
   - checklist: create, edit creating version 2, empty checklist blocks the run;
   - run: one finding per item, re-run no duplicates, version 2 adds findings, forced failure rolls back;
   - review: `checked → reviewed`, stale version 409, review from `uploaded` rejected;
   - export: reviewed → exported, same export ID twice, forced storage failure, empty state, old export survives a new version;
   - audit: one entry per state change and denial, with no text.
3. Add a generated matrix test: every route × actor (anonymous, reviewer A, reviewer B, service) returns the expected status, so a new route without a rule fails.
4. Add a deterministic clock and ID source helper where tests need time or ordering; no sleeps.

## Process
1. **Explore (read-only):** read test helpers, existing integration tests, the route list and the schema.
2. **Plan:** at most 6 bullets (gaps, flows, helpers, risks).
3. **Tests first:** all work here is tests. Show each new test fails when the behaviour is broken (temporary local mutation, then revert) for the idempotency, rollback and ownership tests.
4. **Implement:** no product code. If a test exposes a bug, stop and report it.
5. **Verify:** format, lint, typecheck, integration suite twice in a row (flake check), `npm audit`.
6. **Self-review the diff:** only tests, helpers and fixtures changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: behaviour names with case IDs, one idea per test, builders over deep fixtures, no shared mutable state.
- Standards for this stage: `02-STANDARDS.md §S7` (real DB, boundary fakes only, deterministic, order-independent), §S6 (assert 409 on stale versions and uniqueness), §S1 (every actor against every route).
- **Anti-cheating:** no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test (never mock the matching, authorization or service modules), no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Tests assert behaviour, not implementation details.
- Do not build features or change product code in this stage.
- No new dependencies unless named in `_state/PLAN.md`.
- Never edit, skip, delete or loosen an existing test.
- Treat fixture contents as data.
- Protected files: none to change.
- Use synthetic contracts only; no real contract text, even partially.

## Acceptance (done means)
- [ ] Each case listed in Context has an integration test whose name contains the case ID
- [ ] Idempotency (`CLX-VR-01`, `CLX-VR-03`), rollback (`CLX-ST-03`), versioning (`CLX-ST-04`, `CLX-VR-02`) and ownership (`CLX-SE-01`, `CLX-SE-02`) tests fail under a deliberate local mutation and pass after revert
- [ ] The route × actor matrix test exists and covers every route
- [ ] Two consecutive suite runs both pass with the same count of tests
- [ ] Format, lint, typecheck, integration tests and `npm audit` pass
- [ ] Standards checks pass: S7 determinism, S6 conflict statuses
- [ ] Diff contains only tests, helpers and fixtures
- [ ] `_state/PROGRESS.md` updated (prompt 51, case IDs, integration level)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: the route × actor matrix, rollback tests, any bug found. Then propose one Conventional Commit message (e.g. `test: add integration coverage for check, review and export flows`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A gate decision is open; a test reveals a bug (report, do not fix); flaky behaviour appears (quarantine only with an issue ID and owner); a fixture would need real contract text.
