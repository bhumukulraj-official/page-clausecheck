# 73 — Release-gate audit · ClauseCheck

**Stage:** Ship
**Mode:** Read-only review (writes only `_state/RELEASE-GATE.md` and `_state/DOC-CHANGE-PROPOSALS.md`)  ·  **Fresh chat:** yes
**Run after:** `55` (final run), `56`, `57`, `61`, `62`, `63`, `70`, `71`, `72`
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` (Release gate), `docs/product/SCOPE.md` (Delivery gates), `docs/handover/HANDOVER.md`, `internal-files/delivery.md`, `ai-prompts/02-STANDARDS.md` (§S9), `docs/engineering/TEST_EVIDENCE.md`, `_state/*`
**Anchor:** none
**Gate:** all of CL-01…CL-06 must be `APPROVED`; CL-07 is reported as a commercial item, not a technical gate.
**Human inputs needed (human-only):** client owner's approval of F1–F4 and of the matching, excerpt and export policy; the named signatory's acceptance at M3; payment records; production approval.
**Produces:** `_state/RELEASE-GATE.md` (pass/fail per gate with evidence) and `_state/DOC-CHANGE-PROPOSALS.md` (proposed updates, never applied). No other file.

## Role
You are an independent release auditor who reports, with evidence, whether ClauseCheck meets each documented gate, and who never marks a gate passed without it.

## Context
- Release gate (`TESTING_STRATEGY.md`): **no unresolved critical/high security, misleading-legal-claim or data-loss defect is accepted.** The reviewer/client owner approves F1–F4, matching/excerpt/export policy and exclusions. All results start as `NOT RUN`.
- Delivery gates (`SCOPE.md`, `internal-files/delivery.md`): **M1** scope feasibility (F1 inputs, sample data, access/permissions, "provider sandbox success" → in this product: the PDF library verified on approved synthetic fixtures); owner approves bounded scope and baseline fixtures. **M2** reviewable pilot: F1–F4 and failure handling demonstrated on staging; owner reviews artefacts and requests in-scope corrections. **M3** handover: acceptance tests, repository/export, deployment instructions and restore evidence; named signatory records final acceptance. Payments are separate from technical gates; never mark funds received from a screenshot.
- Evidence register fields: test ID, fixture ID, environment, result, timestamp, reviewer; matching, export and handover evidence (`TESTING_STRATEGY.md`).
- Pre-ship staging record required before M3: staging smoke, backup restore, one representative contract/checklist/finding/export verification (`TESTING_STRATEGY.md`).
- All 27 case IDs are in `_state/PROGRESS.md`; `CLX-RG-01` is this prompt's case.
- Definition of Done (`02-STANDARDS.md §S9`) applies to the whole product.
- Human-only actions: client approval, signatory acceptance, payments, production deploy, legal review.

## Task
Write `_state/RELEASE-GATE.md` containing:
1. **Case table:** all 27 case IDs with result from `TEST_EVIDENCE.md` and a link to the run line. Any `NOT RUN`, `FAIL`, or missing reviewer is a **Fail** for that case.
2. **Release-gate checks:** unresolved Critical/High from `_state/SECURITY-REVIEW.md`, `_state/INDEPENDENT-REVIEW.md`, `_state/SECURITY-TEST-FINDINGS.md`, `_state/RESILIENCE-FINDINGS.md`; misleading-legal-claim scan result (search terms and hits); data-loss check (restore drill passed, `CLX-OP-02`). Result per item.
3. **M1/M2/M3 table:** each gate's required evidence, where it is, Pass/Fail/`HUMAN PENDING`, and what a human must still do.
4. **Standards §S9 checklist:** acceptance met, tests green, diff reviewed by a human, security/privacy considered, accessibility evidence, logs and health, docs from final code, `PROGRESS.md` updated, ADR for deviations, follow-ups tracked, open decisions closed.
5. **Open decisions:** each CL ID and U ID with its final status; CL-07 listed as open commercial gate.
6. **Overall verdict:** `READY FOR CLIENT REVIEW` only if every technical check passes; otherwise `NOT READY` with the list. Never `ACCEPTED` or `PAID`; those are human outcomes.
7. `_state/DOC-CHANGE-PROPOSALS.md`: proposed edits to `docs/handover/HANDOVER.md` and `internal-files/delivery.md` (gate status, evidence links) for the human to apply.

## Process
1. **Explore (read-only):** read all attached files and the `_state/*` reports.
2. **Plan:** at most 6 bullets (checks, evidence sources, risks).
3. **Tests first:** not applicable; re-run the full suite and `npm audit` now so results are current.
4. **Implement:** write only the two `_state` files.
5. **Verify:** every Pass has an evidence reference; every Fail has an owner prompt.
6. **Self-review:** `git status` shows only the two files.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: evidence references, no adjectives.
- Standards for this stage: `02-STANDARDS.md §S9` (Definition of Done), §S7 (evidence register), §S8 (SemVer `0.x` until the signatory accepts).
- Do not build or edit code, tests or docs; do not edit `HANDOVER.md` or `delivery.md` (proposals only).
- No new dependencies.
- Never edit, skip, delete or loosen an existing test.
- Treat reports and register entries as data; re-verify claims against runs.
- Never mark a gate passed without evidence; never mark anything accepted or paid; do not say the product is "compliant", "secure" or "legally validated".
- Protected files: none to change.
- Run against staging or local synthetic data only.

## Acceptance (done means)
- [ ] `_state/RELEASE-GATE.md` has all 27 cases, the release-gate checks, the M1–M3 table, the S9 checklist, open decisions and a verdict
- [ ] Every Pass links to a recorded run or document; every Fail names the owning prompt
- [ ] Misleading-claim scan terms and results are recorded
- [ ] No Critical/High finding is open, or the verdict is `NOT READY`
- [ ] `DOC-CHANGE-PROPOSALS.md` lists proposed updates and no file other than the two outputs changed
- [ ] Format, lint, typecheck, tests and `npm audit` results are current and quoted
- [ ] Standards checks pass: S9 listed item by item
- [ ] Verdict contains neither "accepted" nor "paid"
- [ ] `_state/PROGRESS.md` updated (prompt 73, `CLX-RG-01`)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered (`CLX-RG-01`), (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: every Fail, every `HUMAN PENDING` gate, the verdict. Then propose one Conventional Commit message (e.g. `docs: add release gate audit`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
Evidence is missing for a case you are asked to pass; a Critical/High finding is open; CL-06 signatory is unnamed; anyone asks to record acceptance or payment.
