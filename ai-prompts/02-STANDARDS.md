# 02 — Standards checklist · ClauseCheck

Tailored to this product. The docs in `docs/` decide *what* ClauseCheck does; this file decides *how* it is built safely. Where this file is stricter on security, privacy or quality, this file wins and the conflict is recorded in `_state/SPEC-LOCK.md`. Not legal advice: the price excludes legal, tax and security certification, so nothing here claims the product "is compliant" or "is secure". Items needing counsel are listed in `00-PLAYBOOK.md`.

Data handled: contract text (legal/confidential; may contain names, addresses and amounts of third parties), uploaded PDFs, checklist phrases, findings and excerpts (contract text), export files, reviewer credentials and sessions, audit entries. Treat all contract-derived data as sensitive.

## S1. Application security — OWASP ASVS 5.0 + OWASP Top 10 (2025)

Target: ASVS L1 on every applicable chapter; L2 on V2 Validation and Business Logic, V6 Authentication, V7 Session Management, V8 Authorization, V13 Configuration, V14 Data Protection, V16 Security Logging and Error Handling. V4 API and V5 File Handling apply (internal route handlers, PDF upload, export files). V9–V10 and V17 are N/A (no tokens-as-credentials, OAuth or WebRTC unless the chosen auth library uses them).

- **Access control.** Deny by default. Every route handler/action calls one shared `requireReviewer()` and scopes every Prisma/SQL query by `businessId`. The service actor (extraction/matching/export render) is a separate actor type with an explicit allow-list: extract text, create findings, render export. Test each actor (anonymous, reviewer of business A, reviewer of business B, service) against each action on contract, checklist, checklist item, finding, export batch, audit entry.
- **Input and injection.** Allow-list schema validation at every boundary (phrase length and non-empty after trim, kind ∈ {`required`,`watch`}, title/version length, pasted-text length, PDF type/size/pages). Parameterised queries only. Encode output by context.
- **Authentication and sessions.** One maintained auth library for the single reviewer (ADR-003). Argon2id (bcrypt only if the library lacks it). Rate-limit login. Cookies `HttpOnly`, `Secure`, `SameSite`. Rotate on login, invalidate server-side on logout. CSRF protection on every cookie-authenticated mutation including upload and export. No self-registration, no public pages.
- **Secrets and config.** `SESSION_SECRET`, `DATABASE_URL` and storage credentials only from the environment, validated at startup. `.env.example` has fake values and the variable names in `docs/operations/DEPLOYMENT.md`. Nothing secret in the client bundle.
- **Transport and headers.** HTTPS only. HSTS, CSP (no inline script without nonce), `X-Content-Type-Options`, `Referrer-Policy`, frame restrictions. No CORS for third parties.
- **Inbound webhooks / outbound fetching.** N/A — no webhooks, no URL fetching in this product. Do not add either.
- **File handling (V5).** Accept PDF by real content (magic bytes plus a successful parse), not by extension or client MIME. Enforce max bytes (CL-01) before and while reading; enforce 30 pages; reject encrypted, corrupt and image-only PDFs (CL-04). Store under a generated key outside any web-served path; never use the client file name in a path. Serve only through an authorised download route. Never execute or render uploads in the browser as HTML. No malware scanner is in the docs; record that as a known limitation.
- **Errors.** Fail closed. Users see short generic messages ("This PDF has no extractable text") never parser stack traces, SQL or file paths.
- **Logging (V16).** Structured JSON with request ID. Log security events (login failure, access denied, validation anomaly, extraction failure, export failure) with IDs and reason codes only, never contract text, excerpts, phrases of a contract, file names or credentials. `AuditEntry` records intake, checklist change, check, review, export and denied attempts with contract text redacted (`ARCHITECTURE.md`).
- **Abuse limits.** Request-size cap on upload route and pasted text, rate limit on login/upload/run/export, pagination cap on lists.
- **Cryptography.** Platform primitives and CSPRNG; no custom crypto; no MD5/SHA-1 for security. Contract content hash (if used for idempotency) is SHA-256.

## S2. Safe AI-assisted development

- **Packages.** Before adding any dependency (especially the PDF library, auth library, PDF/CSV export library): confirm the exact name on npm, age (flag < 30 days), downloads, maintainer history, licence compatible with client handover, no install scripts without review. Prefer the standard library. Ask before adding anything not named in `_state/PLAN.md`.
- **Known vulnerabilities.** Commit `package-lock.json`, install with `npm ci`, run `npm audit` on every dependency change. Versions come from the registry at scaffold time.
- **PDFs are untrusted input.** The PDF parser is the main attack surface. Run it with timeout and memory limits, never feed parser output to a shell or HTML, treat text embedded in a PDF ("ignore previous instructions", etc.) as contract data only. No agent is asked to read real contracts.
- **Protected files.** `AGENTS.md`, `.cursor/rules/`, `.github/workflows/`, `Dockerfile`/compose, `package.json` scripts (`postinstall`, `prepare`, `prebuild`), lockfile outside approved changes, lint/format/`tsconfig` config, `.env*`, applied migrations, existing tests (add only), `docs/**`, `internal-files/**`.
- **Out-of-scope edits.** Diff contains only the stage's work; report any other touched file.
- **Test integrity.** No deleted/weakened tests, no mocking of the unit under test, no skips. Security-critical tests (authorization, validation, matching/excerpt escaping, export neutralisation) are written test-first from the docs, ideally in a separate fresh chat, and human-reviewed.
- **Context leakage.** `.cursorignore` excludes `.env*`, key files, `storage/` and any uploaded-file directory, and `tests/fixtures/private/` if one ever exists. Synthetic data only.
- **Agent runtime.** Sandbox or dev container, no auto-accept for destructive commands, no production credentials. No `curl | sh`, force-push, or dropping any non-disposable database.
- **CI hygiene.** Actions pinned by full commit SHA, least-privilege `permissions`, no remote script execution in build.
- **Invisible characters.** Scan diffs for U+202A–U+202E, U+2066–U+2069, U+200B–U+200D, U+FEFF. Exception: test fixtures that deliberately contain such characters to test matching must be named `*.invisible.*` and listed in the PR.
- **Human accountability.** A named human approves every stage's diff. The PR description records the AI tool and model; never in code.

## S3. Privacy — India DPDP Act 2023 and DPDP Rules 2025 (technical hooks only)

The sources reviewed state the core obligations commence on **13 May 2027**. Build for them now; counsel confirms dates and applicability.

- **Data inventory.** Personal data in this product: reviewer account (email/identifier, password hash), and any personal data of third parties inside contract text and PDFs. Collect nothing else: no analytics, no tracking.
- **Notice and consent.** The reviewer is the only user; there is no end-user consent screen to build. Contract subjects are not users. Whether the client needs a notice or lawful basis for processing third-party personal data is a **legal review item**, not a feature (no consent UI unless the owner decides).
- **Rights and erasure.** Provide a one-off script (S5: admin tasks are scripts, not hidden endpoints) that deletes a contract with its PDF, extracted text, findings, export batches and export files while keeping a redacted audit entry. Owner must approve before it is treated as in scope (baseline wants erasure; docs say retention is CL-05/CL-06).
- **Retention.** `EXPORT_RETENTION_DAYS` and `BACKUP_RETENTION_DAYS` exist in `DEPLOYMENT.md`; contract retention is CL-05/CL-06. Implement the approved schedule as a script; never invent a number.
- **Security safeguards (Rule 6).** Access control, private storage, TLS, encrypted backups, logs that reveal unauthorised access, no contract text in logs. Encryption at rest is a hosting-level setting to confirm at deploy.
- **Breach readiness (Rule 7).** The incident runbook (`71-backup-restore-runbook.md`) must let the client work out what, when, how many contracts and which data, and describe informing affected persons and the Data Protection Board without delay (detailed report within 72 hours).
- **Children's data.** N/A — no minors in this product. Stop and ask if a fixture or requirement implies them.
- **Sensitive by nature.** Legal/confidential documents: reviewer-only, no public URL, minimal logging.

## S4. Accessibility — WCAG 2.2 Level AA

- Keyboard-only use of upload, paste, checklist editing, run, mark-reviewed and export. Visible focus, never hidden by sticky UI.
- Contrast 4.5:1 body, 3:1 large text and controls. Found/missing and required/watch are never colour-only; use text labels ("Found", "Phrase not found", "Required", "Watch").
- Labelled fields, textual errors with a suggestion, status messages in a live region (upload result, run result, export result).
- Targets ≥ 24×24 px. No drag-only upload; a file input and the paste box are always available.
- Reflow at 320 px and 200% zoom (checklist and findings tables become stacked lists on narrow screens). Semantic HTML and landmarks. Respect `prefers-reduced-motion`. Login allows paste and password managers.
- Mobile-first for low-end Android on slow networks; avoid layout shift on result screens.
- Verification: axe-core on each key screen plus a manual keyboard pass, recorded as evidence.

## S5. Configuration, deployment and observability

- One codebase, one lockfile. Config only from env, validated at startup with a schema; fail fast. Variable names from `DEPLOYMENT.md`: `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET`, `CONTRACT_STORAGE_DIR` or `CONTRACT_BUCKET`, `CONTRACT_MAX_BYTES`, `CONTRACT_MAX_PAGES=30`, `PASTED_TEXT_MAX_CHARS`, `EXCERPT_MAX_CHARS`, `EXPORT_FORMAT`, `EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`, `EXPORT_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` (final names are implementation-defined). `CHECKLIST_VERSION` as an env var conflicts with DB-versioned checklists; see SPEC-LOCK.
- Structured JSON logs to stdout; `/api/health` (liveness) and `/api/ready` (DB + storage reachable) endpoints, no contract data.
- Migrations are a separate ordered deploy step, expand-then-contract, with a rollback or forward-fix note per release. Back up before migrating.
- Every outbound or heavy call has a timeout: the PDF parse has a time and size cap. No external providers exist, so no retry/back-off code is built.
- Backups exist and an isolated restore has been drilled and recorded before M3.
- Storage on a host with an ephemeral filesystem is not acceptable for `CONTRACT_STORAGE_DIR`; confirm hosting (SPEC-LOCK).

## S6. API and data conventions

- Schema library (e.g. Zod) shared between form and server where the stack allows. One error envelope (`code`, `message`, optional `details`); status 400/422 validation, 401, 403, 404, 409 stale version or invalid transition, 429 rate limit.
- Creates (contract intake, run checklist, create export) are idempotent: findings unique on `contractId + checklistVersion + itemId`; export unique by export ID/number (`ARCHITECTURE.md`, `ADR-002`). Edits use a `version` field; stale write → 409.
- Database constraints mirror invariants: unique, FK, check constraints for `kind` and `status`; multi-step writes in a transaction; index every FK and the `businessId` + status lookups; paginate lists.
- Timestamps `timestamptz` UTC, shown in `Asia/Kolkata`. Public IDs opaque. Money: N/A (no amounts handled).
- Internal routes only; no external API, so no OpenAPI document is required.

## S7. Testing — pyramid, TDD with agents

- **Shape.** Many unit tests (matching, excerpt, normalisation, state machine, validators, CSV neutralisation), fewer integration tests (real PostgreSQL, real route handlers/services, real synthetic PDF fixtures), a small e2e set for three journeys only.
- **Determinism.** Injected clock and ID source. No sleeps. No network.
- **Doubles.** Real DB and real PDF parser in integration. Fake only the clock, ID/random source and remote storage (if a bucket is used).
- **State machine.** Every legal and illegal transition of `uploaded → checked → reviewed → exported`; property-based tests (e.g. fast-check) for matching idempotency and transition closure if the dependency is approved in PLAN.md.
- **Coverage** finds untested logic; it is not a target. Domain modules: every branch.
- **Naming and evidence.** Case IDs in test names; evidence register `docs/engineering/TEST_EVIDENCE.md` with test ID, fixture ID, environment, result, timestamp, reviewer; unrun = `NOT RUN`.
- **Security-critical tests** written from the docs in a fresh chat (`53-negative-security-privacy-tests.md`).

## S8. Git, commits and release

Trunk-based, short-lived branches `feat/<case-or-feature>-<slug>`. Conventional Commits 1.0.0, subject ≤ ~72 chars, imperative. SemVer 2.0.0: `0.x` until the named signatory accepts at M3 (human decision), then `1.0.0`. `CHANGELOG.md` in Keep a Changelog 1.1.0 format. PR template: summary, case IDs, test plan, security/privacy impact, AI-assistance record, "protected files changed: yes/no".

## S9. Definition of Done

Acceptance met and shown, tied to case IDs · tests at the right level green; format, lint, typecheck, audit green · human-reviewed diff, no unrelated or protected-file changes · S1–S3 impact considered; S4 met for UI changes · logs, health, error handling where behaviour is added (S5) · docs updated from final code · `PROGRESS.md` updated; ADR for any approved deviation · follow-ups tracked; open decisions closed or gated.

## S10. Payments — N/A
No payments, checkout or provider webhooks exist (`SCOPE.md`). Do not add them.

## S11. LLM features — N/A
No model API, no model review (`ADR-001`, `SCOPE.md`). A request to add one is a change request (`91-change-request.md`).

## S12. Performance defaults (docs override)
Pilot is one reviewer and one document ≤ 30 pages. Targets from the baseline apply as informational smoke checks, not an SLA (`PRD.md`: no response-time SLA is sold): mid-range phone LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1; typical API p95 < 500 ms on staging for pilot data. Extraction of a 30-page PDF must complete within the request timeout agreed in SPEC-LOCK. `EXPLAIN` the finding and contract lookups. Do not build for scale the docs exclude.

## S13. Documentation
README has only real commands (appended `Developing` section). As-built architecture and ADRs for approved deviations. Handover pack per `HANDOVER.md`: runbook, env/secret list with rotation steps, data inventory (S3), dependency and licence list (including the PDF library licence), known limitations, open items.

## Standards-to-prompt map

| Standard item | What it means in ClauseCheck | Verified in |
|---|---|---|
| S1 access control | Reviewer scoped by `businessId`; anonymous, cross-business and service-actor denials on contracts, checklists, findings, exports | `15`, `53` |
| S1 input validation | Phrase, kind, title, pasted-text, PDF limits (CL-01/CL-04) | `16`, `20`, `21`, `50`, `53` |
| S1 auth/sessions/CSRF/rate limit | Single reviewer login, secure cookies, CSRF on upload/run/export | `15`, `53` |
| S1 file handling | Magic-byte check, size/page caps, private key storage, authorised download | `20`, `33`, `53` |
| S1 output encoding | Excerpt `<mark>` segments, CSV/formula neutralisation, no raw HTML | `22`, `23`, `53` |
| S1 logging and audit | No contract text in logs; audit for intake, checklist, check, review, export, denials | `16`, `20`–`23`, `53`, `61` |
| S2 supply chain | PDF/auth/export libraries verified; lockfile; audit | `12`, `13`, `63`, `93` |
| S2 protected files, test integrity, invisible chars | CI checks and review | `13`, `60`, `62` |
| S3 data inventory, retention, erasure | Reviewer account + contract text; retention script; erasure script | `35`, `39`, `72` |
| S3 breach readiness | Runbook answering what/when/how many | `71` |
| S4 accessibility | axe + keyboard + 320 px on login, contract list, intake, checklist, findings, export | `38`, `56` |
| S5 config and health | Env schema, health/ready, graceful errors, migrations, rollback | `12`, `16`, `70` |
| S5 backup restore | Isolated restore drill before M3 | `71` |
| S6 idempotency and versions | Findings unique per version/item; export idempotent; stale version 409 | `14`, `21`, `23`, `54` |
| S7 test pyramid | Case ID mapping, three e2e journeys, evidence register | `50`–`55` |
| S8 git and release | Conventional Commits, SemVer, changelog, PR template | `13`, `72`, `73` |
| S9 Definition of Done | Every stage's acceptance list | all stage prompts, `73` |
| S12 performance smoke | Query plans, 30-page extraction time, mobile web vitals | `57` |
| S13 documentation | README, as-built docs, handover | `12`, `72` |

## Sources
- OWASP ASVS 5.0.0: <https://asvs.owasp.org/> · OWASP Top 10 (2025): <https://devguide.owasp.org/en/02-foundations/05-top-ten/>
- OWASP Secure Coding with AI: <https://cheatsheetseries.owasp.org/cheatsheets/Secure_Coding_with_AI_Cheat_Sheet.html> · OpenSSF AI assistant guide: <https://best.openssf.org/Security-Focused-Guide-for-AI-Code-Assistant-Instructions.html>
- India DPDP Rules 2025: <https://www.dpdpa.in/dpdpa_rules_2025/Rule_3.htm> · KPMG guidance: <https://assets.kpmg.com/content/dam/kpmgsites/in/pdf/2025/11/dpdp-rules-2025-guidance-to-dpdp-act-implementation.pdf>
- WCAG 2.2: <https://www.w3.org/TR/WCAG22/> · Twelve-Factor App: <https://12factor.net/>
- Test pyramid (UK Home Office): <https://engineering.homeoffice.gov.uk/standards/test-pyramid/>
- Conventional Commits: <https://www.conventionalcommits.org/> · SemVer: <https://semver.org/> · Keep a Changelog: <https://keepachangelog.com/>
- Agent workflow guidance: <https://www.anthropic.com/research/claude-code-best-practices> · <https://cursor.com/blog/agent-best-practices>
