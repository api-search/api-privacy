---
api_specs:
- filename: aside-download-api-openapi.yml
  format: yaml
  label: Aside Download API
  slug: aside-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aside/openapi/aside-download-api-openapi.yml
claim_count: 14
description: ''
doc:
  data_categories:
  - category: identifying
    text: User ID, name, email address, profile image URL, app version, plan, subscription status
  - category: device
    text: device name, platform, app version, device public key metadata, device key fingerprint
  - category: behavioral
    text: product events, page route, settings changes, selected model provider and model
  - category: financial
    text: Stripe customer IDs, Stripe subscription IDs, Stripe payment intent IDs, plan, subscription status
  - category: communication
    text: Name, email address, company, message, and attachments you choose to send
  deletion:
    route: null
    text: When we no longer need information, we delete, de-identify, or aggregate it unless the law allows or requires us to keep it.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: run the service
    text: We use information to run Aside.
  - purpose: AI and browser tasks
    text: For AI and browser features, we use information to carry out the task you requested
  - purpose: security and fraud
    text: prevent abuse, detect fraud, protect users and third parties
  - purpose: product improvement
    text: improve product quality
  retention:
  - period: null
    scope: general information
    text: We keep information as long as we reasonably need it to provide the Services, maintain security, comply with legal obligations, resolve disputes, process billing, and enforce agreements.
  rights:
  - right: access, correct, delete, port
    text: You may have rights to access, correct, delete, or port your personal information, and to object to or restrict certain processing.
  - right: opt out of sales or sharing (California)
    text: opt out of certain sales or sharing
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: conditional
    text: We do not sell your personal information for money.
  subprocessors:
    text: null
    url: null
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Aside
provenance_date: '2026-11-09'
provider_name: Aside
provider_slug: aside
slug: aside-privacy-policy
source_date: '2026-11-09'
source_filename: aside-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://aside.com/policy/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Aside\naid: aside\nurl: https://aside.com/policy/privacy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: identifying\n  text: User ID, name, email address, profile image URL, app version, plan, subscription status\n- category: device\n  text: device name, platform, app version, device public key metadata, device key fingerprint\n- category: behavioral\n  text: product events, page route, settings changes, selected model provider and model\n- category: financial\n  text: Stripe customer IDs, Stripe subscription IDs, Stripe payment intent IDs, plan, subscription\
  \ status\n- category: communication\n  text: Name, email address, company, message, and attachments you choose to send\npurposes:\n- purpose: run the service\n  text: We use information to run Aside.\n- purpose: AI and browser tasks\n  text: For AI and browser features, we use information to carry out the task you requested\n- purpose: security and fraud\n  text: prevent abuse, detect fraud, protect users and third parties\n- purpose: product improvement\n  text: improve product quality\nretention:\n- scope: general information\n  period: null\n  text: We keep information as long as we reasonably need it to provide the Services, maintain security, comply\n    with legal obligations, resolve disputes, process billing, and enforce agreements.\nresidency: []\ntransfers: []\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: null\n  text: When we no longer need information, we delete, de-identify, or aggregate it unless the law\
  \ allows or requires\n    us to keep it.\nrights:\n- right: access, correct, delete, port\n  text: You may have rights to access, correct, delete, or port your personal information, and to object to or restrict\n    certain processing.\n- right: opt out of sales or sharing (California)\n  text: opt out of certain sales or sharing\nsale_or_sharing:\n  stance: conditional\n  text: We do not sell your personal information for money.\n"
source_yaml_url: https://artifacts.apis.io/aside/privacy/aside-privacy-policy.yml
stated_fields:
- data_categories
- purposes
- retention
- deletion
- rights
- sale_or_sharing
summary_line: 14 quoted statements, read from Aside's own page on 2026-11-09.
synthetic: false
tags:
- Company
- AI Browser
- Browser Agent
- Automation
- MCP
- CLI
- Password Manager
- AI Agents
- Browser Automation
- Developer Tools
- Y Combinator
---
