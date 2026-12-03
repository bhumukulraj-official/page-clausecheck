# Handover — ClauseCheck

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹32,500 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for intake, literal checklist, findings/excerpts and export |
| Live/staging application | Not deployed | HTTPS URL, reviewer access owner and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Private contract/export storage | Not configured | Access policy, retention and reviewer-only download evidence |
| Providers and credentials | Not configured | Client-owned hosting/storage billing and rotated secrets; no OCR/LLM provider |
| Operational transfer | Not performed | Commands, backup owner, monitoring and incident runbook |
| Final client acceptance | Not recorded | Named reviewer/owner signatory and approval date |

## Product-specific artifacts to verify

- Synthetic text-based PDF and pasted-text intake with page/file/text limits and scanned/encrypted/corrupt rejection evidence.
- Versioned required/watch checklist and hand-checked literal match/missing results with safe surrounding excerpts.
- Re-check behavior: same contract/checklist version is idempotent; edited contract/checklist creates a new version and requires review.
- Export containing phrase/kind/status/excerpt, contract/checklist versions, timestamp and not-legal-advice disclaimer.
- Unauthorized export/access denial and failed-export retry evidence.

## Open integration/compliance gates

- CL-01: 30-page limit, file-size limit and pasted-text length — Client reviewer + Studio lead — **Open — blocker**.
- CL-02: literal case-insensitive matching and required versus watch-word semantics — Client reviewer — **Open — blocker**.
- CL-03: surrounding-sentence/excerpt length and safe highlighting — Client reviewer + Studio lead — **Open — blocker**.
- CL-04: scanned/encrypted/corrupt PDF rejection and retry behavior — Client reviewer + Studio lead — **Open — blocker**.
- CL-05: export format, fields, disclaimer and retention — Client reviewer — **Open — blocker**.
- CL-06: representative synthetic contracts, acceptance signatory and retention — Client owner — **Open — blocker**.
- CL-07: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, redacted `.env.example`, migrations, PDF-library version, checklist versions, synthetic fixtures, export samples and known limitations. Invite the client to its own hosting/storage rather than emailing passwords. Rotate temporary secrets and remove developer access only after the client verifies intake, matching, export and isolated restore. Confirm contract/checklist/export retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, fixture IDs, checklist version, hand-check results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed ClauseCheck pilot for one reviewer/legal consultant**. Do not call it built, legally validated or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed contracts, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm limits/matching/excerpts/export, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
