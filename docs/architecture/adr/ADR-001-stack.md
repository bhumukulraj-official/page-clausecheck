# ADR-001 — Next.js full-stack application with library-based PDF extraction

- **Status:** Accepted
- **Context:** ClauseCheck needs one reviewer UI for upload/paste, checklist, findings and export. PDF text extraction is a library concern, not a live provider, and no AI/legal model is in scope.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and a maintained PDF text-extraction library. Perform literal matching in server-side code. Do not add OCR, an LLM or an external document service.
- **Consequences:** One deployment fits ₹32,500 and contract text stays in the application database. The client must approve runtime/library compatibility and the 30-page limit. Scanned OCR or model review requires a new ADR and scope/price review.
