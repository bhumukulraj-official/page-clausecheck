# ADR-003 — Single-reviewer authorization

- **Status:** Accepted
- **Context:** The pilot has one reviewer/operator and no public sharing or client portal. Contract text is confidential.
- **Decision:** Use one maintained operator authentication mechanism with secure sessions and business-scoped authorization. Worker may extract/match but cannot change the checklist or export. Every contract, checklist, finding and export query checks business ownership; anonymous access is denied.
- **Consequences:** No public links or multi-user roles are built. The client must own operator offboarding and retention. Multi-reviewer or client-sharing features need a new ADR and price.
