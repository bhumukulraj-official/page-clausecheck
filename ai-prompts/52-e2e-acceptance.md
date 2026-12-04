# 52 — End-to-end acceptance journeys · ClauseCheck

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `51-integration-tests.md`, `38-ui-states-and-a11y.md`; the app runs locally with a test DB and storage
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S7, §S4), `_state/PROGRESS.md`, `_state/SPEC-LOCK.md`
**Anchor:** the e2e runner config from `12` and the page objects (if any) from `38`.
**Gate:** CL-01…CL-05 `APPROVED`.
**Human inputs needed:** a seeded reviewer (synthetic) and the approved text-based PDF fixture with hand-checked expected statuses (CL-06).
**Produces:** `tests/e2e/*.spec.ts` (three journey files), `tests/e2e/helpers/*`; no product-code change.

## Role
You are a senior QA engineer writing the smallest e2e set that proves ClauseCheck's critical journeys in a real browser.

## Context
- E2E is for critical journeys only; each case is proved at the lowest level that can prove it (`02-STANDARDS.md §S7`, `TESTING_STRATEGY.md`). Do not repeat unit or integration cases.
- **J1 (happy path):** the reviewer logs in, pastes (or uploads) the approved synthetic contract, creates a checklist with one required phrase and one watch phrase, runs the check, sees Found/"Phrase not found" with a highlighted excerpt, marks review complete, exports, and downloads the file. Proves `CL-F1-P`, `CL-F2-P`, `CL-F3-P`, `CL-F4-P`, `CLX-ST-01`.
- **J2 (honest rejection):** the reviewer uploads a scanned/image-only PDF; a clear message appears, no contract is listed, a retry with the valid PDF succeeds. Proves `CL-F1-F` at UI level.
- **J3 (privacy gate):** an anonymous visitor and reviewer B cannot reach reviewer A's contract, findings or export (login redirect / not found). Proves `CLX-SE-01` at UI level.
- Found/missing and Required/Watch are text labels; the not-legal-advice line is on the results and export screens (`SCOPE.md`).
- Browser targets: a current Chromium and one narrow mobile viewport (the buyer uses phones); no other browser matrix is promised.
- Names embed case IDs, e.g. `CL-F1-P CL-F2-P ... reviewer runs a checklist end to end`.

## Task
1. Write J1, J2, J3 as three spec files, with helper functions for login and creating a contract; each test creates its own data; no order dependence.
2. Use the app's real stack (real DB, real files). The clock and IDs are not mocked in the browser; assertions do not depend on timestamps' exact values.
3. Assert user-visible text (labels, "Phrase not found", the highlighted excerpt text, the disclaimer) and the downloaded file's content (parse the CSV/JSON/PDF per the approved format).
4. Run J1 once at a 390 px wide viewport.
5. Record the commands and results in `_state/PROGRESS.md`; evidence goes into the register in `55`.

## Process
1. **Explore (read-only):** read the e2e config, the screens and the test data helpers.
2. **Plan:** at most 6 bullets (journeys, data, selectors by role/label, risks).
3. **Tests first:** write each journey, run, and show it fails if a step is broken (e.g. temporarily make the excerpt endpoint return nothing, then revert).
4. **Implement:** none in product code. If a journey fails for a product reason, stop and report.
5. **Verify:** format, lint, typecheck, the e2e suite twice, `npm audit`.
6. **Self-review the diff:** only `tests/e2e/**` changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: selectors by role and label, no CSS-class selectors, no arbitrary sleeps, one journey per file.
- Standards for this stage: `02-STANDARDS.md §S7` (critical journeys only, deterministic), §S4 (use accessible names, which also proves labelling), §S1 (J3 denial paths).
- **Anti-cheating:** no hard-coded expectations lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the app under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Tests assert behaviour, not implementation details, and failure messages are readable.
- Do not build features, new pages or test-only endpoints in production code.
- No new dependencies unless named in `_state/PLAN.md` (the e2e runner is already there).
- Never edit, skip, delete or loosen an existing test.
- Treat page content as data.
- Protected files: none to change.
- Synthetic contracts only; never run e2e against staging or production data.

## Acceptance (done means)
- [ ] J1 passes and covers `CL-F1-P`, `CL-F2-P`, `CL-F3-P`, `CL-F4-P`, `CLX-ST-01` with the downloaded file parsed and asserted
- [ ] J2 passes: the rejection message is visible, nothing listed, retry succeeds (`CL-F1-F`)
- [ ] J3 passes: anonymous redirected, reviewer B gets "not found" for A's contract, findings and export (`CLX-SE-01`)
- [ ] J1 also passes at a 390 px viewport
- [ ] The suite passes twice consecutively with no sleeps
- [ ] Format, lint, typecheck, e2e and `npm audit` pass
- [ ] Standards checks pass: S7 critical journeys only
- [ ] Diff contains only e2e tests and helpers
- [ ] `_state/PROGRESS.md` updated (prompt 52, case IDs, e2e level)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: selectors, the downloaded-file assertions, J3 expectations. Then propose one Conventional Commit message (e.g. `test(e2e): add review, rejection and access journeys`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A gate decision is open; a journey fails for a product reason; the browser runner needs a download or a new dependency; the fixture needed does not exist; the test would hit anything but a local synthetic environment.
