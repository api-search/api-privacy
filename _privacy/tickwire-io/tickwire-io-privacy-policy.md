---
api_specs:
- filename: tickwire-io-openapi.yml
  format: yaml
  label: Tickwire API
  slug: tickwire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickwire-io/openapi/tickwire-io-openapi.yml
claim_count: 24
description: ''
doc:
  data_categories:
  - category: identifying
    text: Your name, email and company
  - category: financial
    text: Payment card details
  - category: communication
    text: 'Status page email alerts: your email address'
  - category: device
    text: API request logs (IP address, path, status, timing; secrets redacted)
  - category: financial
    text: Broker login, server and password
  - category: financial
    text: Trading data (balances, positions, orders, deals, prices)
  deletion:
    route: Email hello@tickwire.io to close the whole account; trading accounts, API keys, webhooks and team members can be deleted in the dashboard
    text: There is no button yet to close your whole Tickwire account. To close it, the account owner emails hello@tickwire.io . We close it within one month and tell you when it’s done.
  dpa:
    available: true
    text: 'A data processing agreement for business customers is available on request: email hello@tickwire.io .'
    url: null
  purposes:
  - purpose: Running account, billing, support
    text: Running your account, billing, support
  - purpose: Providing the API
    text: Providing the API
  - purpose: Security, dispute handling, incident investigation
    text: Security, dispute handling, investigating incidents
  - purpose: Paying affiliates, handling refunds
    text: Paying affiliates, handling refunds
  residency:
  - region: EU
    text: Contabo GmbH and Hetzner Online GmbH for the MetaTrader terminals and dedicated IPs (EU)
  retention:
  - period: 6 years
    scope: Account data
    text: While your account is open, then 6 years for tax records
  - period: 1 year
    scope: Audit log
    text: Audit log (time, actor, reason, request, outcome) Security, dispute handling, investigating incidents 1 year.
  - period: null
    scope: API request logs
    text: API request logs (IP address, path, status, timing; secrets redacted)
  - period: null
    scope: Webhook delivery log
    text: Webhook delivery log (each event we sent to your endpoint, each attempt and the answer it got)
  - period: 24 months
    scope: Dedicated IP ownership history
    text: 24 months after the IP is cancelled.
  - period: Until you unsubscribe
    scope: Status page email alerts
    text: Until you unsubscribe. An address that is never confirmed is deleted after 48 hours
  rights:
  - right: Access copy
    text: You can ask for a copy of your data, a correction, deletion, or a restriction of processing
  - right: Object
    text: you can object to processing based on legitimate interests
  - right: Complain to authority
    text: You can also complain to your data protection authority.
  role:
    text: The controller is Tickwire Labs, Ibadan, Oyo State, Nigeria.
    value: controller
  sale_or_sharing:
    stance: unstated
    text: null
  subprocessors:
    text: Processors Contabo GmbH and Hetzner Online GmbH for the MetaTrader terminals and dedicated IPs (EU); Fly.io for our API services and database; Google (Firebase) for this website and for dashboard sign-in; Resend for the emails we send you
    url: null
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Tickwire
provenance_date: '2026-11-10'
provider_name: Tickwire
provider_slug: tickwire-io
slug: tickwire-io-privacy-policy
source_date: '2026-11-10'
source_filename: tickwire-io-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://tickwire.io/legal/privacy/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Tickwire\naid: tickwire-io\nurl: https://tickwire.io/legal/privacy/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: controller\n  text: The controller is Tickwire Labs, Ibadan, Oyo State, Nigeria.\ndata_categories:\n- category: identifying\n  text: Your name, email and company\n- category: financial\n  text: Payment card details\n- category: communication\n  text: 'Status page email alerts: your email address'\n- category: device\n  text: API request logs (IP address, path, status, timing; secrets redacted)\n- category: financial\n  text: Broker login, server and password\n- category: financial\n  text: Trading\
  \ data (balances, positions, orders, deals, prices)\npurposes:\n- purpose: Running account, billing, support\n  text: Running your account, billing, support\n- purpose: Providing the API\n  text: Providing the API\n- purpose: Security, dispute handling, incident investigation\n  text: Security, dispute handling, investigating incidents\n- purpose: Paying affiliates, handling refunds\n  text: Paying affiliates, handling refunds\nretention:\n- scope: Account data\n  period: 6 years\n  text: While your account is open, then 6 years for tax records\n- scope: Audit log\n  period: 1 year\n  text: Audit log (time, actor, reason, request, outcome) Security, dispute handling, investigating incidents 1\n    year.\n- scope: API request logs\n  period: null\n  text: API request logs (IP address, path, status, timing; secrets redacted)\n- scope: Webhook delivery log\n  period: null\n  text: Webhook delivery log (each event we sent to your endpoint, each attempt and the answer it got)\n- scope: Dedicated\
  \ IP ownership history\n  period: 24 months\n  text: 24 months after the IP is cancelled.\n- scope: Status page email alerts\n  period: Until you unsubscribe\n  text: Until you unsubscribe. An address that is never confirmed is deleted after 48 hours\nresidency:\n- region: EU\n  text: Contabo GmbH and Hetzner Online GmbH for the MetaTrader terminals and dedicated IPs (EU)\ntransfers: []\nsubprocessors:\n  url: null\n  text: Processors Contabo GmbH and Hetzner Online GmbH for the MetaTrader terminals and dedicated IPs (EU); Fly.io\n    for our API services and database; Google (Firebase) for this website and for dashboard sign-in; Resend for\n    the emails we send you\ndpa:\n  available: true\n  url: null\n  text: 'A data processing agreement for business customers is available on request: email hello@tickwire.io .'\ndeletion:\n  route: Email hello@tickwire.io to close the whole account; trading accounts, API keys, webhooks and team members\n    can be deleted in the dashboard\n  text:\
  \ There is no button yet to close your whole Tickwire account. To close it, the account owner emails hello@tickwire.io\n    . We close it within one month and tell you when it’s done.\nrights:\n- right: Access copy\n  text: You can ask for a copy of your data, a correction, deletion, or a restriction of processing\n- right: Object\n  text: you can object to processing based on legitimate interests\n- right: Complain to authority\n  text: You can also complain to your data protection authority.\nsale_or_sharing:\n  stance: unstated\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/tickwire-io/privacy/tickwire-io-privacy-policy.yml
stated_fields:
- role
- data_categories
- purposes
- retention
- residency
- subprocessors
- dpa
- deletion
- rights
summary_line: 24 quoted statements, read from Tickwire's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Finance
- Trading
- Meta Trader
---
