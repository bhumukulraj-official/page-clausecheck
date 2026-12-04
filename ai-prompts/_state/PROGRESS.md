# PROGRESS — ClauseCheck build ledger

Build agents update this file at the end of every stage. Statuses for prompts: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED (<decision ID>)`. Statuses for cases: `NOT RUN`, `PASS`, `FAIL`, `MANUAL — PENDING`. A case is `PASS` only with a recorded run in `docs/engineering/TEST_EVIDENCE.md`.

Case IDs `CL-F1-P` … `CL-F4-F` come from `docs/engineering/TESTING_STRATEGY.md`. IDs starting `CLX-` are derived from its "State, matching and version checks" and "Security and operational checks" sections and from the architecture rules; they are tracked here so every rule has an owner. Open decisions are `CL-01` … `CL-07` (different from case IDs).

## Prompts

| Prompt | Stage | Status | Last updated | Notes |
|---|---|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED | | |
| 11-plan | Start | NOT STARTED | | |
| 12-scaffold | Start | NOT STARTED | | |
| 13-ci-guardrails | Start | NOT STARTED | | |
| 14-data-model | Start | NOT STARTED | | |
| 15-auth-permissions | Start | NOT STARTED | | |
| 16-cross-cutting-foundations | Start (before any 20+) | NOT STARTED | | |
| 20-feature-F1 | Build | NOT STARTED | | golden example |
| 21-feature-F2 | Build | NOT STARTED | | |
| 22-feature-F3 | Build | NOT STARTED | | |
| 23-feature-F4 | Build | NOT STARTED | | |
| 33-files-and-storage | Build | NOT STARTED | | |
| 35-background-work | Build | NOT STARTED | | retention scripts, no worker |
| 38-ui-states-and-a11y | Build | NOT STARTED | | |
| 39-privacy-consent-retention | Build | NOT STARTED | | |
| 50-unit-test-gap-pass | Test | NOT STARTED | | |
| 51-integration-tests | Test | NOT STARTED | | |
| 52-e2e-acceptance | Test | NOT STARTED | | |
| 53-negative-security-privacy-tests | Test | NOT STARTED | | fresh chat |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED | | |
| 55-test-evidence-register | Test | NOT STARTED | | re-run after 56, 57, 70, 71 |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED | | |
| 57-performance-smoke | Test | NOT STARTED | | |
| 60-self-review-and-human-pass | Review | NOT STARTED | | |
| 61-security-review | Review | NOT STARTED | | |
| 62-independent-review | Review | NOT STARTED | | fresh chat |
| 63-supply-chain-and-license-audit | Review | NOT STARTED | | |
| 70-deployment-staging | Ship | NOT STARTED | | |
| 71-backup-restore-runbook | Ship | NOT STARTED | | |
| 72-handover-docs | Ship | NOT STARTED | | |
| 73-release-gate-audit | Ship | NOT STARTED | | |
| 90-bugfix | Utility | n/a | | per bug |
| 91-change-request | Utility | n/a | | per request |
| 92-resume-context | Utility | n/a | | per new chat |
| 93-dependency-update | Utility | n/a | | per dependency |

Skipped: `30-integration-<provider>`, `32-payments`, `34-llm-features`, `36-realtime-or-live-updates` (see `00-PLAYBOOK.md`).

## Acceptance cases (27)

| Case ID | What it proves | Owning prompt(s) | Level | Status |
|---|---|---|---|---|
| CL-F1-P | Text PDF within limits or valid pasted text creates a private contract with extracted text/page count | 20, 52 | unit, integration, e2e | NOT RUN |
| CL-F1-F | Scanned, encrypted, corrupt, oversize, over-page PDF rejected, no checkable contract; anonymous/cross-business denied | 20, 33, 38, 53, 52 | unit, integration, component, e2e | NOT RUN |
| CL-F2-P | Required and watch phrases give expected found/missing and counts (literal, case-insensitive) | 21, 52 | unit, integration, e2e | NOT RUN |
| CL-F2-F | Empty/overlong phrase or check failure leaves contract unreviewed; no stemming/synonym/regex; worker cannot edit checklist; cross-business denied | 21, 53 | unit, integration | NOT RUN |
| CL-F3-P | Found phrase shows approved excerpt with safe highlight; missing is "phrase not found" | 22, 38, 52 | unit, integration, component, e2e | NOT RUN |
| CL-F3-F | Excerpt failure does not fabricate text; escaped, length-limited; cross-business denied | 22, 53 | unit, integration | NOT RUN |
| CL-F4-P | Export has phrase/kind/status/excerpt, versions, timestamp, disclaimer | 23, 52 | unit, integration, e2e | NOT RUN |
| CL-F4-F | Empty findings is a true empty state; failure retryable and findings unchanged; denial; formulas escaped | 23, 53, 54 | unit, integration | NOT RUN |
| CLX-ST-01 | Every legal transition `uploaded → checked → reviewed → exported` | 20, 22, 23, 50, 52 | unit, integration, e2e | NOT RUN |
| CLX-ST-02 | Illegal transitions and stale versions rejected (409) | 16, 20, 50, 51, 54 | unit, integration | NOT RUN |
| CLX-ST-03 | Failed extraction, check or export leaves prior state, retryable | 20, 21, 23, 51, 54 | integration | NOT RUN |
| CLX-ST-04 | Edited contract or checklist creates a new version and requires re-check/re-review | 21, 51, 54 | integration | NOT RUN |
| CLX-MT-01 | Case-insensitive literal matching, punctuation/whitespace boundaries, long phrases | 21, 50 | unit | NOT RUN |
| CLX-MT-02 | Required and watch results labelled and kept separate | 21, 38, 50, 56 | unit, component | NOT RUN |
| CLX-MT-03 | Excerpt boundaries and length | 22, 50 | unit | NOT RUN |
| CLX-VR-01 | Re-running the same contract/checklist version creates no duplicate findings | 21, 51, 54 | integration | NOT RUN |
| CLX-VR-02 | New version preserves prior export evidence | 23, 51, 54 | integration | NOT RUN |
| CLX-VR-03 | Export is idempotent by export ID | 23, 51, 54 | integration | NOT RUN |
| CLX-SE-01 | Anonymous/cross-business cannot read contracts, checklists, findings, exports | 15, 33, 51, 53, 52 | integration, e2e | NOT RUN |
| CLX-SE-02 | Worker/service cannot change checklist or export | 15, 51, 53 | integration | NOT RUN |
| CLX-SE-03 | Contract text and PDFs absent from logs and public URLs | 16, 33, 39, 53 | unit, integration | NOT RUN |
| CLX-SE-04 | Retention and file limits verified | 20, 33, 35 | integration | NOT RUN |
| CLX-SE-05 | Audit entries for intake, checklist, check, review, export, denials; no contract text | 16, 20, 21, 22, 23, 39, 53 | integration | NOT RUN |
| CLX-OP-01 | Staging smoke including failure cases | 70 | staging smoke (manual + script) | NOT RUN |
| CLX-OP-02 | Backup restore drilled into an isolated target | 71 | staging drill | NOT RUN |
| CLX-OP-03 | One representative contract/checklist/finding/export verified | 70 | staging verification | NOT RUN |
| CLX-RG-01 | No unresolved critical/high security, misleading-legal-claim or data-loss defect | 61, 62, 73 | review audit | NOT RUN |

## Decisions and deviations

(empty — build agents add dated entries: decision ID or ADR, what was decided, who approved)
