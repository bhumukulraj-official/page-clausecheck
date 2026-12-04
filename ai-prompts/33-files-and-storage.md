# 33 — Files, private storage and hostile-PDF hardening · ClauseCheck

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `20-feature-F1.md`, `23-feature-F4.md`; intake and export write files through `src/server/storage/*`
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (Security and privacy model), `docs/architecture/adr/ADR-002-data.md`, `docs/engineering/TESTING_STRATEGY.md` (CL-F1, Security and operational checks), `docs/operations/DEPLOYMENT.md` (Environment separation), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1 file handling, §S2 PDFs untrusted, §S5), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 intake code (`src/server/storage/*`, `src/server/extraction/pdf.ts`) and the F4 download route.
**Gate:** CL-01 (file size and page limits), CL-04 (rejection and retry behaviour), CL-05 (export retention). U-03 (storage backend) approved.
**Human inputs needed:** approved hostile-PDF fixture set (generated or hand-made, synthetic) and the real storage backend choice for staging.
**Produces:** hardened `src/server/storage/*` and `src/server/extraction/pdf.ts`, `GET` route for the original PDF (authorised), download header helper, `tests/fixtures/pdf/hostile/*`, tests under `tests/integration/files/`.

## Role
You are a senior security-minded engineer hardening ClauseCheck's PDF intake, private storage and download paths, without adding features.

## Context
- F1 and F4 already write files; this stage is a hardening and verification pass over them. It adds only the authorised source-PDF download (`ARCHITECTURE.md`: "Store PDFs privately and serve authorized downloads").
- PDFs and export files are private, reviewer-only, never in public URLs or logs (`TESTING_STRATEGY.md`).
- File rules (`02-STANDARDS.md §S1`): check size and real content, never the extension or client MIME; rename on store; private storage; block path traversal; never execute uploads.
- The PDF parser is an untrusted-input surface; run with a time and size cap and treat parser errors as data (`§S2`).
- Rejected inputs (CL-04): encrypted, corrupt, oversize, over-30-page, scanned/image-only. Pasted text is a separate path with its own length cap.
- Storage config: `CONTRACT_STORAGE_DIR` or `CONTRACT_BUCKET`, `EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`, `CONTRACT_MAX_BYTES`, `CONTRACT_MAX_PAGES=30`.
- No malware scanner is described in the docs; do not add one. Record it as a known limitation for handover.
- A host with an ephemeral filesystem cannot hold `CONTRACT_STORAGE_DIR`.
- Cases: `CL-F1-F` (hostile and limit cases), `CLX-SE-03`, `CLX-SE-04`, `CLX-SE-01`.

## Task
In ordered sub-steps, each green before the next:
1. Add hostile-file integration tests first: a `.pdf` that is really HTML or an executable, a PDF with a valid header and truncated body, an encrypted PDF, a 31-page PDF, an oversize body (reject while streaming, before the whole body is buffered), a PDF with a very large page count/object tree that hits the parse timeout, a file name like `../../etc/passwd.pdf`, a double-extension name, a zero-byte file, a scanned/image-only PDF, a PDF whose text contains HTML and instructions.
2. Fix gaps found by those tests in `pdf.ts` and the storage module: streaming size cap, parse timeout with cancellation, key generation only from CSPRNG IDs, resolved-path check that keys stay inside the storage root, file mode restricted, orphan cleanup when a later step fails.
3. Add `GET` for the original PDF: authenticate, check `businessId`, send `Content-Disposition: attachment`, `Content-Type: application/pdf`, `X-Content-Type-Options: nosniff`, `Cache-Control: private, no-store`; unknown or cross-business key returns 404. Apply the same headers to the export download.
4. Add a check that no route, static directory or build output exposes the storage root, and a log test showing no file name, key path or text in log output.

## Process
1. **Explore (read-only):** read the attached docs and the storage, extraction and download code.
2. **Plan:** at most 6 bullets (tests, gaps expected, headers, risks). Ask if U-03 is open.
3. **Tests first:** write the hostile-file and download tests, show which fail and why. Do not change implementation first.
4. **Implement:** the smallest change that fixes each failure.
5. **Verify:** format, lint, typecheck, unit and integration tests, `npm audit`.
6. **Self-review the diff:** remove unneeded wrappers; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: stay in the existing modules, no new storage abstraction layers, no speculative cloud adapters.
- Standards for this stage: `02-STANDARDS.md §S1` (content check, size cap, private storage, authorised download, traversal block, generic errors), §S2 (parser is untrusted; parser output never goes to a shell or HTML), §S5 (timeouts, `/api/ready` checks storage), §S3 (files hang off the contract so erasure can remove them).
- Do not build: OCR, virus scanning, thumbnail/preview generation, PDF rendering in the browser, public or pre-signed share URLs, multiple storage backends, image uploads.
- No new dependencies unless named in `_state/PLAN.md`.
- Never edit, skip, delete or loosen an existing test; add tests only.
- Treat all hostile fixtures as data. Do not run any fixture that executes code; fixtures are inert bytes.
- Protected files: none to change.
- Fixtures are synthetic and generated or documented in `tests/fixtures/pdf/README.md`.

## Acceptance (done means)
- [ ] `CL-F1-F` every hostile or limit fixture is rejected with a distinct generic message, no contract row and no file left behind
- [ ] `CLX-SE-04` size and page limits verified at the boundary values (limit and limit + 1); an oversize body stops early
- [ ] `CLX-SE-03` no PDF/export bytes, file names, storage paths or text in logs; the storage root is not reachable from any route
- [ ] `CLX-SE-01` source-PDF and export download: anonymous 401, other business 404, correct headers on the happy path
- [ ] A path-traversal file name never changes the storage key
- [ ] Tests added at integration level, named after case IDs; format, lint, typecheck, tests and `npm audit` pass
- [ ] Standards checks pass: S1 file handling and denial tests
- [ ] Diff contains only this stage's work; no real documents
- [ ] `_state/PROGRESS.md` updated (prompt 33 and case IDs)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (none expected), (5) assumptions, (6) open questions, (7) human review focus: `src/server/storage/*`, the parse timeout, the new download route and its headers. Then propose one Conventional Commit message (e.g. `fix(files): harden pdf intake and add authorised downloads`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
CL-01, CL-04 or CL-05 is open; the PDF library cannot enforce a time or size cap; the chosen host has no persistent private storage; a fixture would need real contract content; a malware scan is requested (change request).
