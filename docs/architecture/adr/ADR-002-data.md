# ADR-002 — PostgreSQL and private contract storage

- **Status:** Accepted
- **Context:** Contracts, checklist versions, findings and exports must be reproducible and private. Re-running the same version must not duplicate findings.
- **Decision:** Use PostgreSQL for `Contract`, `Checklist`, `ChecklistItem`, `Finding`, `ExportBatch` and `AuditEntry`. Store uploaded PDFs privately by key, extracted text in the database, and contract/checklist versions with each finding/export. Enforce unique contract + checklist version + phrase for findings and unique export IDs.
- **Consequences:** Results can be reproduced and old exports remain auditable. The client must approve retention and file limits. Exact indexes/constraints are set after CL-01 to CL-05 close.
