# Pilot specification — ClauseCheck

Status: **Proposed for client confirmation**. Price: **₹32,500**. Buyer: Startup / Legal Consultant. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

SMBs want a first pass showing whether agreed phrases are present before paying a lawyer to read the file. The buyer is a startup founder or legal consultant; the buyer pays the studio **₹32,500** and pays hosting/storage directly. Today the reviewer manually searches a PDF/pasted contract for required and watch-word phrases and copies excerpts into a checklist. The job is to upload one text-based PDF or paste text, run a literal checklist and export found/missing results with surrounding sentences. The buyer can show counsel a review checklist and the exact matched text. Success means F1–F4 pass on approved fixtures, scanned PDFs are rejected honestly, and no legal opinion or synonym/absence claim is made.

Current cost baseline to confirm before M1: documents reviewed per month, reviewer minutes per document, external counsel spend and rework caused by missed phrases. No numeric time or legal-cost saving is claimed.

### Constraints and assumptions

One reviewer/operator, one document per check, up to 30 pages, one checklist and one production environment. No model review, legal-validity guarantee, autonomous negotiation, jurisdiction-complete advice or scanned OCR. PDF extraction is a library, not a live provider. The client supplies page/file-size limits, literal case-insensitive matching, required versus watch-word semantics, excerpt length, export format and scanned-PDF rejection behavior.

## 2. FRD-level behavior

### Roles and permissions

- **Reviewer/operator:** the only human role. Uploads/pastes contracts, manages checklist phrases/kinds, runs checks, reviews findings and exports.
- **Worker/service:** extracts text and computes literal matches/excerpts; cannot change checklist, interpret legal meaning or export without operator action.
- **Anonymous/public:** no access to contracts, checklists, findings or exports.

### F1 — Upload text-based PDF or paste text

- **Actor:** Reviewer/operator.
- **Input:** one text-based PDF up to 30 pages or pasted contract text, plus optional title/version.
- **Output:** `Contract` in `uploaded` state with private source and extracted text/page count.
- **Validation:** PDF type/size/page limits, text presence and pasted-text length; scanned/image-only PDFs are rejected with a clear message.
- **Empty state:** no contract shows upload/paste actions and no checklist run.
- **Error state:** encrypted/corrupt/oversize/scanned PDF or failed extraction leaves no checkable contract and shows a retryable error.
- **Permission failure:** anonymous/cross-business upload/read is denied; worker cannot alter source text.

### F2 — Run required/watch-word checklist

- **Actor:** Reviewer configures; worker runs.
- **Input:** checklist phrases with kind `required` or `watch`, matching rule and contract text.
- **Output:** `Finding` per phrase with `found`/`missing`, match count and kind.
- **Validation:** non-empty/length-limited phrases, literal case-insensitive matching, no stemming/synonyms/regex; required and watch-word results are labelled separately.
- **Empty state:** no checklist phrases shows a configuration blocker and no run.
- **Error state:** invalid phrase or extraction/check failure leaves the contract unreviewed and shows a retryable error.
- **Permission failure:** worker cannot edit checklist; anonymous/cross-business run/read is denied.

### F3 — Show found/missing with surrounding sentence

- **Actor:** Reviewer views; worker extracts excerpt.
- **Input:** finding, match offsets and approved excerpt length.
- **Output:** found/missing status and, when found, the surrounding sentence/excerpt with the literal match highlighted safely.
- **Validation:** excerpt boundaries/length are enforced; output is escaped; missing means “phrase not found”, not “concept absent”.
- **Empty state:** no findings shows an empty result and the checklist configuration.
- **Error state:** excerpt extraction failure shows the finding status without a fabricated excerpt and remains retryable.
- **Permission failure:** anonymous/cross-business findings are denied; public sharing is not implied.

### F4 — Export checklist

- **Actor:** Reviewer/operator.
- **Input:** reviewed findings, checklist version, contract version and approved export format.
- **Output:** CSV/JSON/PDF export (format per CL-05) with phrase/kind/status/excerpt, contract/checklist versions, timestamp and a not-legal-advice disclaimer.
- **Validation:** only the reviewer's contract is exported; fields are bounded and formula-escaped where applicable; export is idempotent by export ID.
- **Empty state:** no findings produces a true empty export state.
- **Error state:** export failure is visible and retryable and does not alter findings.
- **Permission failure:** anonymous/cross-business export is denied.

### State and action rules

`uploaded → checked → reviewed → exported`

- Successful upload/extraction: creates `uploaded`; failed/scanned extraction creates no checkable contract.
- Successful checklist run: `uploaded → checked`; invalid checklist/check failure leaves `uploaded` with retryable evidence.
- Reviewer marks review complete: `checked → reviewed`; editing checklist/contract creates a new version and requires re-check/re-review.
- Successful export: `reviewed → exported`; failed export leaves `reviewed` and a retryable export.
- Re-running the same contract/checklist version is idempotent and does not duplicate findings; a new version preserves prior export evidence.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| CL-01 | 30-page limit, file-size limit and pasted-text length | Client reviewer + Studio lead | **Open — blocker** | M1; blocks F1 |
| CL-02 | Literal case-insensitive matching and required versus watch-word semantics | Client reviewer | **Open — blocker** | M1; blocks F2/F3 |
| CL-03 | Surrounding-sentence/excerpt length and safe highlighting | Client reviewer + Studio lead | **Open — blocker** | M1; blocks F3 |
| CL-04 | Scanned/encrypted/corrupt PDF rejection and retry behavior | Client reviewer + Studio lead | **Open — blocker** | M1; blocks F1 |
| CL-05 | Export format, fields, disclaimer and retention | Client reviewer | **Open — blocker** | M2; blocks F4 |
| CL-06 | Representative synthetic contracts, acceptance signatory and data retention | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| CL-07 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved limits, matching, excerpt, rejection, export and acceptance-owner items must be closed before a development prompt is treated as build-ready.
