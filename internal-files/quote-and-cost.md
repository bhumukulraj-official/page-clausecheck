# Cost — ClauseCheck

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹32,500
- Total in paise for payment APIs: 3250000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹6,500 | 650000 |
| Implement the approved pilot workflow | ₹17,875 | 1787500 |
| Acceptance tests and defect corrections | ₹4,875 | 487500 |
| Deployment instructions and handover | ₹3,250 | 325000 |
| **Total** | **₹32,500** | **3250000** |

## Payment schedule
- Advance, on accepted quote: ₹16,250 (1625000 paise)
- Final, on the agreed review gate: ₹16,250 (1625000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Model review, legal validity guarantees, autonomous negotiation, jurisdiction-complete advice, scanned OCR. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| CL-01 page/file-size/pasted-text limits | Client reviewer + Studio lead | Open — blocker | M1; blocks intake |
| CL-02 literal matching and required/watch semantics | Client reviewer | Open — blocker | M1; blocks checklist |
| CL-03 excerpt length and safe highlighting | Client reviewer + Studio lead | Open — blocker | M1; blocks findings |
| CL-04 scanned/encrypted/corrupt PDF rejection | Client reviewer + Studio lead | Open — blocker | M1; blocks intake |
| CL-05 export format/fields/disclaimer/retention | Client reviewer | Open — blocker | M2; blocks export |
| CL-06 synthetic contracts, acceptance signatory and retention | Client owner | Open — blocker | M2/M3; blocks acceptance |
| CL-07 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
