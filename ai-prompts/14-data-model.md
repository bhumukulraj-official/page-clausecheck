# 14 — Data model and migrations · ClauseCheck

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `12-scaffold.md`, `13-ci-guardrails.md`; PostgreSQL reachable by a disposable test database; ORM chosen in `_state/PLAN.md` (U-04)
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (Conceptual data model, State flow), `docs/architecture/adr/ADR-002-data.md`, `docs/product/PILOT_SPEC.md §2`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S1, §S3, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** CL-01…CL-06 `APPROVED` or approved assumptions. `ARCHITECTURE.md` says exact constraints and retention are set after CL-01…CL-06 close. Also U-05 (contract version model), U-06 (state per contract or per version), U-07.
**Human inputs needed:** a local or container PostgreSQL for the disposable test DB; answers on U-05/U-06 if open.
**Produces:** ORM schema, first reversible migration(s), `src/server/db/*`, seed script with synthetic data only (`scripts/seed.ts` or the ORM's seed hook), migration/constraint tests. Applied migrations become protected after merge.

## Role
You are a senior engineer modelling ClauseCheck's contracts, checklists, findings and exports in PostgreSQL with the invariants enforced by the database.

## Context
- Entities (`ARCHITECTURE.md`): `Contract(id,businessId,title,sourceKey,pastedText,extractedText,pageCount,version,status,failureReason)`, `Checklist(id,businessId,version,status,createdBy)`, `ChecklistItem(id,checklistId,phrase,kind)`, `Finding(id,contractId,checklistVersion,itemId,status,matchCount,excerpt,positions)`, `ExportBatch(id,contractId,checklistVersion,exportNumber,format,status,fileKey,createdBy,createdAt)`, `AuditEntry(actor,action,resource,timestamp,outcome)`. Each carries stable IDs, business scope and created/updated timestamps.
- Constraints: `kind` ∈ {`required`,`watch`}; Contract `status` ∈ {`uploaded`,`checked`,`reviewed`,`exported`}; Finding `status` ∈ {`found`,`missing`}; **unique** `contractId + checklistVersion + itemId` (`ADR-002`: "contract + checklist version + phrase"); **unique** export ID/number per contract.
- The docs name no Reviewer/User/Business table although `businessId`/`createdBy` exist. Use the tables the chosen auth library requires plus a minimal `Business` table; record the choice in SPEC-LOCK.
- Findings and exports keep contract and checklist versions so old exports stay auditable; a new version preserves prior export evidence (`PILOT_SPEC.md`). If `Contract.version` mutates in place, old findings cannot be preserved; follow the model approved in U-05.
- Extracted text and pasted text live in the DB; the PDF binary lives in private storage by `sourceKey`.
- `AuditEntry` must hold no contract text (`ARCHITECTURE.md`).
- Seed: synthetic data only, including **two businesses** so cross-business tests are possible (`CL-F1-F`).

## Task
Create the schema and migrations so that every uniqueness, FK, check constraint and index above exists, with reversible migrations and a seed script. Include: `version` (integer) columns used for optimistic concurrency, `timestamptz` timestamps, opaque public IDs, indexes on every FK and on `(businessId, status)` for contracts and `(contractId, checklistVersion)` for findings, a nullable `failureReason` short code (no parser message; unused if SPEC-LOCK keeps "no row on rejection"), an `idempotencyKey` on `Contract` with a unique on `(businessId, idempotencyKey)` so a double submit makes one contract, and a unique export ID per contract on `ExportBatch`. Where the docs list no status values (`Checklist.status`, `ExportBatch.status`), use the minimum set recorded as an assumption in SPEC-LOCK. Length limits come from the approved CL-01 values and are enforced in code, with a generous DB `check` only where a limit is `APPROVED`.

## Process
1. **Explore (read-only):** read the attached docs and `src/server/config.ts`. Confirm the ORM and test DB harness from `12`.
2. **Plan:** at most 6 bullets (tables, constraints, U-05 model, seed, risks). Stop and ask if CL or U items are open.
3. **Tests first:** integration tests against a real disposable database: duplicate finding insert fails; second export number insert fails; invalid `kind`/`status` fails; deleting a contract cascades only as designed; a business cannot read another's rows through the data-access helpers (`CLX-SE-01` groundwork). Run and show them failing.
4. **Implement:** schema, migration, data-access helpers, seed.
5. **Verify:** migrate up and down on a scratch DB; run format, lint, typecheck, tests, audit.
6. **Self-review the diff:** remove unused columns or enums; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names, no generic base repository classes, small query helpers that always take `businessId`.
- Standards for this stage: `02-STANDARDS.md §S6` (constraints in DB, transactions, indexes, UTC), §S1 (parameterised access only; no raw string SQL), §S3 (retention-ready: every contract-derived row hangs off `Contract` so an erasure script can delete it).
- Do not build: tables for payments, sharing links, multiple reviewers/roles, queues, batches, model results, OCR output.
- No new dependencies beyond PLAN.md.
- Never edit, skip, delete or loosen an existing test. Never use real contract text in seed data.
- Do not store contract text or excerpts in `AuditEntry` or `failureReason`.
- Protected files in *Produces*: migrations (new only), ORM config.
- Do not apply migrations to anything but the disposable test DB.

## Acceptance (done means)
- [ ] Schema matches the entities above, with the unique constraint on `contractId + checklistVersion + itemId` and unique export number (supports `CLX-VR-01`, `CLX-VR-03`)
- [ ] `kind`, contract `status` and finding `status` constrained in the DB (`CLX-ST-02` groundwork)
- [ ] Two seeded businesses; seed has synthetic text only
- [ ] Migration up/down tested; indexes exist on all FKs
- [ ] Tests at integration level named with the constraint they prove; format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S6 constraints, S1 no raw SQL concatenation
- [ ] Diff contains only this stage's work; no secrets or real data
- [ ] `_state/PROGRESS.md` updated (prompt 14)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (none expected), (5) assumptions (U-05/U-06 model), (6) open questions, (7) human review focus: migration SQL, uniqueness constraints, how `businessId` is enforced. Then propose one Conventional Commit message (e.g. `feat(db): add contract, checklist, finding and export schema`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
CL-01…CL-06 or U-05/U-06 are not approved; the schema cannot preserve old findings under the chosen version model; the ORM cannot express the unique constraint; a request asks for user, role or sharing tables beyond the auth library's needs.
