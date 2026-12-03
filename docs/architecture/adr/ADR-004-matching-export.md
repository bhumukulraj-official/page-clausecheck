# ADR-004 — Deterministic literal matching and synchronous export

- **Status:** Accepted
- **Context:** The pilot's value is a predictable first pass, not legal interpretation. A 30-page document and one checklist do not justify a queue or model pipeline.
- **Decision:** Run extraction and literal case-insensitive matching synchronously with explicit status. Use fixed phrase semantics (required/watch), approved excerpt boundaries and escaped highlights. Generate the approved CSV/JSON/PDF export synchronously with an export ID and version metadata. Re-running the same versions is idempotent.
- **Consequences:** Behavior is testable and no external AI provider receives contract text. Large documents, OCR, semantic/synonym matching or asynchronous bulk review require new scope and privacy review.
