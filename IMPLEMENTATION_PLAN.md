# AP Service Code Assistant — Website-only implementation plan

## Delivered proof of concept
- Standalone `index.html` that opens in modern browsers without installing dependencies.
- Thai search by service code and test name; 16 verified sample entries transcribed from AP2569.
- IHC marker selection and three-tier cost calculation; copy selected markers.
- Thai question-and-answer interface using deterministic database lookup (not generative AI).
- `services.csv` and `services.json` for future import and validation.

## How to run
Open `index.html` directly in Chrome, Edge, Safari or Firefox. No server or Internet connection is required. For local hosting, run `python -m http.server 8000` in this directory and open `http://localhost:8000`.

## Production implementation roadmap
1. **Source inventory (week 1):** Extract all AP2569 tables; preserve source page, service code, category, specimen, price by clinic, turnaround time, restrictions, effective date and version.
2. **Validation (week 1–2):** Have two designated laboratory staff independently check all imported entries against the official PDF; resolve discrepancies and sign off. Treat the PDF as the source of truth; do not infer missing prices or codes.
3. **Website development (week 2–3):** Replace embedded seed data with versioned JSON or a read-only API, add category filters, aliases, package composition, source-page links, search analytics without patient identifiers, accessible responsive design and downloadable results.
4. **Governance (week 3):** Assign data owner and backup; establish change-control workflow, approval date, publication log and rollback procedure. Show last verified date and warning on outdated records.
5. **Security and acceptance (week 3–4):** Host on an approved hospital domain via HTTPS; avoid patient-identifiable data collection, enforce security headers, test accessibility and mobile devices, validate representative codes and fee calculations with registration personnel.
6. **Pilot and launch (week 4):** Pilot with selected departments; log wrong/missing codes through a controlled feedback form; obtain service owner approval before institution-wide rollout.

## Acceptance criteria
- Every displayed code, price and package is traceable to a specific AP2569 source row.
- Unmatched searches say 'not found' rather than inventing a service code.
- Totals equal the sum of individual marker prices for each clinic category.
- Site is usable on desktop and mobile and does not require ChatGPT or LINE accounts.
- No patient-identifiable information is stored or transmitted.

## Known limitations
This initial build includes only 16 sample records, not the full AP2569 catalog. The chat interface is a rule-based search assistant, not a generative AI chatbot. No LINE integration, login, database server or live deployment is included. Pricing and TAT should be reverified before operational use.
