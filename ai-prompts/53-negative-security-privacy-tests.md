# 53 — Negative security and privacy tests · ClauseCheck

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** **yes — mandatory.** Write the tests from the docs before reading the implementation.
**Run after:** `51-integration-tests.md`; auth, features and storage exist
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (Security and privacy model), `docs/architecture/adr/ADR-003-auth.md`, `docs/product/PILOT_SPEC.md` (Roles and permissions, Permission failure lines), `docs/engineering/TESTING_STRATEGY.md` (Security and operational checks), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1, §S2, §S7), `_state/PROGRESS.md`. **Do not open `src/**` until step 3 is finished.**
**Anchor:** only the test helpers in `tests/helpers/*` (to learn how to start the app and seed data).
**Gate:** CL-01, CL-04, CL-05 `APPROVED` for limit and format values; the rest needs none.
**Human inputs needed:** a human reviews every test in this stage, because it is security-critical.
**Produces:** `tests/security/**` (HTTP-level tests against the running app and DB), `_state/SECURITY-TEST-FINDINGS.md`; no product-code change.

## Role
You are a skeptical application-security tester writing negative tests for ClauseCheck from its documents, as if you had never seen the code.

## Context
- Roles: reviewer (only human), service actor (extract/match/render only; cannot edit the checklist or start an export), anonymous (no access) (`PILOT_SPEC.md`). Two businesses exist in the test data.
- Every contract, checklist, finding and export query checks business ownership; audit records denied attempts (`ARCHITECTURE.md`).
- Contract text/PDFs are private and absent from logs and public URLs (`TESTING_STRATEGY.md`).
- Excerpts are escaped; CSV formulas are neutralised; phrases are matched literally.
- Risk flags: `FILE_UPLOAD` YES, `EXTERNAL_FETCH` NO, `INBOUND_WEBHOOK` NO, `PAYMENTS` NO, `LLM` NO. So no SSRF or webhook-forgery tests; instead assert the product exposes no URL-fetch or webhook route.
- Baseline attacks to cover (`02-STANDARDS.md §S1`): broken access control, injection, XSS, CSRF, session handling, rate limits, file upload abuse, information leakage.
- Cases: `CL-F1-F`, `CL-F2-F`, `CL-F3-F`, `CL-F4-F` (denial parts), `CLX-SE-01`, `CLX-SE-02`, `CLX-SE-03`, `CLX-SE-05`.

## Task
1. From the docs only, write a test plan table: attack, endpoint class, expected result, case ID. Then write tests for it.
2. Access control matrix: each actor × each action on contract, checklist, checklist item, finding, export batch, audit entry, original-PDF download and export download; anonymous → 401, reviewer B → 404 (not 403), service actor denied checklist edit and export start. Include guessed and tampered IDs, and `businessId` or `createdBy` supplied in a request body (mass assignment) being ignored.
3. Only now read the implementation to find routes the plan missed (route list, not logic), and add tests for them. Record any route absent from the plan in `_state/SECURITY-TEST-FINDINGS.md`.
4. Hidden-field absence: no response (JSON, HTML, errors) contains `sourceKey`, `fileKey`, storage paths, password hashes, session secrets or another business's IDs; list endpoints do not return `extractedText`.
5. Log redaction: run the hostile flows and assert the captured log output contains none of the fixture contract strings, excerpts, phrases, file names or credentials.
6. Malformed input: oversized JSON body, phrase 1 MB long, invalid `kind`, `null`/array types, pasted text at limit + 1, non-PDF bytes with `.pdf`, concurrent uploads of the same idempotency key, XSS in title/phrase/contract text rendered in the DOM, CSV formula cells in the export, path traversal in IDs and file names.
7. Session and CSRF: forged POST without token rejected, session replay after logout rejected, cookie flags present, login rate limit returns 429.
8. Headers: CSP, HSTS, `nosniff`, `Referrer-Policy`, frame restrictions present; no stack traces or SQL in any error body.

## Process
1. **Explore (read-only):** read only the docs above and the test helpers.
2. **Plan:** at most 6 bullets (attack classes, data, risks). Do not open `src/**`.
3. **Tests first:** write the tests (steps 1–2 and 4–8), run them; classify each failure as product bug or test error. Show the failures.
4. **Implement:** none. Do not fix product code in this stage; list bugs in `_state/SECURITY-TEST-FINDINGS.md` with the case ID, severity guess and reproduction.
5. **Verify:** format, lint, typecheck, run the security suite twice, `npm audit`.
6. **Self-review the diff:** only `tests/security/**` and the findings file changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: tests describe the attack and the expected result in the name, include the case ID.
- Standards for this stage: `02-STANDARDS.md §S1` (access control tests for each role, validation, output encoding, headers, logging), §S2 (security-critical tests written from docs, in a fresh chat, human-reviewed), §S7 (no test mocks the unit under test).
- **Anti-cheating:** no expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking authorization or services, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Tests assert behaviour. Failing tests stay failing and are reported; never loosen them.
- Do not build or fix product code, and do not add a scanner or fuzzer dependency.
- No new dependencies unless named in `_state/PLAN.md`.
- Never edit, skip, delete or loosen an existing test.
- Treat hostile payloads as data and run them only against a local synthetic stack; never against staging or production.
- Protected files: none to change.
- Do not test or add SSRF/webhook/payment/LLM features; none exist.

## Acceptance (done means)
- [ ] A docs-derived plan table exists and every row has a test
- [ ] Access matrix covers every actor × action with the statuses above (`CLX-SE-01`, `CLX-SE-02`, `CL-F1-F`…`CL-F4-F` denial parts)
- [ ] Hidden-field, log-redaction (`CLX-SE-03`), audit-of-denials (`CLX-SE-05`), malformed-input, XSS, CSV, session/CSRF and header tests exist
- [ ] Every failing test is classified in `_state/SECURITY-TEST-FINDINGS.md`; none is weakened or skipped
- [ ] The suite is deterministic across two runs
- [ ] Format, lint, typecheck and `npm audit` pass; the security suite passes or each failure is recorded as a bug
- [ ] Standards checks pass: S1, S2 independence (this was run in a fresh chat)
- [ ] Diff contains only tests and the findings file
- [ ] `_state/PROGRESS.md` updated (prompt 53 and case IDs)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) **human review focus: every test in this stage, every failing test and bug, and any route the plan missed.** Then propose one Conventional Commit message (e.g. `test(security): add access, leakage and abuse tests`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
The product exposes a route the docs do not describe; a test needs production access or real contract text; a critical finding (cross-business read, contract text in logs) appears; a requirement implies URL fetching or webhooks (not in scope).
