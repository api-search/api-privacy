---
api_specs:
- filename: noveum-ai-openapi.yml
  format: yaml
  label: Noveum API
  slug: noveum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noveum-ai/openapi/noveum-ai-openapi.yml
claim_count: 21
description: ''
doc:
  data_categories:
  - category: identifying
    text: we collect your name, email address, optional profile image and username
  - category: financial
    text: we store a customer reference, subscription status, and purchase records, but we do not store full payment card numbers
  - category: device
    text: IP address, browser and device type, operating system, pages viewed, features used, referring URLs, session identifiers, and timestamps
  - category: communication
    text: call transcripts, recordings and recording links, phone numbers used for testing
  - category: behavioral
    text: LLM prompts and completions, tool calls and their results, retrieval queries and retrieved context
  deletion:
    route: Delete account in the product (Settings) or email privacy@noveum.ai
    text: You can also delete your account directly in the product (Settings), which initiates the deletions described in Section 7.
  dpa:
    available: true
    text: 'A Data Processing Addendum is available for business customers: contact support@noveum.ai .'
    url: null
  purposes:
  - purpose: provide and operate the Services
    text: provide, operate, secure, and maintain the Services
  - purpose: payments and subscriptions
    text: process payments, manage subscriptions and credits, and prevent fraud and abuse
  - purpose: support and communication
    text: respond to support requests and communicate with you about the Services
  residency:
  - region: United States
    text: We are a U.S. company and process data in the United States (primarily in AWS US regions).
  retention:
  - period: 90 days
    scope: Customer Content
    text: retained for up to 90 days by default so you can analyze recent activity, unless your plan or order specifies a different window
  - period: 30 days
    scope: Sessions
    text: 'Sessions : expire after 30 days.'
  - period: 12 months
    scope: Audit and security logs
    text: retained for up to 12 months unless a longer period is required for an investigation or by law
  rights:
  - right: access, correct, delete, export
    text: you may have rights to access, correct, delete, or export your personal information
  - right: opt out of selling or sharing
    text: the right to opt out of "selling" or "sharing" (including for targeted advertising)
  - right: lodge complaint with supervisory authority
    text: lodge a complaint with your local supervisory authority
  role:
    text: Noveum as a controller. For information about visitors to our websites and the people who register for and administer accounts
    value: both
  sale_or_sharing:
    stance: conditional
    text: We do not sell personal information for money.
  subprocessors:
    text: A current subprocessor list is available on request at privacy@noveum.ai .
    url: null
  transfers:
  - mechanism: SCC
    text: the European Commission's Standard Contractual Clauses (and UK/Swiss addenda)
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: noveum-ai
provenance_date: '2026-11-10'
provider_name: Noveum
provider_slug: noveum-ai
slug: noveum-ai-privacy-policy
source_date: '2026-11-10'
source_filename: noveum-ai-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://noveum.ai/en/legal/privacy-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: noveum-ai\naid: noveum-ai\nurl: https://noveum.ai/en/legal/privacy-policy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: both\n  text: Noveum as a controller. For information about visitors to our websites and the people who register for and\n    administer accounts\ndata_categories:\n- category: identifying\n  text: we collect your name, email address, optional profile image and username\n- category: financial\n  text: we store a customer reference, subscription status, and purchase records, but we do not store full payment\n    card numbers\n- category: device\n  text: IP address, browser and device type, operating\
  \ system, pages viewed, features used, referring URLs, session\n    identifiers, and timestamps\n- category: communication\n  text: call transcripts, recordings and recording links, phone numbers used for testing\n- category: behavioral\n  text: LLM prompts and completions, tool calls and their results, retrieval queries and retrieved context\npurposes:\n- purpose: provide and operate the Services\n  text: provide, operate, secure, and maintain the Services\n- purpose: payments and subscriptions\n  text: process payments, manage subscriptions and credits, and prevent fraud and abuse\n- purpose: support and communication\n  text: respond to support requests and communicate with you about the Services\nretention:\n- scope: Customer Content\n  period: 90 days\n  text: retained for up to 90 days by default so you can analyze recent activity, unless your plan or order specifies\n    a different window\n- scope: Sessions\n  period: 30 days\n  text: 'Sessions : expire after 30 days.'\n- scope:\
  \ Audit and security logs\n  period: 12 months\n  text: retained for up to 12 months unless a longer period is required for an investigation or by law\nresidency:\n- region: United States\n  text: We are a U.S. company and process data in the United States (primarily in AWS US regions).\ntransfers:\n- mechanism: SCC\n  text: the European Commission's Standard Contractual Clauses (and UK/Swiss addenda)\nsubprocessors:\n  url: null\n  text: A current subprocessor list is available on request at privacy@noveum.ai .\ndpa:\n  available: true\n  url: null\n  text: 'A Data Processing Addendum is available for business customers: contact support@noveum.ai .'\ndeletion:\n  route: Delete account in the product (Settings) or email privacy@noveum.ai\n  text: You can also delete your account directly in the product (Settings), which initiates the deletions described\n    in Section 7.\nrights:\n- right: access, correct, delete, export\n  text: you may have rights to access, correct, delete, or export\
  \ your personal information\n- right: opt out of selling or sharing\n  text: the right to opt out of \"selling\" or \"sharing\" (including for targeted advertising)\n- right: lodge complaint with supervisory authority\n  text: lodge a complaint with your local supervisory authority\nsale_or_sharing:\n  stance: conditional\n  text: We do not sell personal information for money.\n"
source_yaml_url: https://artifacts.apis.io/noveum-ai/privacy/noveum-ai-privacy-policy.yml
stated_fields:
- role
- data_categories
- purposes
- retention
- residency
- transfers
- subprocessors
- dpa
- deletion
- rights
- sale_or_sharing
summary_line: 21 quoted statements, read from noveum-ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Evaluation
- Observability
- Enterprise
---
