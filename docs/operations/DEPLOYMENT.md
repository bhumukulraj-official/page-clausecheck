# Deployment, integrations and operations — ClauseCheck

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database, private document storage or production URL exists yet. Runtime: one Next.js full-stack application with server-side modules, a PDF text-extraction library and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private contract/export storage.
- Client reviewer supplies the 30-page and file-size/pasted-text limits (CL-01), literal matching and required/watch semantics (CL-02), excerpt length (CL-03), scanned/encrypted/corrupt rejection behavior (CL-04), export format/disclaimer/retention (CL-05) and synthetic contracts/acceptance signatory.
- No OCR, LLM, legal-analysis or external document-service account is required. Contract text stays in the application database. The client pays hosting/storage directly.

## Provider-specific readiness

There is no live outside provider. Before activation, verify the PDF extraction library against approved synthetic text-based PDFs and confirm scanned/encrypted/corrupt files are rejected honestly. Verify literal matching, excerpt escaping and export retry behavior. Any future OCR, AI review or external document service needs a new ADR, privacy review, integration contract and scope/price decision.

## Environment separation

Use separate synthetic development, staging and production databases and storage prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and reviewer session.
- `CONTRACT_STORAGE_DIR` or `CONTRACT_BUCKET`, `CONTRACT_MAX_BYTES`, `CONTRACT_MAX_PAGES=30`, `PASTED_TEXT_MAX_CHARS` — private intake and approved limits.
- `CHECKLIST_VERSION`, `EXCERPT_MAX_CHARS`, `EXPORT_FORMAT` — reproducible review configuration.
- `EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`, `EXPORT_RETENTION_DAYS` — private checklist export and retention.
- `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — recovery baseline and sanitized logging.

Never commit real contracts, extracted text, reviewer credentials or session secrets. Use synthetic contracts until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js, the PDF library and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network and storage access.
3. Deploy staging with `npm run start` behind HTTPS. Run F1–F4 smoke and failure cases: over-limit/scanned/encrypted/corrupt PDF, invalid checklist, missing phrase, unauthorized export and failed export.
4. Verify hand-checked literal matches and surrounding excerpts for a synthetic contract/checklist version. Confirm the same contract/checklist version is idempotent, a new version requires re-check, and exports carry the not-legal-advice disclaimer.
5. Deploy production only after client approval. Record version, migration, checklist version and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client reviewer/owner owns contract retention and the client technical contact owns database/storage backups. Proposed baseline until CL-05/CL-06 close: daily encrypted PostgreSQL and private-document backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Contract/checklist/export retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe extraction failures, over-limit uploads, match/check failures, export failures, storage growth, database health and backup age. Alert through one client-approved channel without contract text or secrets. No external per-document provider cost exists; hosting/storage spend remains under the client-approved cap.

## Minimal incident runbook

- **Incorrect extraction/match:** stop review/export, preserve contract/checklist versions, obtain reviewer correction and identify affected findings; never present a match as legal interpretation.
- **Contract exposure:** revoke affected sessions/storage access, stop public sharing, preserve sanitized evidence and notify the client owner under the approved response process.
- **Bad deploy/migration:** stop writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.
- **Storage/database outage:** keep contracts unreviewed/unexported, preserve retryable state and reconcile export IDs after recovery.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
