---
api_specs:
- filename: saka-run-account-api-openapi.yml
  format: yaml
  label: saka-run Account API
  slug: saka-run-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saka-run/openapi/saka-run-account-api-openapi.yml
- filename: saka-run-data-api-openapi.yml
  format: yaml
  label: saka-run Data API
  slug: saka-run-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saka-run/openapi/saka-run-data-api-openapi.yml
- filename: saka-run-sandbox-api-openapi.yml
  format: yaml
  label: saka-run Sandbox API
  slug: saka-run-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saka-run/openapi/saka-run-sandbox-api-openapi.yml
claim_count: 19
description: ''
doc:
  data_categories:
  - category: identifying
    text: Account information includes your email address, WorkOS user/session identifiers, sign-in state, and agent-spending permission.
  - category: financial
    text: Transaction information includes top-ups, payment-provider references, balances, quotes, purchased record identifiers, receipts, refunds, and disputes.
  - category: device
    text: Hosting and security systems may process IP addresses, request paths, timestamps, and operational logs.
  - category: behavioral
    text: With your permission, Google Analytics measures page visits and selected actions including sign-in clicks, prompt copies, quotes and checkout attempts.
  - category: professional
    text: The separate business dataset contains business identities, locations, industry classifications, available business contact details, observation dates, and source attribution.
  deletion:
    route: email privacy request
    text: A request to close an account or delete information is reviewed manually; some records may need to remain for these purposes.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: authenticate users and provide requested data
    text: We process information to authenticate users, provide requested data, operate balances, reconcile payments, prevent misuse, answer support requests, and meet legal obligations.
  - purpose: affiliate tracking with consent
    text: With your consent, Rewardful processes referral identifiers, referring links and visit information (including network/device information sent by your browser).
  - purpose: analytics with permission
    text: With your permission, Google Analytics measures page visits and selected actions including sign-in clicks, prompt copies, quotes and checkout attempts.
  residency:
  - region: unstated
    text: Provider processing may occur outside your state or country.
  retention:
  - period: null
    scope: account and transaction records
    text: We keep account and transaction records while needed to provide access, preserve purchased receipts, reconcile balances, resolve disputes, prevent fraud, and meet legal recordkeeping duties.
  - period: up to 180 days
    scope: analytics cookies
    text: Analytics cookies last up to 180 days.
  - period: null
    scope: deletion
    text: This release does not promise automatic account deletion or a fixed financial-record deletion date.
  rights:
  - right: access, correction, deletion, objection
    text: Contact [email protected] for access, correction, deletion, or an objection to distribution; you do not need a paid account to request review.
  - right: restriction of business record
    text: Anyone may request correction, removal, or restriction of a business record by supplying the record/source URL and enough context to locate it.
  - right: complain to regulator
    text: You may complain to your local privacy regulator.
  role:
    text: 'Sire Run, Inc., 584 Castro St Suite #4211 San Francisco, CA 94114, operates Saka.'
    value: controller
  sale_or_sharing:
    stance: allowed
    text: Approved business records and eligible published emails are sold to customers through API, MCP, and exports.
  subprocessors:
    text: WorkOS provides authentication, Stripe processes payments, UpCloud hosts the service, and Cloudflare provides network delivery and protection.
    url: null
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: saka-run
provenance_date: '2026-11-10'
provider_name: saka-run
provider_slug: saka-run
slug: saka-run-privacy-policy
source_date: '2026-11-10'
source_filename: saka-run-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://saka.run/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: saka-run\naid: saka-run\nurl: https://saka.run/privacy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: controller\n  text: 'Sire Run, Inc., 584 Castro St Suite #4211 San Francisco, CA 94114, operates Saka.'\ndata_categories:\n- category: identifying\n  text: Account information includes your email address, WorkOS user/session identifiers, sign-in state, and agent-spending\n    permission.\n- category: financial\n  text: Transaction information includes top-ups, payment-provider references, balances, quotes, purchased record\n    identifiers, receipts, refunds, and disputes.\n- category: device\n  text: Hosting\
  \ and security systems may process IP addresses, request paths, timestamps, and operational logs.\n- category: behavioral\n  text: With your permission, Google Analytics measures page visits and selected actions including sign-in clicks,\n    prompt copies, quotes and checkout attempts.\n- category: professional\n  text: The separate business dataset contains business identities, locations, industry classifications, available\n    business contact details, observation dates, and source attribution.\npurposes:\n- purpose: authenticate users and provide requested data\n  text: We process information to authenticate users, provide requested data, operate balances, reconcile payments,\n    prevent misuse, answer support requests, and meet legal obligations.\n- purpose: affiliate tracking with consent\n  text: With your consent, Rewardful processes referral identifiers, referring links and visit information (including\n    network/device information sent by your browser).\n- purpose: analytics\
  \ with permission\n  text: With your permission, Google Analytics measures page visits and selected actions including sign-in clicks,\n    prompt copies, quotes and checkout attempts.\nretention:\n- scope: account and transaction records\n  period: null\n  text: We keep account and transaction records while needed to provide access, preserve purchased receipts, reconcile\n    balances, resolve disputes, prevent fraud, and meet legal recordkeeping duties.\n- scope: analytics cookies\n  period: up to 180 days\n  text: Analytics cookies last up to 180 days.\n- scope: deletion\n  period: null\n  text: This release does not promise automatic account deletion or a fixed financial-record deletion date.\nresidency:\n- region: unstated\n  text: Provider processing may occur outside your state or country.\ntransfers: []\nsubprocessors:\n  url: null\n  text: WorkOS provides authentication, Stripe processes payments, UpCloud hosts the service, and Cloudflare provides\n    network delivery and protection.\n\
  dpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: email privacy request\n  text: A request to close an account or delete information is reviewed manually; some records may need to remain\n    for these purposes.\nrights:\n- right: access, correction, deletion, objection\n  text: Contact [email protected] for access, correction, deletion, or an objection to distribution; you do not\n    need a paid account to request review.\n- right: restriction of business record\n  text: Anyone may request correction, removal, or restriction of a business record by supplying the record/source\n    URL and enough context to locate it.\n- right: complain to regulator\n  text: You may complain to your local privacy regulator.\nsale_or_sharing:\n  stance: allowed\n  text: Approved business records and eligible published emails are sold to customers through API, MCP, and exports.\n"
source_yaml_url: https://artifacts.apis.io/saka-run/privacy/saka-run-privacy-policy.yml
stated_fields:
- role
- data_categories
- purposes
- retention
- residency
- subprocessors
- deletion
- rights
- sale_or_sharing
summary_line: 19 quoted statements, read from saka-run's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Data
- Prospecting
- Marketing
- Software-as-a-Service
---
