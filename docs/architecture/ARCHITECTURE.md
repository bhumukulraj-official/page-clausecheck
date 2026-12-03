# Architecture — ClauseCheck

Status: proposed minimal design for the ₹32,500 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with server-side domain modules and a PDF text-extraction library.** Modules: reviewer identity → PDF/pasted-text intake/private storage → text extraction → versioned required/watch checklist → literal matching/excerpts → review → checklist export → audit. Every mutation passes server-side validation and reviewer-scope authorization. No OCR, LLM, legal-analysis or external document-service module exists.

Data flow: text-based PDF/pasted text → extracted text → checklist version → literal findings/excerpts → reviewer → export. Extraction/matching/export are synchronous at the 30-page limit and idempotent by contract + checklist version. Scanned/failed PDFs remain uncheckable and visible.

## Conceptual data model and access

- `Contract(id,businessId,title,sourceKey,pastedText,extractedText,pageCount,version,status,failureReason)` — Reviewer read/create; Worker read/extract.
- `Checklist(id,businessId,version,status,createdBy)` and `ChecklistItem(id,checklistId,phrase,kind)` — Reviewer read/write; Worker read. Kind is `required` or `watch`.
- `Finding(id,contractId,checklistVersion,itemId,status,matchCount,excerpt,positions)` — Reviewer read; Worker create. Unique contract + checklist version + item.
- `ExportBatch(id,contractId,checklistVersion,exportNumber,format,status,fileKey,createdBy,createdAt)` — Reviewer read/create; Worker render. Unique export ID/number.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Reviewer read; service append. Redact contract text.

All entities carry stable IDs, business scope and created/updated timestamps. PDFs/source text are private. Findings/exports retain contract and checklist versions. Exact constraints/retention are implemented after CL-01 to CL-06 close.

## State flow and invariants

`uploaded → checked → reviewed → exported`

- Successful upload/extraction creates `uploaded`; failed/scanned extraction creates no checkable contract.
- Successful checklist run: `uploaded → checked`; invalid checklist/check failure leaves `uploaded` with retryable evidence.
- Reviewer marks review complete: `checked → reviewed`; editing checklist/contract creates a new version and requires re-check/re-review.
- Successful export: `reviewed → exported`; failed export leaves `reviewed` and a retryable export.
- Re-running the same contract/checklist version is idempotent and does not duplicate findings; a new version preserves prior export evidence.

Reject invalid transitions and stale versions. A failed extraction/export leaves the prior state unchanged and visible for retry.

## Security and privacy model

- Single-reviewer scope. Every contract, checklist, finding and export query checks reviewer ownership; anonymous access is denied.
- Use one maintained operator auth mechanism with secure sessions. Worker may extract/match but cannot change the checklist or export.
- Validate PDF type/page/size, pasted-text length, phrase entries and export fields; parameterize database access. Escape excerpts and spreadsheet formulas.
- Store PDFs privately and serve authorized downloads. Record audit for intake, checklist, check, export and denied attempts.
- Use synthetic contracts until production approval. Agree retention/backup and offboarding before real contract text.

## Product-specific safety / design decisions

- Not legal advice or a substitute for counsel.
- Contract text stays in the application database; no external AI/document provider receives it.
- Matching is literal and case-insensitive; no stemming, synonyms, regex or model interpretation.
- A missing phrase means “phrase not found”, not that the idea is absent in other words.
- Scanned/image-only PDFs are rejected; OCR is not included.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
