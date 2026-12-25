# Public deployment — AP Service Code Assistant

## Before publication
1. Obtain hospital/department authorization to publish the directory and prices.
2. Validate every service entry against AP2569; see VALIDATION_REQUIRED.md.
3. Replace the provisional notice and remove the `noindex` meta tag ONLY after approval.
4. Confirm an institutional contact and publication date. Never enter patient data.

## Cloudflare Pages (Direct Upload)
1. Sign into the approved Cloudflare account.
2. In Workers & Pages create a Pages project using Direct Upload.
3. Upload the contents of this ZIP with `index.html` at the website root.
4. Verify the assigned HTTPS pages.dev URL, search for CK7 and Cytokeratin 7, multi-item searches, IHC calculator, mobile layout, and missing prices.
5. Ask hospital IT to configure a custom domain if desired.

## Manual updates
1. Edit `services.json` (UTF-8 JSON array), retaining keys: code, name, category, general, special, premium, tat, source_page.
2. For consistent offline fallback, also replace the embedded DATA array in index.html.
3. Check JSON syntax and review changes against the signed-off manual.
4. Save a dated copy of the previous deployment ZIP.
5. Redeploy the updated files to the same Pages project. Test the live site using a private browser window.
6. Roll back by redeploying the previous validated ZIP if an error is found.

## Limitations
This is a static, rule-based directory, not a connected GPT or patient-facing clinical system. There is no authentication, audit trail, or automatic update mechanism. The hosting service may keep ordinary access logs. The catalog is publicly downloadable by anyone who can access the site.
