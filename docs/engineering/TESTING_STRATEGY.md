# Testing and acceptance — ClauseCheck

Status: **cases defined; execution not yet recorded**. Use approved synthetic contracts and checklists. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| CL-F1-P / CL-F1-F | PDF/paste intake | **Pass:** a text-based PDF within page/size limits or valid pasted text creates a private contract with extracted text/page count. | **Fail:** scanned/image-only, encrypted, corrupt, oversize or over-page PDF is rejected with a clear message and no checkable contract; anonymous/cross-business access is denied. |
| CL-F2-P / CL-F2-F | Literal checklist | **Pass:** required and watch phrases produce the expected found/missing statuses and match counts under literal case-insensitive matching. | **Fail:** empty/overlong phrase or check failure leaves the contract unreviewed; no stemming/synonym/regex match occurs; worker cannot edit checklist; cross-business run is denied. |
| CL-F3-P / CL-F3-F | Excerpts | **Pass:** each found phrase shows the approved surrounding sentence/excerpt with a safe highlight; missing is labelled “phrase not found”. | **Fail:** excerpt failure does not fabricate text; output is escaped and length-limited; no claim that a missing phrase proves the idea absent; cross-business findings are denied. |
| CL-F4-P / CL-F4-F | Export | **Pass:** the approved export contains phrase/kind/status/excerpt, contract/checklist versions, timestamp and not-legal-advice disclaimer. | **Fail:** empty findings is a true empty state; export failure is retryable and leaves findings unchanged; anonymous/cross-business export is denied; formula cells are escaped where applicable. |

## State, matching and version checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including failed extraction, re-check after edits and failed export.
- Test case-insensitive literal matches, punctuation/whitespace boundaries, required versus watch-word labels, excerpt boundaries and long phrases.
- Re-run the same contract/checklist version and confirm no duplicate findings; a new version preserves prior export evidence.

## Security and operational checks

- Anonymous/cross-business users cannot read contracts, checklists, findings or exports; worker cannot change checklist or export.
- Contract text/PDFs are private and absent from logs/public URLs; retention and file limits are verified.
- Staging smoke, backup restore and one representative contract/checklist/finding/export verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, misleading-legal-claim or data-loss defect is accepted. The reviewer/client owner approves F1–F4, matching/excerpt/export policy and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Matching evidence | Contract/checklist versions, phrase/kind, expected vs actual status and excerpt |
| Export evidence | Export ID, format/fields, disclaimer and retry result |
| Handover | Accepted limitations, retention owner and client signatory |
