# 35 — Retention and cleanup scripts (no worker) · ClauseCheck

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `23-feature-F4.md`, `33-files-and-storage.md`; all entities and file storage exist
**Attach / @-reference:** `docs/architecture/adr/ADR-004-matching-export.md`, `docs/operations/DEPLOYMENT.md` (Backups, retention and recovery ownership; Environment separation), `docs/architecture/ARCHITECTURE.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S3 retention and rights, §S5 admin tasks), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 service layer for transactions and audit; `scripts/create-reviewer.ts` from `15` for the script style.
**Gate:** CL-05 (export retention) and CL-06 (contract data retention, owner and acceptance) `APPROVED`. If retention is not approved, build nothing here and record "deferred" in SPEC-LOCK.
**Human inputs needed:** the approved retention periods and who runs the scripts and how often; approval of the erasure script as in scope.
**Produces:** `scripts/purge-expired-exports.ts`, `scripts/erase-contract.ts`, their service functions in `src/server/services/retention.ts`, tests. Runbook text is written later in `72-handover-docs.md`, not here.

## Role
You are a senior engineer implementing ClauseCheck's retention and erasure as one-off, auditable scripts, because the docs forbid a hidden admin endpoint and describe no queue or scheduler.

## Context
- `ADR-004`: synchronous behaviour, no queue or model pipeline. There is no worker process, so no scheduler is built; retention runs as scripts the client technical contact triggers (cron or manual) (`DEPLOYMENT.md` assigns retention to the reviewer/owner and backups to the client technical contact).
- Config: `EXPORT_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`. Contract/checklist/export retention and deletion require written agreement (`DEPLOYMENT.md`); never invent a period.
- Baseline wants erasure and retention hooks (`02-STANDARDS.md §S3`); the docs list no erase feature. Treat the erasure script as an owner-approved addition and say so in the report.
- Retention affects evidence: an export may be an audit record; deleting it must be an explicit approved rule (`ADR-002`: "old exports remain auditable").
- An erased contract's PDF, extracted text, findings, export batches and files are removed; a redacted `AuditEntry` (no text) records the erasure with actor, action `erase`, resource ID and outcome.
- Backups are not purged by these scripts; document backup retention separately (`DEPLOYMENT.md`: seven daily copies proposed).
- Cases: `CLX-SE-04` (retention verified), `CLX-SE-05` (audit of erase/purge), `CLX-SE-03`.

## Task
In ordered sub-steps:
1. `retention.ts` functions: `findExpiredExports(now, days)`, `purgeExpiredExports(now, days, { dryRun })`, `eraseContract(contractId, businessId, { dryRun })`; clock injected; every function returns counts, never contract text.
2. Scripts with `--dry-run` as the default and an explicit `--apply` flag; they require `businessId` for erasure; refuse to run when `APP_ORIGIN` looks like production unless `--i-know-this-is-production` is passed; log IDs and counts only.
3. Delete order: files first, then DB rows in one transaction; if a file is already missing, continue and record it; never delete rows when file deletion failed for a reason other than "not found".
4. Audit entries `purge`/`erase` with outcome.

## Process
1. **Explore (read-only):** read the attached docs, schema, storage module and the audit helper.
2. **Plan:** at most 6 bullets (script flags, delete order, tests, risks). Stop if CL-05/CL-06 are not approved.
3. **Tests first:** failing integration tests with a real DB and a temp storage dir: expired exports purged, unexpired kept, dry run changes nothing, erasure removes every derived row and file for one contract and none of another, cross-business erase does nothing, audit entries hold no text.
4. **Implement:** the smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, `npm audit`.
6. **Self-review the diff:** remove any scheduler or loop; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: scripts import services; no business logic in the script file.
- Standards for this stage: `02-STANDARDS.md §S3` (retention schedule from the owner, erasure with redacted audit, security logs keep no personal data), §S5 (admin tasks are one-off scripts, not endpoints), §S1 (no text in logs).
- Do not build: a cron daemon, queue, job runner, admin web page or API endpoint for deletion, automatic purge of contracts, backup deletion, soft-delete tables, undo.
- No new dependencies.
- Never edit, skip, delete or loosen an existing test.
- Never run the scripts against anything but the disposable test database and a temp directory. Never `--apply` on staging or production inside an agent session.
- Protected files: none to change.
- Do not log retention decisions with contract titles.

## Acceptance (done means)
- [ ] `CLX-SE-04` expired exports are purged and unexpired are kept, using the approved period; dry-run is a no-op
- [ ] Erasing contract X removes its PDF, text, findings, exports and files and nothing belonging to contract Y or another business
- [ ] `CLX-SE-05` an `erase`/`purge` audit entry exists with no contract text
- [ ] A failed file deletion leaves DB rows in place and the script exits non-zero
- [ ] Tests at integration level named after case IDs; format, lint, typecheck, tests and `npm audit` pass
- [ ] Standards checks pass: S3 retention and S5 script-not-endpoint
- [ ] Diff contains only this stage's work; no real data
- [ ] `_state/PROGRESS.md` updated (prompt 35)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (none), (5) assumptions (retention basis, whether exports are evidence), (6) open questions, (7) human review focus: delete order, the production guard, audit entries. Then propose one Conventional Commit message (e.g. `feat(retention): add dry-run export purge and contract erasure scripts`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
CL-05/CL-06 are open; an owner wants automatic deletion without written agreement; a requested script would touch backups, production data or a real database; erasure conflicts with an acceptance-evidence requirement.
