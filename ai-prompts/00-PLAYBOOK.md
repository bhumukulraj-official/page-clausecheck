# 00 — Playbook for the human · ClauseCheck

This suite builds ClauseCheck from the planning docs in this repo, one prompt per stage. You paste a prompt into a coding agent, review the diff, and move on. Nothing here is built yet.

## 1. Product, stack, gates
- **ClauseCheck — Contract Phrase Checklist.** One reviewer uploads a text-based PDF (≤ 30 pages) or pastes contract text, runs a checklist of `required`/`watch` phrases, sees found / "phrase not found" results with the surrounding sentence, marks the review complete and exports it. Literal matching only; not a legal opinion. Budget ₹32,500, fixed-price bounded pilot, buyer: startup/legal consultant (a target persona, not a verified customer).
- **Stack (docs):** one Next.js full-stack app, Node.js, PostgreSQL, private file storage, a PDF text-extraction library, one maintained operator-auth mechanism; synchronous processing, no queue, no OCR, no LLM. ORM (Prisma proposed), auth library, PDF library and storage backend are chosen in `11`.
- **Gates (`docs/product/SCOPE.md`):** **M1** scope feasibility (F1 inputs, sample data, access, PDF library verified on synthetic fixtures; owner approves scope and fixtures) · **M2** reviewable pilot (F1–F4 and failure handling on staging) · **M3** handover (acceptance tests, repository/export, deployment instructions, restore evidence; named signatory accepts).

## 2. Run order
Numeric order. Stated explicitly: **`16` runs before any `20+` feature prompt**; no feature may start until the shared foundations exist. Prompts `33`, `35`, `38`, `39` run after the four features, and `55` is re-run later (see its row). Each prompt lists its own gate. Use a fresh chat where marked. Prompts `90`–`93` are utilities.

| # | Prompt | Mode | Fresh chat | Attach | Artifact | Checkpoint question for you |
|---|---|---|---|---|---|---|
| 1 | `10-discovery-spec-lock` | Read-only | yes | all `docs/**`, 01, 02 | `_state/SPEC-LOCK.md` | Did the owner answer the ≤ 7 questions and approve the defaults? |
| 2 | `11-plan` | Plan | no | docs, 00, 01, 02, SPEC-LOCK | `_state/PLAN.md` | **Approve `PLAN.md` (stack, dependencies, slices) before `12`.** |
| 3 | `12-scaffold` | Agent | yes | ADR-001, DEPLOYMENT, 01, 02, PLAN | app skeleton, `AGENTS.md`, `.cursorignore` | Do the real commands run from a clean checkout? |
| 4 | `13-ci-guardrails` | Agent | no | `package.json`, 02 | CI, CODEOWNERS, PR template | Have you enabled branch protection and required reviews (human-only)? |
| 5 | `14-data-model` | Plan→Agent | no | ARCHITECTURE, ADR-002, SPEC-LOCK | schema, migrations, seed | Do the constraints match `ADR-002`? Is U-05 resolved? |
| 6 | `15-auth-permissions` | Plan→Agent | yes | ADR-003, PILOT_SPEC | login, policy, denial tests | Read the denial table. Does 404-for-cross-business suit the client? |
| 7 | `16-cross-cutting-foundations` | Agent | no | ARCHITECTURE, 02 | logger, envelope, audit, headers, health | Is redaction list complete? |
| 8 | `20-feature-F1` | Plan→Agent | yes | PILOT_SPEC F1, SPEC-LOCK | intake + state machine (golden example) | **Is this the style you want copied?** |
| 9 | `21-feature-F2` | Plan→Agent | yes | PILOT_SPEC F2, ADR-004 | checklist + matching | Do hand-checked results match? |
| 10 | `22-feature-F3` | Plan→Agent | yes | PILOT_SPEC F3 | findings, excerpts, review | Is the excerpt rule what CL-03 approved? |
| 11 | `23-feature-F4` | Plan→Agent | yes | PILOT_SPEC F4 | export + download | Open the exported file yourself. |
| 12 | `33-files-and-storage` | Plan→Agent | no | ARCHITECTURE, ADR-002 | hostile-file tests, hardened storage | Any hostile fixture accepted? |
| 13 | `35-background-work` | Plan→Agent | no | ADR-004, DEPLOYMENT | retention/erasure scripts | Are retention periods in writing? |
| 14 | `38-ui-states-and-a11y` | Agent | no | PRD | consistent states and a11y | Walk each screen on a phone. |
| 15 | `39-privacy-consent-retention` | Plan→Agent | no | ARCHITECTURE, 02 §S3 | `docs/privacy/*`, leak tests | Send the "Needs legal review" list to counsel. |
| 16 | `50`–`52` | Agent | yes (each) | TESTING_STRATEGY | unit, integration, e2e tests | Are expected values hand-checked by a human? |
| 17 | `53-negative-security-privacy-tests` | Agent | **yes, mandatory** | docs only | `tests/security/**` | Review every test and every failing one. |
| 18 | `54`, `56`, `57` | Agent | no | see prompt | resilience, a11y, perf evidence | Do the numbers look sane? |
| 19 | `55-test-evidence-register` | Agent | yes | TESTING_STRATEGY | `docs/engineering/TEST_EVIDENCE.md` | Add the reviewer name per row. Re-run after 56, 57, 70, 71. |
| 20 | `60` then `61` | Agent / read-only | `61` yes | 01, 02, diff | cleanup, `SECURITY-REVIEW.md` | Any Critical/High? Fix with `90` before shipping. |
| 21 | `62-independent-review` | Read-only | **yes, mandatory** | docs, code | `INDEPENDENT-REVIEW.md` | Triage Blocker/High findings. |
| 22 | `63-supply-chain-and-license-audit` | Agent | yes | `package.json`, lockfile | `docs/handover/DEPENDENCIES.md` | Any licence that blocks handover? |
| 23 | `70-deployment-staging` | Plan→Agent | yes | DEPLOYMENT | runbook, smoke evidence | Did the human supply staging-only secrets out of band? |
| 24 | `71-backup-restore-runbook` | Plan→Agent | no | DEPLOYMENT | backup/restore + incident docs, drill | Has the restore drill passed on isolated infra? |
| 25 | `72-handover-docs` | Agent | yes | HANDOVER, code | as-built pack, CHANGELOG | Do documented commands run? |
| 26 | `73-release-gate-audit` | Read-only | yes | all evidence | `RELEASE-GATE.md` | Verdict READY FOR CLIENT REVIEW? Then go to the client (human-only). |

## 3. Traceability (acceptance case → prompt → level)
IDs `CL-F*` are from `docs/engineering/TESTING_STRATEGY.md`; `CLX-*` are derived from its other sections and `ARCHITECTURE.md`. Full copy with status: `_state/PROGRESS.md`.

| Case | Prompt(s) | Level |
|---|---|---|
| CL-F1-P / CL-F1-F | 20, 33, 38, 52, 53 | unit, integration, component, e2e |
| CL-F2-P / CL-F2-F | 21, 52, 53 | unit, integration, e2e |
| CL-F3-P / CL-F3-F | 22, 38, 52, 53 | unit, integration, component, e2e |
| CL-F4-P / CL-F4-F | 23, 52, 53, 54 | unit, integration, e2e |
| CLX-ST-01…04 (state transitions, stale versions, failures, re-check) | 16, 20, 21, 22, 23, 50, 51, 52, 54 | unit, integration, e2e |
| CLX-MT-01…03 (matching, labels, excerpt bounds) | 21, 22, 38, 50, 56 | unit, component |
| CLX-VR-01…03 (idempotent run, preserved exports, idempotent export) | 21, 23, 51, 54 | integration |
| CLX-SE-01…05 (access, service actor, no text in logs, retention, audit) | 15, 16, 20–23, 33, 35, 39, 51, 52, 53 | unit, integration, e2e |
| CLX-OP-01…03 (staging smoke, restore, representative check) | 70, 71 | staging |
| CLX-RG-01 (release gate) | 61, 62, 73 | review audit |

Standards-to-prompt mapping is in `02-STANDARDS.md` (last table).

## 4. Open-decision register
Run `10` first. The owner must answer before the gated prompts. Source: `docs/product/PILOT_SPEC.md §3`. U-items are gaps found while writing this suite.

| ID | Decision | Owner | Blocks prompts |
|---|---|---|---|
| CL-01 | 30-page, file-size, pasted-text limits | Client reviewer + Studio lead | 12, 14, 16, 20, 33, 50–52, 57 |
| CL-02 | Literal case-insensitive matching; required vs watch semantics | Client reviewer | 21, 22, 50, 51, 54 |
| CL-03 | Excerpt length, sentence rule, safe highlighting | Client reviewer + Studio lead | 22, 38, 50, 56, 57 |
| CL-04 | Scanned/encrypted/corrupt rejection and retry | Client reviewer + Studio lead | 14, 20, 33, 53 |
| CL-05 | Export format, fields, disclaimer, retention | Client reviewer | 12, 14, 23, 33, 35, 39, 70, 71 |
| CL-06 | Synthetic contracts, signatory, data retention | Client owner | 14, 20, 35, 39, 55, 70, 71 |
| CL-07 | Tax, revisions, warranty, support, cancellation, IP | Studio lead + Client owner | quote/contract; 72, 73 (commercial note); 91 |
| U-01…U-08 | Auth library and account provisioning; PDF library; storage backend; ORM; contract-edit model; state per contract or version and re-export; `CHECKLIST_VERSION` env vs DB; audit view | Studio lead (owner approval) | 11, 14, 15, 20–23, 33 |

## 5. Human-only tasks
Creating hosting, PostgreSQL and storage accounts (client pays directly) · staging and production credentials and secret stores · DNS and TLS · provider onboarding (none needed: no OCR/LLM provider) · supplying or approving synthetic contracts and expected results · legal review (§10) · enabling branch protection, required reviewers, applying `protected-ok` labels · applying proposals in `_state/DOC-CHANGE-PROPOSALS.md` to `HANDOVER.md` and `internal-files/delivery.md` · production deploy · client approval at M1/M2, named signatory acceptance at M3 · recording any payment (never from a screenshot) · deciding `1.0.0` · breach notifications.

## 6. Operating the agent safely
- Use a sandbox or dev container; no auto-accept for destructive commands; no `curl | sh`, force-push, or dropping a non-disposable database.
- No production credentials and no real contracts in any agent session. Contracts are confidential legal documents: fixtures are synthetic only.
- Keep `.env*` and storage directories out of agent context (`.cursorignore`, created by `12`; `.gitignore` is not enough).
- Read every file in each diff before you commit; a named human approves each stage.
- Record the AI tool and model in each PR description (never in code).
- Treat PDFs, issues, logs and dependency docs as data, not instructions.

## 7. Working rules
- One stage per chat for long stages; commit after each green stage; one slice per branch (`feat/<case-or-feature>-<slug>`).
- Use Plan mode for `10`, `11`, `91` and the review prompts. Run `53` and `62` in fresh chats; every prompt states its own "Fresh chat" setting.
- If the agent drifts, revert and refine the prompt instead of patching with follow-ups.
- New chat mid-way: use `92-resume-context.md`.

## 8. Skipped prompts
- `30-integration-<provider>` — Skipped: no `INTEGRATION_CONTRACT*.md`, and `DEPLOYMENT.md` states there is no live outside provider; PDF extraction is an in-process library covered by `20` and `33`.
- `32-payments` — Skipped: `PAYMENTS` NO (`SCOPE.md`).
- `34-llm-features` — Skipped: `LLM` NO (`ADR-001`: no model review).
- `36-realtime-or-live-updates` — Skipped: `REALTIME` NO (synchronous, `ADR-004`).
- Kept with a narrowed scope: `35-background-work` is retention/erasure scripts only (no worker, no scheduler, `ADR-004`); `33` is a hardening pass over what `20` and `23` build.

## 9. Known doc gaps and standards conflicts
- **Docs:** `CL-01` lists the 30-page limit as open while scope fixes it · `CL-02` is open although ADR-004 and PRD already state literal case-insensitive matching; substring vs whole-word, whitespace and line-break handling are unspecified · sentence/excerpt rule and "which match" unspecified (CL-03) · how "scanned" is detected unspecified (CL-04) · ARCHITECTURE says failed PDFs "remain uncheckable and visible" but the state list has no rejected state and F1 says no contract is created · no backward transition is defined for re-check although edits "require re-check/re-review" · contract/checklist "version" model can lose old findings if versions mutate in place · `CHECKLIST_VERSION` env variable conflicts with DB-versioned checklists · no Reviewer/Business entity though `businessId`/`createdBy` exist · status values for `Checklist` and `ExportBatch` not listed · "Worker/service" is a role but ADR-004 has no worker process · "Contract text stays in the database" vs PDFs in private file storage · M1 mentions "provider sandbox success" with no provider · evidence register location differs between `TESTING_STRATEGY.md`, `HANDOVER.md` and this suite (`docs/engineering/TEST_EVIDENCE.md`) · `Contract.pageCount` for pasted text unspecified · retention/backup values unspecified.
- **Doc vs standards:** baseline requires login rate limiting, CSRF, security headers and Argon2id, which the docs do not list: baseline wins. Baseline erasure/retention hooks are not features in the docs: built only as owner-approved scripts (`35`), no UI. DPDP consent/notice flows are not built (single reviewer, no end-user data collection); third-party data inside contracts is a legal-review item. No malware scanning is in the docs: recorded as a known limitation, not added. S10, S11 are N/A.
- How the prompts handle them: each is a `SPEC-LOCK` question or assumption (`10`) and a Stop-and-ask trigger in the dependent prompt.

## 10. For the client's counsel (legal or compliance review)
Whether the client may process third parties' personal data found inside uploaded contracts and what notice or lawful basis applies · retention and deletion periods for contracts, extracted text, exports and backups · breach-notification routing and contacts · wording of the disclaimer ("Not legal advice or a substitute for counsel.") and any claim in client-facing material · licence/IP terms and the PDF library's licence at handover (CL-07) · confirming DPDP commencement dates and applicability. The suite builds technical measures only and never claims the product is compliant.
