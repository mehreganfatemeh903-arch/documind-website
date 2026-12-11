# DocuMind Website

A bilingual (Persian/English), responsive static product website with an interactive demo powered by synthetic sample documents and predefined answers.

## Contents
- `index.html` — page structure, product information, demo, and contact form
- `styles.css` — responsive styling
- `app.js` — language switching, demo scenarios, and contact-form submission
- `_headers` and `_redirects` — basic static-host configuration

## Run locally
Open `index.html` in a browser, or run a static server:
```powershell
py -m http.server 8080
```

## Contact form and inquiry storage
- The contact form submits to the independent Cloudflare Worker endpoint:
  `https://documind-inquiry-service.mehreganfatemeh903.workers.dev/api/contact`
- Valid inquiries are stored in the Cloudflare D1 database named `documind-inquiries-db`.
- Name, email, and message are required. User consent is also required by the form interface.
- Contact details are personal data. Before public use, publish a privacy notice and ensure the consent wording matches the actual collection and retention practices.
- The website does not expose a public endpoint for reading submitted inquiries. Access stored records only through an authorized, secured administrative path.
- The inquiry Worker should allow only the real website origin through CORS. If a separate preview hostname is used, configure its origin deliberately before testing.

## Privacy and retention
- `privacy.html` publishes the bilingual contact-form privacy notice.
- Stated policy: retain inquiries for no longer than 90 days; access/correction/deletion requests go to `mehreganfatemeh903@gmail.com`, with a 30-day response target.
- This notice alone does not perform automatic deletion. Retention enforcement and operational deletion must be implemented and verified in the inquiry Worker and D1; do not claim automated deletion until then.

## Demo and integration scope
- The interactive demo uses predefined answers and synthetic sample documents; it is not a live demonstration of the DocuMind processing engine.
- The website is not connected to DocuMind document-processing APIs, customer files, or customer workspaces. Only the contact form is connected to the inquiry service.
- This implementation alone does not guarantee complete spam protection or independent security certification. Complete rate limiting and abuse monitoring before a public marketing campaign.

## Before public launch
Review the business contact details, terms of use, privacy notice, and final brand information. Never place secrets, private API credentials, or real customer documents in this public repository.

## Product claims
Describe DocuMind as available for evaluation and controlled deployment in a customer's dedicated infrastructure. Do not claim independent security certification, 100% accuracy, or general public-SaaS readiness.
