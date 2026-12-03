# Product requirements — ClauseCheck

Status: proposed for client confirmation. Budget envelope: ₹32,500. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

SMBs want a first pass showing whether agreed phrases are present before paying a lawyer to read the file. The buyer is a startup founder or legal consultant; the buyer pays the studio **₹32,500** and pays hosting/storage directly. Today the reviewer manually searches a PDF/pasted contract for required and watch-word phrases and copies excerpts into a checklist. The job is to upload one text-based PDF or paste text, run a literal checklist and export found/missing results with surrounding sentences. The buyer can show counsel a review checklist and the exact matched text.

## Users and intended result

- **Reviewer/operator:** the only human role. Uploads/pastes contracts, manages checklist phrases/kinds, runs checks, reviews findings and exports.
- **Worker/service:** extracts text and computes literal matches/excerpts; cannot change the checklist, interpret legal meaning or export.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Upload one text-based PDF or paste contract text, up to 30 pages; scanned/encrypted/corrupt files are rejected honestly.
2. **F2:** Run a versioned checklist of phrases marked required or watch-word using trimmed literal case-insensitive matching.
3. **F3:** Show found or missing for each phrase, with a bounded surrounding sentence/excerpt when found; missing means “phrase not found”.
4. **F4:** Export the checklist with phrase/kind/status/excerpt, contract/checklist versions, timestamp and not-legal-advice disclaimer.

## Main user journey

The reviewer uploads/pastes a contract and configures required/watch phrases. The worker extracts text and computes literal matches and excerpts. The reviewer checks found/missing results and exports the checklist. Editing the contract or checklist creates a version and requires re-check. No model review, OCR or legal opinion occurs.

Domain lifecycle proposal: `uploaded → checked → reviewed → exported`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove the 30-page/file limits, scanned/encrypted/corrupt rejection, literal matching, required versus watch semantics, excerpt safety and export retry behavior.
- Prove the same contract/checklist version is idempotent and worker/anonymous cannot change checklists or access another reviewer's contracts.
- No model review, legal-validity guarantee, autonomous negotiation, jurisdiction-complete advice or scanned OCR claim. Agree numeric targets using representative synthetic contracts before acceptance.

## Dependencies and launch constraints

- The client supplies page/file-size limits, literal matching, required versus watch-word semantics, excerpt length, export format and scanned-PDF rejection behavior (`PILOT_SPEC.md` §3).
- One reviewer/operator, one document per check, up to 30 pages, one checklist and one production environment.
- Contract text stays in the application database. A match is literal and case-insensitive; a missing phrase does not prove the idea is absent in other words.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged reviewer access, private contract storage, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable checklist screens. Baseline workload is one reviewer/30-page document, not a legal-AI platform. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. CL-01 through CL-06 are unresolved build/acceptance blockers; CL-07 is a commercial gate.
