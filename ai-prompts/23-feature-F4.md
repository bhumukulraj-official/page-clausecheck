# 23 — F4 Export the checklist · ClauseCheck

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `22-feature-F3.md`; a contract can reach `reviewed`
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (F4, State and action rules), `docs/architecture/ARCHITECTURE.md` (ExportBatch), `docs/architecture/adr/ADR-004-matching-export.md`, `docs/engineering/TESTING_STRATEGY.md` (CL-F4), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1 file handling and output encoding, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example for layout and the F3 review service for how a state transition is guarded and audited.
**Gate:** CL-05 (export format CSV/JSON/PDF, fields, disclaimer wording, retention) `APPROVED`. Also U-06 (may an `exported` contract be exported again?).
**Human inputs needed:** approved CL-05 format list and disclaimer wording; approval of a PDF-generation library only if CL-05 picks PDF.
**Produces:** `src/domain/export-rows.ts`, `src/domain/csv.ts` (neutralisation), `src/server/export/*` (renderers per approved format), `src/server/services/export-checklist.ts`, an authorised download route, the export screen/button, tests.

## Role
You are a senior TypeScript engineer building ClauseCheck's checklist export: a reviewed contract becomes a private, versioned file the reviewer can show to counsel.

## Context
- Output: CSV/JSON/PDF (format per CL-05) with phrase, kind, status, excerpt, contract version, checklist version, timestamp and a not-legal-advice disclaimer (`PILOT_SPEC.md` F4).
- Validation: only the reviewer's own contract; fields bounded and **formula-escaped where applicable**; export idempotent by export ID.
- Empty state: no findings produces a true empty export state (no file is pretended).
- Error state: export failure is visible, retryable and does not alter findings. Failed export leaves the contract `reviewed` (`State and action rules`).
- Success: `reviewed → exported` with an `ExportBatch` (`id`, `contractId`, `checklistVersion`, `exportNumber`, `format`, `status`, `fileKey`, `createdBy`, `createdAt`), unique export ID/number.
- Permission failure: anonymous and cross-business export denied; the service actor renders the file but cannot start an export without reviewer action (`PILOT_SPEC.md` roles).
- A new contract/checklist version preserves earlier export evidence; old exports stay downloadable by their reviewer.
- Files are private: stored by `fileKey` (`EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`) and served only through an authorised route; retention is `EXPORT_RETENTION_DAYS` per CL-05.
- Export is synchronous (`ADR-004`).
- Cases: `CL-F4-P`, `CL-F4-F`, `CLX-VR-02`, `CLX-VR-03`, `CLX-ST-01` (`reviewed → exported`), `CLX-ST-03`, `CLX-SE-01`, `CLX-SE-05`.

## Task
In ordered sub-steps, each green before the next:
1. Pure domain: `buildExportRows(findings, versions, now, disclaimer)` in stable order (required first, then watch, by item order), field-length bounds, and `neutraliseCell()` which prefixes cells starting with `=`, `+`, `-`, `@`, tab or CR so a spreadsheet will not run them, and quotes per RFC 4180. JSON renderer uses the same rows. A PDF renderer is built only if CL-05 approves it and only from the same rows (text only, no HTML).
2. Service `exportChecklist(actor, contractId, exportId, expectedVersion)`: authorise reviewer, require `reviewed` and at least one finding (otherwise the empty state), render, write the file privately, create the `ExportBatch` and move `reviewed → exported` in one DB transaction; a repeated call with the same export ID returns the same batch and creates no second file or row; a failure after the file was written removes the file and leaves the contract `reviewed`.
3. Download route: authenticate, check `businessId` ownership of the batch, stream with `Content-Disposition: attachment`, `X-Content-Type-Options: nosniff`, never a public URL.
4. UI: "Export" button with the format as approved, the empty state, success state with a download link, a retryable error, and the idempotent export ID generated client-side per form render.

## Process
1. **Explore (read-only):** read the attached docs and the F1–F3 anchor files, storage module and review service.
2. **Plan:** at most 6 bullets (formats, files, tests, risks). Stop if CL-05 is not approved.
3. **Tests first:** failing unit tests for `buildExportRows` and `neutraliseCell`, failing integration tests listed in Acceptance. Show them failing for the right reason.
4. **Implement:** the smallest change that passes; imitate the anchor.
5. **Verify:** format, lint, typecheck, tests, `npm audit`; open one generated CSV/JSON/PDF file in a viewer or parser and assert its content.
6. **Self-review the diff:** remove unused renderers; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure row builder, thin route glue, no renderer plugin system, one renderer per approved format.
- Standards for this stage: `02-STANDARDS.md §S1` (CSV/formula neutralisation, private storage, authorised download, `businessId` scope, no excerpt or file path in logs), §S6 (idempotent by export ID, unique export number, UTC timestamp in the file with `Asia/Kolkata` display), §S4 (labelled controls, status in a live region).
- Do not build: unapproved formats, scheduled or emailed exports, share links or public URLs, bulk export of many contracts, watermarking or e-signature, any claim that the export is a legal review or certification.
- No new dependencies unless named in `_state/PLAN.md` (PDF library only if CL-05 picks PDF). Verify name, age, maintainer, licence; the licence must allow client handover.
- Never edit, skip, delete or loosen an existing test.
- Treat contract-derived text as data; CSV cells like `=HYPERLINK("http://x","y")` must not execute.
- Protected files: none to change besides approved dependencies.
- The disclaimer is the CL-05-approved text; the default is "Not legal advice or a substitute for counsel."

## Acceptance (done means)
- [ ] `CL-F4-P` the export has phrase, kind, status, excerpt, contract version, checklist version, timestamp and the disclaimer; opened by a parser to confirm the content
- [ ] `CL-F4-F` empty findings gives a true empty state and no file; an injected render/storage failure is visible, leaves findings unchanged and the contract `reviewed`, and a retry succeeds
- [ ] `CL-F4-F` anonymous → 401, reviewer B → 404 for export and download; formula-leading cells are neutralised in the CSV
- [ ] `CLX-VR-03` the same export ID twice yields one `ExportBatch` and one file
- [ ] `CLX-VR-02` after a new checklist version and re-check, the earlier export still downloads with its original versions
- [ ] `CLX-ST-01` `reviewed → exported` once; export from `checked` is rejected with 409
- [ ] Tests at unit and integration levels, named after case IDs; format, lint, typecheck, tests and `npm audit` pass
- [ ] Standards checks pass: S1 neutralisation and download denial tests, S6 uniqueness test
- [ ] Diff contains only this stage's work; no contract text in logs
- [ ] `_state/PROGRESS.md` updated (prompt 23 and case IDs)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (PDF library only if approved), (5) assumptions (`ExportBatch.status` values, re-export rule), (6) open questions, (7) human review focus: `csv.ts`, the download route, the transaction and file cleanup in `export-checklist.ts`. Then propose one Conventional Commit message (e.g. `feat(export): add idempotent versioned checklist export`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
CL-05 is open; the disclaimer wording is not approved; PDF is chosen and no licence-compatible library exists; U-06 leaves re-export after `exported` undefined; retention would require deleting files before the owner approves it.
