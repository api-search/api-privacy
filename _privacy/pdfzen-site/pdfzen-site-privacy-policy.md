---
claim_count: 20
description: ''
doc:
  data_categories:
  - category: identifying
    text: Account data — your name, email, hashed password, workspace name, and the role you hold in each workspace.
  - category: other
    text: Service data — your templates, sample data, uploaded images, rendered PDFs, page-options, fonts you've selected, API keys (stored hashed), and webhook configuration.
  - category: behavioral
    text: Usage data — logs of API requests (timestamp, route, response status, latency, render count, byte size), credit-balance changes, top-up history, and limited diagnostic logs from the worker runtime.
  deletion:
    route: workspace settings
    text: Delete your workspace (and everything in it) from settings.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: service provision
    text: Provide the rendering, storage, and email-delivery services you request.
  - purpose: authentication and account protection
    text: Authenticate sign-ins and protect your account.
  - purpose: billing
    text: Bill you for credits used and notify you about low balance.
  - purpose: abuse and security investigation
    text: Investigate abuse, security incidents, and policy violations.
  - purpose: product improvement
    text: Improve product features (aggregated, never personally identifying).
  retention:
  - period: until you delete them
    scope: Account and workspace rows
    text: 'Account & workspace rows: until you delete them.'
  - period: 90 days
    scope: Render activity logs
    text: 'Render activity logs: 90 days, then aggregated.'
  - period: 7 years
    scope: Billing transactions
    text: 'Billing transactions: 7 years (tax / accounting requirements).'
  - period: 7 days
    scope: Diagnostic and error logs
    text: 'Diagnostic / error logs: 7 days, errors only.'
  rights:
  - right: access
    text: Access your data — most of it is visible in the dashboard (templates, documents, billing, members).
  - right: correction
    text: Correct your name, email, and workspace details from settings.
  - right: export
    text: Export stored PDFs from the Documents tab.
  - right: objection or restriction
    text: Object or restrict processing for any purpose other than providing the service.
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: prohibited
    text: We do not sell your data.
  subprocessors:
    text: Cloudflare — hosting, networking, storage, email routing.
    url: null
  transfers:
  - mechanism: SCC
    text: Our infrastructure provider maintains EU-compliant Standard Contractual Clauses; we rely on those for cross-border transfers from the EU/UK.
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: pdfzen-site
provenance_date: '2026-11-10'
provider_name: pdfzen-site
provider_slug: pdfzen-site
slug: pdfzen-site-privacy-policy
source_date: '2026-11-10'
source_filename: pdfzen-site-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://pdfzen.site/legal/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: pdfzen-site\naid: pdfzen-site\nurl: https://pdfzen.site/legal/privacy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: identifying\n  text: Account data — your name, email, hashed password, workspace name, and the role you hold in each workspace.\n- category: other\n  text: Service data — your templates, sample data, uploaded images, rendered PDFs, page-options, fonts you've selected,\n    API keys (stored hashed), and webhook configuration.\n- category: behavioral\n  text: Usage data — logs of API requests (timestamp, route, response status, latency, render\
  \ count, byte size),\n    credit-balance changes, top-up history, and limited diagnostic logs from the worker runtime.\npurposes:\n- purpose: service provision\n  text: Provide the rendering, storage, and email-delivery services you request.\n- purpose: authentication and account protection\n  text: Authenticate sign-ins and protect your account.\n- purpose: billing\n  text: Bill you for credits used and notify you about low balance.\n- purpose: abuse and security investigation\n  text: Investigate abuse, security incidents, and policy violations.\n- purpose: product improvement\n  text: Improve product features (aggregated, never personally identifying).\nretention:\n- scope: Account and workspace rows\n  period: until you delete them\n  text: 'Account & workspace rows: until you delete them.'\n- scope: Render activity logs\n  period: 90 days\n  text: 'Render activity logs: 90 days, then aggregated.'\n- scope: Billing transactions\n  period: 7 years\n  text: 'Billing transactions: 7 years\
  \ (tax / accounting requirements).'\n- scope: Diagnostic and error logs\n  period: 7 days\n  text: 'Diagnostic / error logs: 7 days, errors only.'\nresidency: []\ntransfers:\n- mechanism: SCC\n  text: Our infrastructure provider maintains EU-compliant Standard Contractual Clauses; we rely on those for cross-border\n    transfers from the EU/UK.\nsubprocessors:\n  url: null\n  text: Cloudflare — hosting, networking, storage, email routing.\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: workspace settings\n  text: Delete your workspace (and everything in it) from settings.\nrights:\n- right: access\n  text: Access your data — most of it is visible in the dashboard (templates, documents, billing, members).\n- right: correction\n  text: Correct your name, email, and workspace details from settings.\n- right: export\n  text: Export stored PDFs from the Documents tab.\n- right: objection or restriction\n  text: Object or restrict processing for any purpose other than\
  \ providing the service.\nsale_or_sharing:\n  stance: prohibited\n  text: We do not sell your data.\n"
source_yaml_url: https://artifacts.apis.io/pdfzen-site/privacy/pdfzen-site-privacy-policy.yml
stated_fields:
- data_categories
- purposes
- retention
- transfers
- subprocessors
- deletion
- rights
- sale_or_sharing
summary_line: 20 quoted statements, read from pdfzen-site's own page on 2026-11-10.
synthetic: false
tags:
- Company
- PDF
- Rendering
- HTML
---
