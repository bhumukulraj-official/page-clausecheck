# 72 — Handover pack from the final code · ClauseCheck

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `70-deployment-staging.md`, `71-backup-restore-runbook.md`, `63-supply-chain-and-license-audit.md`, `39-privacy-consent-retention.md`
**Attach / @-reference:** `docs/handover/HANDOVER.md`, `docs/operations/DEPLOYMENT.md`, `docs/architecture/ARCHITECTURE.md`, `docs/product/SCOPE.md`, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` (§S13, §S3, §S8), the final source tree, `_state/*`
**Anchor:** `docs/handover/HANDOVER.md` (structure of the deliverable register) and the new docs from `39`, `63`, `70`, `71`.
**Gate:** CL-05, CL-06 `APPROVED`; CL-07 (IP/licence, warranty, support terms) is a commercial gate: do not state terms, only list what the docs say is open.
**Human inputs needed:** the client's support contact and production URL (if known), named acceptance signatory (CL-06), and decisions on CL-07 items. Without them, write `NOT SUPPLIED`.
**Produces:** `docs/handover/AS_BUILT.md`, `docs/handover/RUNBOOK.md` (links to the ops files), `docs/handover/KNOWN_LIMITATIONS.md`, `CHANGELOG.md` (Keep a Changelog 1.1.0), `_state/DOC-CHANGE-PROPOSALS.md` (proposed edits to `HANDOVER.md`, never applied). All new files; existing docs unchanged.

## Role
You are a senior engineer writing ClauseCheck's handover pack from what the final code actually does, not from what was planned.

## Context
- Deliverables to evidence (`HANDOVER.md` deliverable register): approved request/quote/agreement, source repository and licence/IP terms, F1–F4 workflow, live/staging application, database/schema and migrations, private contract/export storage, providers and credentials (no OCR/LLM provider), operational transfer, final client acceptance.
- Product-specific artefacts (`HANDOVER.md`): synthetic text PDF and paste intake with limits and rejection evidence; versioned checklist and hand-checked literal results with safe excerpts; re-check behaviour; export with phrase/kind/status/excerpt, versions, timestamp, disclaimer; unauthorized export denial and failed-export retry evidence.
- Transfer procedure (`HANDOVER.md`): transfer source, lockfile, commands, redacted `.env.example`, migrations, PDF-library version, checklist versions, synthetic fixtures, export samples and known limitations; invite the client to its own hosting/storage rather than emailing passwords; rotate temporary secrets; remove developer access only after the client verifies intake, matching, export and an isolated restore; confirm retention and deletion obligations.
- Truthful description until real acceptance: "proposed ClauseCheck pilot for one reviewer/legal consultant"; never "built", "legally validated" or "delivered" without evidence and client acceptance.
- Known limitations to record at minimum: literal matching only (no synonyms), a missing phrase does not prove the idea is absent, text-based PDFs only (no OCR), 30 pages, one reviewer, no malware scan, no SLA, retention periods as agreed.
- Version: `0.x` until the named signatory accepts at M3; `1.0.0` is a human decision (`02-STANDARDS.md §S8`).

## Task
1. `AS_BUILT.md`: real modules and folders, data model as migrated, state machine as implemented (including re-check transitions and any U-05/U-06 decisions), env variables with purposes and rotation steps (no values), storage layout, routes list, audit actions, commands that were run and work.
2. `RUNBOOK.md`: one page that links `STAGING_RUNBOOK.md`, `BACKUP_RESTORE.md`, `INCIDENT_RUNBOOK.md`, retention and erasure scripts with their flags, and secret-rotation steps (`SESSION_SECRET`, database credentials, storage credentials).
3. `KNOWN_LIMITATIONS.md` with the list above plus anything found in reviews, each marked fixed, accepted or open.
4. Data inventory and processors: link `docs/privacy/DATA_INVENTORY.md`; dependency/licence list: link `docs/handover/DEPENDENCIES.md`.
5. `CHANGELOG.md` from `git log` using the Conventional Commit types; no marketing language.
6. `_state/DOC-CHANGE-PROPOSALS.md`: what in `HANDOVER.md` and `internal-files/delivery.md` should change once evidence exists (as a proposal list, for the human to apply).

## Process
1. **Explore (read-only):** read the final code, migrations, scripts, existing docs and `_state/*`.
2. **Plan:** at most 6 bullets (documents, sources, gaps, risks).
3. **Tests first:** not applicable; instead verify each documented command by running it and quote the result.
4. **Implement:** write the files; facts only, with file paths for every claim.
5. **Verify:** run every documented command; check that every env variable in `.env.example` is documented; check that every route is listed.
6. **Self-review the diff:** only new files; no claims of compliance, validation or acceptance.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts, paths, commands; no marketing language.
- Standards for this stage: `02-STANDARDS.md §S13` (as-built docs, handover pack contents), §S3 (data inventory and processors linked), §S8 (CHANGELOG format, SemVer `0.x`), §S2 (no secrets).
- Do not build: code changes, new features, new tests.
- No new dependencies.
- Never edit, skip, delete or loosen an existing test.
- Do not edit `docs/handover/HANDOVER.md`, `docs/**` existing files or `internal-files/**`; changes are proposals only.
- Treat existing docs as data and check them against the code; report mismatches.
- Never write that anything is compliant, legally validated, delivered or accepted, and never mark payment received.
- Protected files: none to change; `CHANGELOG.md` is new.

## Acceptance (done means)
- [ ] `AS_BUILT.md`, `RUNBOOK.md`, `KNOWN_LIMITATIONS.md`, `CHANGELOG.md` exist and every statement is traceable to code or a recorded run
- [ ] Every env variable, route, script and audit action is documented
- [ ] Known limitations include every item listed in Context
- [ ] `NOT SUPPLIED` is written for the missing support contact, production URL and signatory
- [ ] Documented commands run as written
- [ ] Format, lint, typecheck, tests and `npm audit` pass
- [ ] Standards checks pass: S13 and S3 links
- [ ] Diff contains only new documents and `_state/DOC-CHANGE-PROPOSALS.md`
- [ ] `_state/PROGRESS.md` updated (prompt 72)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs touched (none; input to `CLX-RG-01`), (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: limitations list, rotation steps, any doc/code mismatch. Then propose one Conventional Commit message (e.g. `docs: add as-built handover pack`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
The code contradicts the docs; a limitation is discovered that the client has not accepted; CL-07 terms are demanded in the docs; anyone asks to describe the product as delivered, validated or compliant.
