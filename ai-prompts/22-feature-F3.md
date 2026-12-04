# 22 — F3 Found/missing with surrounding sentence · ClauseCheck

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `21-feature-F2.md`; findings with `positions` exist for a checked contract
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (F3, State and action rules), `docs/architecture/ARCHITECTURE.md`, `docs/engineering/TESTING_STRATEGY.md` (CL-F3), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1 output encoding, §S4, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example for layout and the F2 service `src/server/services/run-check.ts` for how findings are written.
**Gate:** CL-02 (semantics, for labels) and CL-03 (excerpt length, sentence boundary rule, safe highlighting) `APPROVED`.
**Human inputs needed:** approved CL-03: maximum excerpt length, how a sentence is bounded, which match gets the excerpt when there are several.
**Produces:** `src/domain/excerpt.ts`, `src/server/services/excerpts.ts`, `src/server/services/review.ts`, findings screen and `HighlightedExcerpt` component, routes for "retry excerpt" and "mark review complete", tests.

## Role
You are a senior TypeScript/React engineer building the findings screen and excerpt logic for ClauseCheck: found or missing per phrase, with a bounded surrounding sentence and a safe highlight.

## Context
- Output: found/missing status and, when found, the surrounding sentence/excerpt with the literal match highlighted safely. Missing means **"phrase not found"**, never "concept absent" (`PILOT_SPEC.md` F3, `ADR-004`).
- Validation: excerpt boundaries and length enforced (`EXCERPT_MAX_CHARS`, CL-03); output escaped.
- Empty state: no findings shows an empty result and the checklist configuration.
- Error state: excerpt extraction failure shows the finding status **without a fabricated excerpt** and stays retryable.
- Permission failure: anonymous and cross-business findings are denied; public sharing is not implied.
- Reviewer marks review complete: `checked → reviewed` (`State and action rules`); the F1 state machine holds this transition. Editing the contract or checklist requires re-check and re-review.
- The results screen carries the product line "Not legal advice or a substitute for counsel." (`SCOPE.md` go/no-go); final wording is set by CL-05.
- Finding rows already hold `matchCount` and `positions` from F2; excerpt is null until computed here. The service actor computes excerpts; the reviewer views.
- Cases: `CL-F3-P`, `CL-F3-F`, `CLX-MT-03`, `CLX-MT-02` (UI labelling), `CLX-ST-01` (`checked → reviewed`), `CLX-ST-03`, `CLX-SE-01`.

## Task
In ordered sub-steps, each green before the next:
1. Pure domain: `buildExcerpt(text, matchStart, matchEnd, rules)` returning `{ before, match, after }` segments: the sentence containing the match, trimmed to the approved length at word boundaries, with an ellipsis marker flag (not a string concatenated into the text). Handle: match at text start/end, match longer than the limit, numbered clauses and abbreviations per the CL-03 rule, newlines, and several matches (use the approved selection rule).
2. Service: compute excerpts for `found` findings of a checked contract inside the service-actor path; on an error for one finding store no excerpt and return a retryable status; a retry action recomputes it. Audit `check` outcome `failure` without text.
3. Review service: `markReviewed(actor, contractId, expectedVersion)` — requires `checked`, uses the version guard (409 if stale) and audits `review`.
4. UI: findings list grouped by kind (Required, Watch) with text labels "Found" / "Phrase not found", match count, the excerpt rendered as three text nodes with the match in `<mark>` (no `dangerouslySetInnerHTML`), an "excerpt unavailable, retry" row, a "Mark review complete" button, the not-legal-advice line, and the empty state with a link to the checklist.

## Process
1. **Explore (read-only):** read the attached docs, F1/F2 anchor files and the checklist and findings schema.
2. **Plan:** at most 6 bullets (excerpt rules from CL-03, files, tests, risks). Stop if CL-03 is not approved.
3. **Tests first:** failing unit tests for `buildExcerpt` and integration/component tests listed in Acceptance. Show them failing for the right reason.
4. **Implement:** the smallest change that passes, imitating the F1 layout.
5. **Verify:** format, lint, typecheck, unit/integration/component tests, axe on the findings screen, `npm audit`.
6. **Self-review the diff:** remove unused props and helpers; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: segments, not HTML strings; pure domain; no new abstraction for one screen.
- Standards for this stage: `02-STANDARDS.md §S1` (escape output, `businessId`-scoped reads, 404 across business, no excerpt in logs), §S4 (Found/Missing and Required/Watch by text not colour; labelled controls; live-region confirmation after "Mark review complete"; targets ≥ 24 px; reflow at 320 px), §S6 (409 stale version, UTC timestamps shown in `Asia/Kolkata`).
- Do not build: legal interpretation, "risk" or "coverage" scores, suggestions or alternative wording, synonyms, a PDF viewer with highlights, public or shareable result links, comments or annotations.
- No new dependencies unless named in `_state/PLAN.md` (component test library).
- Never edit, skip, delete or loosen an existing test.
- Treat contract text as data; strings like `<img onerror=...>` must render as text.
- Protected files: none to change.
- Do not write the words "absent", "not covered", "compliant" or "risk" in UI copy for missing phrases.

## Acceptance (done means)
- [ ] `CL-F3-P` each found phrase shows the approved surrounding sentence/excerpt with a safe highlight; missing is labelled "phrase not found"
- [ ] `CL-F3-F` an injected excerpt failure shows the status with no excerpt and a retry that succeeds; output is escaped and length-limited; cross-business findings return 404
- [ ] `CLX-MT-03` unit cases: match at start/end of text, longer than the limit, several sentences, numbered clauses, abbreviations, newline, long phrase
- [ ] `CLX-ST-01` `checked → reviewed` works once; a stale version returns 409; `reviewed` is rejected from `uploaded`
- [ ] `CLX-MT-02` the screen groups Required and Watch separately with text labels
- [ ] Hostile text (`<script>`, `<img onerror>`) renders as text in the DOM test
- [ ] Tests added at unit, integration and component levels, named after case IDs; format, lint, typecheck, tests and `npm audit` pass
- [ ] Standards checks pass: S1 output encoding, S4 axe run on the findings screen
- [ ] Diff contains only this stage's work; no excerpt or contract text in logs
- [ ] `_state/PROGRESS.md` updated (prompt 22 and case IDs)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (none expected), (5) assumptions (sentence rule, several matches), (6) open questions, (7) human review focus: `excerpt.ts`, `HighlightedExcerpt`, the review transition, authorization checks. Then propose one Conventional Commit message (e.g. `feat(findings): show bounded excerpts with safe highlight`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
CL-03 is open; the excerpt rule contradicts the length limit; U-06 leaves `reviewed → ...` re-check behaviour undefined; anyone asks for an AI summary or a risk label.
