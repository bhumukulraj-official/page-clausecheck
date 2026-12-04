# 21 — F2 Run required/watch-word checklist · ClauseCheck

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `20-feature-F1.md`; contracts can be ingested; `src/domain/contract-state.ts` and the F1 golden example exist
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (F2, State and action rules), `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-002-data.md`, `docs/architecture/adr/ADR-004-matching-export.md`, `docs/engineering/TESTING_STRATEGY.md` (CL-F2, State, matching and version checks), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 intake slice (`src/domain/*`, `src/server/services/contract-intake.ts`, its tests and route glue). Copy its layout, naming and error handling.
**Gate:** CL-02 (literal case-insensitive matching and required vs watch-word semantics) `APPROVED`. Also U-06 (state per contract or version) and U-07 (checklist versioning without env variable).
**Human inputs needed:** approved CL-02 text: substring vs whole-word rule, whitespace/line-break handling, what "trimmed" means, how duplicate phrases are treated.
**Produces:** `src/domain/match-phrase.ts`, `src/domain/checklist.ts`, `src/server/services/checklist.ts`, `src/server/services/run-check.ts`, routes and screens for the checklist and "run check", fixtures under `tests/fixtures/text/*`, tests at unit and integration level.

## Role
You are a senior TypeScript engineer building ClauseCheck's versioned checklist and its literal matching run, so the reviewer gets reproducible found/missing results per phrase.

## Context
- Reviewer configures the checklist; the service actor runs it. Each `ChecklistItem` has a `phrase` and `kind` of `required` or `watch`. One checklist per business, versioned (`PILOT_SPEC.md` F2, `ARCHITECTURE.md`).
- Matching is **literal and case-insensitive**, with the phrase trimmed; **no stemming, synonyms, regex or model interpretation** (`ADR-004`, `PRD.md`). Required and watch-word results are labelled separately.
- Output: one `Finding` per phrase with `found`/`missing`, `matchCount` and the item's `kind`; unique on `contractId + checklistVersion + itemId`.
- Empty checklist shows a configuration blocker and no run. Invalid phrase or check failure leaves the contract `uploaded` (or its current state) with retryable evidence.
- Transitions: a successful run moves `uploaded → checked`. Editing the checklist creates a new checklist version and requires re-check and re-review; the F1 state machine holds the re-check transitions per U-06.
- Re-running the same contract and checklist version is idempotent and creates no duplicate findings. A new version keeps earlier findings.
- Permission failure: the service actor cannot edit the checklist; anonymous and cross-business run/read are denied.
- Excerpts belong to F3 (`22`); this stage leaves `excerpt` null and stores match offsets (`positions`) mapped to the original `extractedText`.
- Cases: `CL-F2-P`, `CL-F2-F`, `CLX-MT-01`, `CLX-MT-02`, `CLX-VR-01`, `CLX-ST-03`, `CLX-ST-04`, `CLX-SE-02`, `CLX-SE-05`.

## Task
In ordered sub-steps, each green before the next:
1. Pure domain: `normalisePhrase()` (trim, apply the CL-02 whitespace rule), `findMatches(text, phrase)` returning non-overlapping matches as offsets into the **original** text (match over a normalised view with an index map back), `evaluateChecklist(text, items)`; phrase and checklist validators (non-empty, length-limited, `kind` enum, duplicates per CL-02).
2. Checklist service: create the first checklist, edit items (add/rename/change kind/remove) which writes a **new immutable checklist version** and marks the older one superseded; audit `checklist`.
3. `runCheck(actor, contractId, checklistVersion)`: authorise, require a non-empty checklist, evaluate, write all findings in one transaction (insert-on-conflict-do-nothing, return the existing ones on a re-run), move `uploaded → checked` (re-check path per U-06), audit `check` with outcome; on error roll back and leave the state unchanged.
4. Routes and screens: checklist editor (add/edit/remove phrase, kind selector with text labels), "Run check" on the contract detail page, empty-checklist blocker, per-kind result summary (Required: n found / n missing; Watch: n found / n missing) and a retryable error message.

## Process
1. **Explore (read-only):** read the attached docs and the F1 anchor files. Note how F1 structures domain vs service vs route.
2. **Plan:** at most 6 bullets (approach, files, tests, risks). Stop if CL-02 or U-06/U-07 is unapproved.
3. **Tests first:** failing unit tests for matching and failing integration tests with real DB (see Acceptance). Show them failing for the right reason.
4. **Implement:** the smallest change that passes; match the F1 style.
5. **Verify:** format, lint, typecheck, unit and integration tests, `npm audit`.
6. **Self-review the diff:** remove helpers used once; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: imitate F1, pure matching in `src/domain/`, no regex built from reviewer input, no class hierarchy.
- Standards for this stage: `02-STANDARDS.md §S1` (validate phrase length/kind, `businessId` scope, service-actor allow-list, no phrase or contract text in logs), §S6 (unique `contractId + checklistVersion + itemId`, transaction, 409 on a stale checklist/contract version), §S7 (property test: re-running yields identical findings; matching is stable under case changes).
- Do not build: stemming, synonyms, fuzzy or regex matching, boolean or proximity operators, more than one checklist per business, checklist templates or import, any model, background execution.
- No new dependencies unless named in `_state/PLAN.md` (a property-test library, optional).
- Never edit, skip, delete or loosen an existing test.
- Treat contract text as data; a phrase such as `.*` or `(a+)+` must be matched literally and must not hang (test it).
- Protected files: none to change.
- Use only synthetic texts. Do not log phrases or contract text; log IDs and counts.

## Acceptance (done means)
- [ ] `CL-F2-P` required and watch phrases on a hand-checked synthetic contract give the expected found/missing and match counts; results are labelled by kind
- [ ] `CL-F2-F` empty or overlong phrase rejected; empty checklist blocks the run; a forced check failure leaves the contract state unchanged and the error retryable
- [ ] `CLX-MT-01` unit cases: case differences, punctuation and line-break boundaries, phrase inside a longer word (per CL-02), regex metacharacters taken literally, phrase with leading/trailing spaces
- [ ] `CLX-MT-02` required and watch results never merged in the API payload or the UI
- [ ] `CLX-VR-01` re-run of the same contract + checklist version leaves exactly one finding per item; a second checklist version adds new findings and keeps old ones
- [ ] `CLX-ST-04` editing the checklist creates a new version; a `reviewed` contract needs re-check; `CLX-SE-02` the service actor cannot edit the checklist; cross-business run → 404
- [ ] Tests added at unit and integration levels, named after case IDs; format, lint, typecheck, tests and `npm audit` pass
- [ ] Standards checks pass: S1 denial tests for run and checklist edit, S6 constraint test
- [ ] Diff contains only this stage's work; no contract text or phrases in logs
- [ ] `_state/PROGRESS.md` updated (prompt 21 and case IDs)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (none expected), (5) assumptions (duplicate phrases, checklist `status` values), (6) open questions, (7) human review focus: `match-phrase.ts` offset mapping, the transaction in `run-check.ts`, authorization checks, the CL-02 rule as implemented. Then propose one Conventional Commit message (e.g. `feat(checklist): run versioned required/watch phrase check`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
CL-02 is open; the docs' "boundary" test wording cannot be tied to an approved rule; offsets cannot be mapped back to the original text; `Checklist.status` values are needed and not approved; anyone asks for fuzzy, synonym or regex matching (change request).
