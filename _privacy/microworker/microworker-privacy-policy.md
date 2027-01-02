---
api_specs:
- filename: microworker-account-api-openapi.yml
  format: yaml
  label: Microworker Account API
  slug: microworker-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-account-api-openapi.yml
- filename: microworker-live-tasks-api-openapi.yml
  format: yaml
  label: Microworker Live tasks API
  slug: microworker-live-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-live-tasks-api-openapi.yml
- filename: microworker-money-api-openapi.yml
  format: yaml
  label: Microworker Money API
  slug: microworker-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-money-api-openapi.yml
- filename: microworker-orders-api-openapi.yml
  format: yaml
  label: Microworker Orders API
  slug: microworker-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-orders-api-openapi.yml
- filename: microworker-pricing-api-openapi.yml
  format: yaml
  label: Microworker Pricing API
  slug: microworker-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-pricing-api-openapi.yml
- filename: microworker-review-api-openapi.yml
  format: yaml
  label: Microworker Review API
  slug: microworker-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-review-api-openapi.yml
- filename: microworker-tasks-api-openapi.yml
  format: yaml
  label: Microworker Tasks API
  slug: microworker-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-tasks-api-openapi.yml
- filename: microworker-webhook-events-api-openapi.yml
  format: yaml
  label: Microworker Webhook events API
  slug: microworker-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-webhook-events-api-openapi.yml
- filename: microworker-webhooks-api-openapi.yml
  format: yaml
  label: Microworker Webhooks API
  slug: microworker-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microworker/openapi/microworker-webhooks-api-openapi.yml
claim_count: 24
description: ''
doc:
  data_categories:
  - category: identifying
    text: 'Marketplace accounts: your display name, email, country, the tasks you post or complete, your in-app balance, and the crypto withdrawal address you enter when cashing out.'
  - category: contact
    text: your email address and that correspondence
  - category: financial
    text: the name, address, tax ID and billing email you add in Settings are printed on the receipts for the money you add and the plans you pay
  - category: location
    text: We use the country of your connection to suggest a language and show the tasks open to you
  - category: device
    text: 'Device identifier: a random identifier that we create and keep in a first-party cookie ( pw_did ) in the browser you use Microworker in.'
  - category: behavioral
    text: 'Usage information: what you do on Microworker, such as the tasks you open, claim, post and fund, what you search for on the task board'
  - category: communication
    text: If you link a Telegram account — for alerts, for support, or to do group-join tasks — we store your Telegram ID and username
  - category: biometric
    text: keep a small fingerprint of each screenshot (a checksum and a tiny greyscale copy) for that purpose
  deletion:
    route: email privacy contact or account closure
    text: To exercise any right, email [email protected] and we will respond within a reasonable time.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: operate marketplace and process payments
    text: To operate the marketplace and process task payments and crypto payouts
  - purpose: prevent fraud and abuse
    text: to prevent fraud and abuse — including one person running several accounts — and keep the platform safe
  - purpose: matching work
    text: if you filled in your skills and assets, to show you matching work first and the tasks that are only for workers like you
  - purpose: support and product updates
    text: to respond to your support requests and, if you opted in, send occasional product updates
  - purpose: legal obligations
    text: and to meet our legal obligations
  retention:
  - period: until you ask us to remove it
    scope: account data
    text: Account data is kept while your account is open and until you ask us to remove it.
  - period: about 13 months
    scope: usage information
    text: Usage information is deleted after about 13 months
  - period: 120 days
    scope: activity on task pages
    text: and activity on task pages after 120 days
  - period: 30 days
    scope: technical error reports
    text: Our own servers keep these reports for 30 days to find and fix problems.
  rights:
  - right: access, correct, delete, export
    text: you may have the right to access, correct, delete, or export your personal data
  - right: object or restrict processing
    text: to object to or restrict certain processing
  - right: withdraw consent
    text: to withdraw consent at any time
  - right: complain to data-protection authority
    text: you have the right to complain to your local data-protection authority
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: prohibited
    text: We do not sell your personal data.
  subprocessors:
    text: null
    url: null
  transfers:
  - mechanism: other
    text: These providers may process your data outside your country, including in the United States.
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Microworker
provenance_date: '2026-11-10'
provider_name: Microworker
provider_slug: microworker
slug: microworker-privacy-policy
source_date: '2026-11-10'
source_filename: microworker-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://microworker.app/privacy/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Microworker\naid: microworker\nurl: https://microworker.app/privacy/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: identifying\n  text: 'Marketplace accounts: your display name, email, country, the tasks you post or complete, your in-app balance,\n    and the crypto withdrawal address you enter when cashing out.'\n- category: contact\n  text: your email address and that correspondence\n- category: financial\n  text: the name, address, tax ID and billing email you add in Settings are printed on the receipts for the money\n    you add and the plans you pay\n\
  - category: location\n  text: We use the country of your connection to suggest a language and show the tasks open to you\n- category: device\n  text: 'Device identifier: a random identifier that we create and keep in a first-party cookie ( pw_did ) in the\n    browser you use Microworker in.'\n- category: behavioral\n  text: 'Usage information: what you do on Microworker, such as the tasks you open, claim, post and fund, what you\n    search for on the task board'\n- category: communication\n  text: If you link a Telegram account — for alerts, for support, or to do group-join tasks — we store your Telegram\n    ID and username\n- category: biometric\n  text: keep a small fingerprint of each screenshot (a checksum and a tiny greyscale copy) for that purpose\npurposes:\n- purpose: operate marketplace and process payments\n  text: To operate the marketplace and process task payments and crypto payouts\n- purpose: prevent fraud and abuse\n  text: to prevent fraud and abuse — including one\
  \ person running several accounts — and keep the platform safe\n- purpose: matching work\n  text: if you filled in your skills and assets, to show you matching work first and the tasks that are only for\n    workers like you\n- purpose: support and product updates\n  text: to respond to your support requests and, if you opted in, send occasional product updates\n- purpose: legal obligations\n  text: and to meet our legal obligations\nretention:\n- scope: account data\n  period: until you ask us to remove it\n  text: Account data is kept while your account is open and until you ask us to remove it.\n- scope: usage information\n  period: about 13 months\n  text: Usage information is deleted after about 13 months\n- scope: activity on task pages\n  period: 120 days\n  text: and activity on task pages after 120 days\n- scope: technical error reports\n  period: 30 days\n  text: Our own servers keep these reports for 30 days to find and fix problems.\nresidency: []\ntransfers:\n- mechanism:\
  \ other\n  text: These providers may process your data outside your country, including in the United States.\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: email privacy contact or account closure\n  text: To exercise any right, email [email protected] and we will respond within a reasonable time.\nrights:\n- right: access, correct, delete, export\n  text: you may have the right to access, correct, delete, or export your personal data\n- right: object or restrict processing\n  text: to object to or restrict certain processing\n- right: withdraw consent\n  text: to withdraw consent at any time\n- right: complain to data-protection authority\n  text: you have the right to complain to your local data-protection authority\nsale_or_sharing:\n  stance: prohibited\n  text: We do not sell your personal data.\n"
source_yaml_url: https://artifacts.apis.io/microworker/privacy/microworker-privacy-policy.yml
stated_fields:
- data_categories
- purposes
- retention
- transfers
- deletion
- rights
- sale_or_sharing
summary_line: 24 quoted statements, read from Microworker's own page on 2026-11-10.
synthetic: false
tags:
- Crowdsourcing
- Data Entry
- Gig Economy
- Marketplace
- Microtasks
- Social Media Engagement
- Surveys
- Testing
- Webhook
---
