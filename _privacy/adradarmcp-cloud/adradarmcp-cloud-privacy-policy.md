---
api_specs:
- filename: adradarmcp-cloud-ads-api-openapi.yml
  format: yaml
  label: AdRadar Ads API
  slug: adradarmcp-cloud-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adradarmcp-cloud/openapi/adradarmcp-cloud-ads-api-openapi.yml
claim_count: 15
description: ''
doc:
  data_categories:
  - category: identifying
    text: Email, display name, and Google account identifier
  - category: contact
    text: Email you enter when buying credits (optional)
  - category: financial
    text: 'Order information: plan, amount, number of credits, bank transaction ID, payment time, referral source'
  - category: behavioral
    text: 'Usage logs: tool called, credits charged, success or error, time'
  - category: other
    text: Keywords, country, and other parameters you send when searching
  deletion:
    route: account deletion request
    text: When you request account deletion, we delete or anonymize your personal data, except for what the law requires us to retain.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: Account creation and identification
    text: Creating and identifying your account
  - purpose: Payment recording
    text: Recording payments, adding credits, reconciliation, resolving disputes
  - purpose: Authenticating calls
    text: Authenticating calls.
  - purpose: Credit calculation and history
    text: Calculating credits, refunding credits on errors, showing you your history
  - purpose: Fulfilling lookups
    text: Fulfilling the lookup request
  retention:
  - period: as long as your account is active
    scope: Account data, keys, and usage logs
    text: Account data, keys, and usage logs are kept for as long as your account is active.
  - period: the period required by accounting and tax regulations
    scope: Order information
    text: Order information is kept for the period required by accounting and tax regulations.
  rights:
  - right: view, correct, download, or delete
    text: You have the right to view, correct, download, or request deletion of your personal data, and to withdraw your consent at any time.
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: conditional
    text: We do not sell your personal data and do not share it with anyone else, unless required by law.
  subprocessors:
    text: null
    url: null
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: AdRadar
provenance_date: '2026-11-09'
provider_name: AdRadar
provider_slug: adradarmcp-cloud
slug: adradarmcp-cloud-privacy-policy
source_date: '2026-11-09'
source_filename: adradarmcp-cloud-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://adradarmcp.cloud/en/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: AdRadar\naid: adradarmcp-cloud\nurl: https://adradarmcp.cloud/en/privacy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: identifying\n  text: Email, display name, and Google account identifier\n- category: contact\n  text: Email you enter when buying credits (optional)\n- category: financial\n  text: 'Order information: plan, amount, number of credits, bank transaction ID, payment time, referral source'\n- category: behavioral\n  text: 'Usage logs: tool called, credits charged, success or error, time'\n- category: other\n  text: Keywords, country, and other\
  \ parameters you send when searching\npurposes:\n- purpose: Account creation and identification\n  text: Creating and identifying your account\n- purpose: Payment recording\n  text: Recording payments, adding credits, reconciliation, resolving disputes\n- purpose: Authenticating calls\n  text: Authenticating calls.\n- purpose: Credit calculation and history\n  text: Calculating credits, refunding credits on errors, showing you your history\n- purpose: Fulfilling lookups\n  text: Fulfilling the lookup request\nretention:\n- scope: Account data, keys, and usage logs\n  period: as long as your account is active\n  text: Account data, keys, and usage logs are kept for as long as your account is active.\n- scope: Order information\n  period: the period required by accounting and tax regulations\n  text: Order information is kept for the period required by accounting and tax regulations.\nresidency: []\ntransfers: []\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: null\n  url:\
  \ null\n  text: null\ndeletion:\n  route: account deletion request\n  text: When you request account deletion, we delete or anonymize your personal data, except for what the law requires\n    us to retain.\nrights:\n- right: view, correct, download, or delete\n  text: You have the right to view, correct, download, or request deletion of your personal data, and to withdraw\n    your consent at any time.\nsale_or_sharing:\n  stance: conditional\n  text: We do not sell your personal data and do not share it with anyone else, unless required by law.\n"
source_yaml_url: https://artifacts.apis.io/adradarmcp-cloud/privacy/adradarmcp-cloud-privacy-policy.yml
stated_fields:
- data_categories
- purposes
- retention
- deletion
- rights
- sale_or_sharing
summary_line: 15 quoted statements, read from AdRadar's own page on 2026-11-09.
synthetic: false
tags:
- AdTech
- Artificial Intelligence
- Advertising
- Meta
- TikTok
---
