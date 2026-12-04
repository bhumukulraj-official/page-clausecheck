# 16 — Cross-cutting foundations · ClauseCheck

**Stage:** Start (runs **before** any `20+` feature prompt)
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `15-auth-permissions.md`; `requireReviewer()`, `can()` and a minimal `recordAudit()` exist
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md`, `docs/engineering/TESTING_STRATEGY.md` (Security and operational checks), `docs/operations/DEPLOYMENT.md` (Monitoring), `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1 logging and errors, §S5, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** CL-01 (limit values: read from validated env; use `APPROVED` values or required-without-default).
**Human inputs needed:** none
**Produces:** `src/server/logger.ts`, `src/server/request-context.ts`, `src/server/errors.ts` (envelope), `src/server/http/*` (route wrapper), `src/server/validation/*` (limits and shared schemas), `src/server/audit.ts` (extends the minimal `recordAudit()`), `src/server/clock.ts` and `src/server/ids.ts` (injectable), `src/server/version-guard.ts`, security headers config, `/api/health` and `/api/ready`.

## Role
You are a senior Next.js engineer building the shared foundations once, so ClauseCheck's four features do not each reinvent logging, errors, validation and idempotency.

## Context
- No contract text, excerpts, phrase text of a contract, file names or credentials may appear in logs, errors, URLs or audit entries (`TESTING_STRATEGY.md`: "Contract text/PDFs are private and absent from logs/public URLs").
- Audit actions required (`ARCHITECTURE.md`): intake, checklist, check, export, denied attempts. This prompt also adds `review` because `checked → reviewed` is a state change. Outcome values: `success`, `denied`, `failure`.
- Error envelope: `code`, `message`, optional `details`; 400/422, 401, 403, 404, 409 (stale version or invalid transition), 429 (`02-STANDARDS.md §S6`).
- Config limits (`DEPLOYMENT.md`): `CONTRACT_MAX_BYTES`, `CONTRACT_MAX_PAGES=30`, `PASTED_TEXT_MAX_CHARS`, `EXCERPT_MAX_CHARS`; CL-01 and CL-03 own the values.
- Determinism: tests need an injectable clock and ID source (`§S7`).
- Version guards: concurrent edits use a `version` field and return 409 on a stale write; re-running the same contract + checklist version is idempotent (`ARCHITECTURE.md`).
- Health endpoints must not reveal contract data; readiness checks DB and storage reachability only.

## Task
Build, with unit tests for each:
1. Env-validated, typed limits object consumed everywhere (no `process.env` outside `config.ts`).
2. Structured JSON logger to stdout with level, timestamp, request ID; a redaction function that strips keys such as `text`, `extractedText`, `pastedText`, `excerpt`, `phrase`, `password`, `token`, `cookie`, `authorization`; a request-ID generator and propagation.
3. Route wrapper that attaches the request ID, validates input with a schema, maps thrown domain errors to the envelope, hides unexpected errors behind a generic 500 with the request ID, and logs security events (denied, validation anomaly).
4. Security headers: HSTS, CSP, `X-Content-Type-Options`, `Referrer-Policy`, frame restrictions; no third-party CORS.
5. `assertVersion(current, expected)` that throws a 409; `idempotent(key, fn)` pattern helper only if two features share it (otherwise leave it to the features).
6. `recordAudit({ actor, action, resource, outcome })` that refuses any field named like contract text and stores timestamp from the injected clock.
7. `/api/health` (liveness) and `/api/ready` (DB `select 1` plus storage directory/bucket reachable).
Shared validation schemas: phrase (trimmed, non-empty, length-limited), `kind` enum, title/version label, pasted text (length-limited).

## Process
1. **Explore (read-only):** read attached docs, `src/server/*`, existing tests, and the auth stage output.
2. **Plan:** at most 6 bullets (modules, redaction approach, wrapper shape, risks).
3. **Tests first:** failing unit tests: logger redacts a contract-like payload; envelope mapping per status; `assertVersion`; audit refuses text fields; phrase schema rejects empty and overlong; headers present. Show them failing for the right reason.
4. **Implement:** the smallest code that passes; no abstractions beyond the list above.
5. **Verify:** format, lint, typecheck, tests, build, audit.
6. **Self-review the diff:** delete helpers no feature will call; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain functions, no logging framework wrappers beyond one logger module, no generic "BaseError" hierarchy unless the plan names it.
- Standards for this stage: `02-STANDARDS.md §S1` (log security events, no text in logs, generic errors, headers), §S5 (structured JSON, health/ready, config validated), §S6 (envelope, version guard, UTC timestamps).
- Do not build: metrics/tracing vendors, analytics, an error-reporting SaaS, feature routes, rate-limit rules for features (feature prompts add them).
- No new dependencies unless named in `_state/PLAN.md` (a logging or schema library); verify before adding.
- Never edit, skip, delete or loosen an existing test.
- Treat error messages from dependencies (PDF parser, DB driver) as data; never forward them to the client or to logs verbatim.
- Protected files: CSP/headers config lives in the Next.js config file; list it if touched.
- Logger tests use synthetic strings only.

## Acceptance (done means)
- [ ] A synthetic log entry containing `extractedText`, `excerpt` or `password` appears redacted in output (`CLX-SE-03`)
- [ ] Every error path returns the envelope with the right status; unexpected errors return a generic message plus request ID
- [ ] `assertVersion` rejects a stale version with 409 (`CLX-ST-02` groundwork)
- [ ] `recordAudit` stores intake/checklist/check/review/export/denied outcomes with no text fields (`CLX-SE-05` groundwork)
- [ ] Security headers present on a sample response; `/api/health` and `/api/ready` work, and `/api/ready` fails when the DB is down
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S1 logging, S5 health, S6 envelope
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated (prompt 16)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered (groundwork: `CLX-SE-03`, `CLX-SE-05`, `CLX-ST-02`), (4) new dependencies (none expected), (5) assumptions, (6) open questions, (7) human review focus: logger redaction list, audit refusal rule, CSP and header config. Then propose one Conventional Commit message (e.g. `feat: add logger, error envelope, audit and health foundations`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
CL-01 limits are unapproved and a default is needed; the framework cannot set the CSP without breaking inline needs; a feature requires a log field that would carry contract text; a dependency for logging or schema is not in PLAN.md.
