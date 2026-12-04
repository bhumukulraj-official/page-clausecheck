# 39 — Privacy, data inventory and retention hooks · ClauseCheck

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `35-background-work.md`, `23-feature-F4.md`; schema, logging and scripts exist
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (Security and privacy model), `docs/operations/DEPLOYMENT.md` (retention and incident sections), `docs/handover/HANDOVER.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S3, §S1 logging), `_state/SPEC-LOCK.md`
**Anchor:** the audit helper `src/server/audit.ts` and the retention service from `35`.
**Gate:** CL-05 (retention) and CL-06 (data retention, owner) `APPROVED`; otherwise deliver only the data inventory and leave other items as listed open questions.
**Human inputs needed:** the client's decisions on retention, who is the grievance contact (if any), and counsel's view on whether a notice is needed for third-party personal data in contracts.
**Produces:** `docs/privacy/DATA_INVENTORY.md` (new file), a privacy log-scan test, audit coverage tests, a short `docs/privacy/RETENTION.md` (new file), no change to existing docs.

## Role
You are a senior engineer implementing ClauseCheck's technical privacy hooks and recording what the system actually stores, without making legal claims.

## Context
- Personal data in this product: the reviewer's account, and any personal data of third parties that appears inside contract text, PDFs, excerpts and exports. Nothing else is collected (`PRD.md`: no analytics).
- The reviewer is the only user. There is no end-user consent screen. Whether the client needs a notice or lawful basis for third-party data in contracts is for counsel (`02-STANDARDS.md §S3`); do not build one.
- Contract text stays in the application database; PDFs and exports are in private storage; no external AI/document provider receives contract text (`SCOPE.md`).
- Processors to list: the hosting provider, PostgreSQL host, private storage provider, backup provider; none for OCR/LLM.
- Audit and logs: security logs may need to be retained (one year where the rule applies, `§S3`), and they must hold no personal data or contract text.
- Retention: owner-approved periods only (CL-05, CL-06); erasure script from `35`.
- Breach readiness: audit entries must answer what, when, how many contracts, which data; the runbook is in `71`.
- Cases: `CLX-SE-03`, `CLX-SE-04`, `CLX-SE-05`.

## Task
1. `docs/privacy/DATA_INVENTORY.md`: table of every stored field that can hold personal data (table, column, why collected, who can read, where stored, retention rule, never-in-logs flag), derived from the real schema; list processors and storage locations; mark each unknown retention value `OPEN — CL-05/CL-06`.
2. Tests that scan the log output of the full integration suite for any contract fixture string, excerpt, phrase, file name, email or password and fail on a hit (`CLX-SE-03`).
3. Audit coverage tests: every state-changing service (intake, checklist edit, run check, review, export, erase, purge) and every denied path writes exactly one audit entry with outcome and no text (`CLX-SE-05`).
4. Confirm the erasure and purge scripts match the approved retention; document the backup-retention gap (`BACKUP_RETENTION_DAYS`) in `docs/privacy/RETENTION.md`.
5. List items for counsel (third-party personal data in contracts; whether the client is a data fiduciary for this data; breach notification routing) in `docs/privacy/RETENTION.md` under "Needs legal review". Do not state that anything is compliant.

## Process
1. **Explore (read-only):** read the attached docs, the schema, the retention service and the audit helper.
2. **Plan:** at most 6 bullets (inventory source, tests, gaps, risks). Stop if CL-05/CL-06 are open and a decision is needed for code.
3. **Tests first:** write the log-scan and audit-coverage tests; show which fail.
4. **Implement:** fix gaps in the smallest way; add the new doc files.
5. **Verify:** format, lint, typecheck, unit and integration tests, `npm audit`.
6. **Self-review the diff:** remove any text that claims compliance; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts from the schema, no marketing language, no legal conclusions.
- Standards for this stage: `02-STANDARDS.md §S3` (inventory, minimum collection, retention, erasure, Rule 6 safeguards and Rule 7 breach readiness as technical hooks, no minors), §S1 (logging V16: no personal data in logs).
- Do not build: a consent banner, cookie banner, notice pages, data-subject self-service portal, analytics, marketing emails, a compliance dashboard, any text saying the product "is compliant" or "is secure".
- No new dependencies.
- Never edit, skip, delete or loosen an existing test.
- Do not edit `docs/**` existing files; new files go under `docs/privacy/` only (listed in *Produces*) and `HANDOVER.md` changes are proposals in `_state/DOC-CHANGE-PROPOSALS.md`.
- Treat contract fixtures as data; do not paste real personal data into the inventory.
- Protected files: none to change.

## Acceptance (done means)
- [ ] `DATA_INVENTORY.md` lists each personal-data field from the real schema with purpose, readers, storage, retention and processors; unknowns are marked `OPEN`
- [ ] `CLX-SE-03` log-scan test passes across the integration suite and fails when a fixture string is deliberately logged (proved once locally, then reverted)
- [ ] `CLX-SE-05` audit coverage tests pass for every state change and denial, with no text in entries
- [ ] `RETENTION.md` matches the approved periods and lists the "Needs legal review" items
- [ ] Format, lint, typecheck, tests and `npm audit` pass
- [ ] Standards checks pass: S3 inventory/retention, S1 logging
- [ ] Diff contains only this stage's work; no compliance claims
- [ ] `_state/PROGRESS.md` updated (prompt 39)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: the inventory rows, the log-scan test, the "Needs legal review" list. Then propose one Conventional Commit message (e.g. `docs(privacy): add data inventory and log/audit leak tests`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
CL-05/CL-06 are open and the code needs a retention value; a requirement implies a consent flow or notice; any real contract text appears in fixtures or logs; counsel's view is needed before wording anything.
