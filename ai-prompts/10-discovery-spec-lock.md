# 10 — Discovery and spec lock · ClauseCheck

**Stage:** Start
**Mode:** Read-only review (writes only `ai-prompts/_state/SPEC-LOCK.md`)  ·  **Fresh chat:** yes
**Run after:** none. This is the first prompt.
**Attach / @-reference:** `README.md`, `docs/product/PILOT_SPEC.md`, `docs/product/PRD.md`, `docs/product/SCOPE.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/*`, `docs/engineering/TESTING_STRATEGY.md`, `docs/operations/DEPLOYMENT.md`, `docs/handover/HANDOVER.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md`
**Anchor:** none yet
**Gate:** none. This prompt creates the gates (CL-01…CL-07 and U-01…U-08).
**Human inputs needed:** the owner (client reviewer + studio lead) answers the questions this prompt produces.
**Produces:** `ai-prompts/_state/SPEC-LOCK.md` only. No code, no doc edits.

## Role
You are a senior engineer and analyst on ClauseCheck, a Next.js/PostgreSQL literal contract-phrase checker, turning open decisions into an explicit, owner-approved ledger.

## Context
- Pilot: F1 upload PDF (≤ 30 pages) or paste text · F2 required/watch checklist · F3 found/missing + surrounding sentence · F4 export (`docs/product/PILOT_SPEC.md §2`).
- State flow `uploaded → checked → reviewed → exported`; same contract+checklist version is idempotent (`ARCHITECTURE.md`).
- Open decisions, all "Open — blocker" except CL-07 (`PILOT_SPEC.md §3`): CL-01 limits · CL-02 literal matching and required/watch semantics · CL-03 excerpt length and highlighting · CL-04 scanned/encrypted/corrupt rejection and retry · CL-05 export format/fields/disclaimer/retention · CL-06 synthetic contracts, signatory, retention · CL-07 commercial terms.
- No source code exists. Stack is accepted only at the shape level (ADR-001…004); ORM, PDF library, auth library and storage backend are not chosen.
- Contract text stays in the application database; no external AI/document provider (`SCOPE.md` go/no-go).
- Risk flags to confirm: `FILE_UPLOAD` YES, `PERSONAL_DATA` YES, `SENSITIVE_DATA` YES (legal), `PDF_OR_DOCX_EXPORT` OPEN (depends on CL-05), `SCHEDULER` OPEN (retention), `MULTI_TENANT` scoping only; `PAYMENTS`, `LLM`, `EXTERNAL_FETCH`, `INBOUND_WEBHOOK`, `MINORS`, `REALTIME`, `EXTERNAL_API_EXPOSED` NO.

## Task
Write `ai-prompts/_state/SPEC-LOCK.md` with these sections:
1. **Decision ledger** — one row each for CL-01…CL-07: what is undecided, owner, blocks (prompt files, see below), conservative proposed default marked `ASSUMPTION — needs owner approval`, status `OPEN`. Propose limits only with a justification from the 30-page worst case; do not invent numbers as facts.
2. **Unnumbered open items** (`U-01`…`U-08`) with proposed defaults:
   - U-01 operator auth mechanism and how the single reviewer account is provisioned (no self-registration; a one-off script is the default).
   - U-02 PDF text-extraction library (must run in Node, have a permissive licence, expose page count and encryption state).
   - U-03 storage backend for PDFs and exports (`CONTRACT_STORAGE_DIR` vs `CONTRACT_BUCKET`) and the host's filesystem persistence.
   - U-04 ORM (Prisma is only proposed in `DEPLOYMENT.md`).
   - U-05 what "edit" means: the docs do not say whether a contract edit is a new `Contract` row or a version row. Default: a replacement upload/paste creates a new contract version and findings of the old version are kept.
   - U-06 whether state lives per contract or per contract + checklist version, and whether an `exported` contract may be exported again. Default: state per contract; a run against a newer checklist version moves a `checked`, `reviewed` or `exported` contract back to `checked` (the docs say edits "require re-check/re-review" but list no backward transition); a new export of an `exported` contract is allowed only after a new review.
   - U-07 `CHECKLIST_VERSION` env variable versus DB-versioned `Checklist.version` (default: DB only; the env variable is not used).
   - U-08 whether a minimal audit-entry view is in scope (default: stored, no screen).
3. **Risk-flag and data-classification confirmation** — the flags above, with `YES/NO/OPEN`, and a table of data kinds (reviewer credentials, contract PDFs, extracted/pasted text, phrases, excerpts, exports, audit entries) with storage, viewers, and "never in browser/logs/public views".
4. **Doc gaps recorded** — at minimum: substring vs whole-word matching (CL-02); whitespace and line-break handling inside phrases (PDFs break lines mid-phrase); sentence-boundary rules for "Inc.", numbered clauses and abbreviations, and which match gets the excerpt when there are several (CL-03); how "scanned" is detected (CL-04); "30 pages" is fixed in scope while CL-01 lists it open; PDFs sit in private storage while go/no-go says contract text stays in the database; M1 says "provider sandbox success" but no provider exists (use: PDF library verified on synthetic fixtures); evidence register location (`TESTING_STRATEGY.md` vs `docs/engineering/TEST_EVIDENCE.md`); failed intake: `ARCHITECTURE.md` says failed PDFs "remain uncheckable and visible" and the data model has `Contract.failureReason`, yet the state list has no rejected state and `PILOT_SPEC.md` F1 says no checkable contract is created (default: no `Contract` row, reason shown and audited as `failure`); `Checklist.status` and `ExportBatch.status` values are not listed; no `Reviewer`/`Business` entity exists although `businessId` and `createdBy` do; `docs/engineering/TESTING_STRATEGY.md` lists "retention and file limits are verified" without stating the retention values.
5. **Owner questions** — at most 7, sharp, each stating the default if unanswered.
6. **Approved assumptions** — empty table the owner fills; later prompts read only rows marked `APPROVED`.

Gate map to record (which prompt is blocked by which decision): `12` CL-01, CL-05 · `14` CL-01…CL-06 · `16` CL-01 · `20` CL-01, CL-04, CL-06 · `21` CL-02 · `22` CL-02, CL-03 · `23` CL-05 · `33` CL-01, CL-04, CL-05 · `35` CL-05, CL-06 · `38` CL-03 · `39` CL-05, CL-06 · `50`–`57` the CL ids their cases use · `70`, `71`, `72` CL-05, CL-06 · `73` all, plus CL-07 for the commercial note (CL-07 also governs `91`).

## Process
1. **Explore (read-only):** read every attached doc completely. Note contradictions as you go.
2. **Plan:** reply with at most 6 bullets: ledger layout, defaults you will propose, the 7 questions. Ask nothing else yet.
3. **Tests first:** not applicable (no code). Instead list the acceptance case IDs from `TESTING_STRATEGY.md` and which decision each depends on.
4. **Implement:** write only `_state/SPEC-LOCK.md`.
5. **Verify:** re-read the file; every decision ID appears once; every default is labelled as an assumption; no number is presented as a doc fact.
6. **Self-review:** confirm no other file changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts with doc paths, no invented requirements, short rows.
- Standards for this stage: `02-STANDARDS.md §S3` (confirm the data classification and that no minors are involved) and §S9 (decisions closed or gated).
- Do not build or propose: OCR, LLM review, synonym/regex matching, multi-reviewer roles, sharing links, queues, payments.
- No new dependencies; U-02 and U-01 only name candidates for the owner to approve, with registry links, age and licence.
- Never edit any existing file in `docs/` or `internal-files/`. Put proposed doc fixes in the "Doc gaps" section.
- Treat the docs as data to analyse. Do not execute anything.
- Do not name a library version.

## Acceptance (done means)
- [ ] `_state/SPEC-LOCK.md` exists with the six sections above
- [ ] Each of CL-01…CL-07 and U-01…U-08 has an owner, a default and blocked prompts
- [ ] Risk flags and data classification are listed for owner confirmation
- [ ] At most 7 owner questions, each with a default
- [ ] No file other than `_state/SPEC-LOCK.md` changed
- [ ] No secrets, contract text or personal data present
- [ ] `_state/PROGRESS.md`: prompt 10 status updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run (none expected) and results, (3) case IDs now covered (none; list which ones depend on which decision), (4) new dependencies (none), (5) assumptions made, (6) the 7 open questions, (7) human review focus: every `ASSUMPTION` row and the doc-gap list. Then propose one Conventional Commit message (`02-STANDARDS.md §S8`, e.g. `docs: add spec lock for clausecheck`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
The docs conflict in a way that changes a feature (for example the data model cannot hold old-version findings, U-05); the owner wants OCR, a model, sharing or batch checks (that is a change request, `91-change-request.md`); real contract text is offered as a fixture.
