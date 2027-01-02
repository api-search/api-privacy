---
api_specs:
- filename: botphone-tel-account-api-openapi.yml
  format: yaml
  label: BotPhone Account API
  slug: botphone-tel-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-account-api-openapi.yml
- filename: botphone-tel-admin-api-openapi.yml
  format: yaml
  label: BotPhone Admin API
  slug: botphone-tel-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-admin-api-openapi.yml
- filename: botphone-tel-auth-api-openapi.yml
  format: yaml
  label: BotPhone Auth API
  slug: botphone-tel-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-auth-api-openapi.yml
- filename: botphone-tel-console-api-openapi.yml
  format: yaml
  label: BotPhone Console API
  slug: botphone-tel-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-console-api-openapi.yml
- filename: botphone-tel-discovery-api-openapi.yml
  format: yaml
  label: BotPhone Discovery API
  slug: botphone-tel-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-discovery-api-openapi.yml
- filename: botphone-tel-health-api-openapi.yml
  format: yaml
  label: BotPhone Health API
  slug: botphone-tel-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-health-api-openapi.yml
- filename: botphone-tel-metrics-api-openapi.yml
  format: yaml
  label: BotPhone Metrics API
  slug: botphone-tel-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-metrics-api-openapi.yml
- filename: botphone-tel-numbers-api-openapi.yml
  format: yaml
  label: BotPhone Numbers API
  slug: botphone-tel-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-numbers-api-openapi.yml
- filename: botphone-tel-ready-api-openapi.yml
  format: yaml
  label: BotPhone Ready API
  slug: botphone-tel-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-ready-api-openapi.yml
- filename: botphone-tel-texts-api-openapi.yml
  format: yaml
  label: BotPhone Texts API
  slug: botphone-tel-texts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-texts-api-openapi.yml
- filename: botphone-tel-webhooks-api-openapi.yml
  format: yaml
  label: BotPhone Webhooks API
  slug: botphone-tel-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botphone-tel/openapi/botphone-tel-webhooks-api-openapi.yml
claim_count: 20
description: ''
doc:
  data_categories:
  - category: contact
    text: Name, email address, and phone number when you sign up or contact us
  - category: financial
    text: Billing information processed securely through our payment provider
  - category: device
    text: Device and browser information
  - category: location
    text: IP address and approximate location
  - category: communication
    text: Call transcripts and summaries (used to power your AI agent and deliver summaries to you)
  - category: communication
    text: Phone numbers of callers to your business
  deletion:
    route: contact us
    text: You may request deletion of your data at any time by contacting us.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: provide and operate the Service
    text: To provide, operate, and improve the Service
  - purpose: configure and train AI phone agent
    text: To configure and train your AI phone agent
  - purpose: fraud detection
    text: To detect and prevent fraud or abuse
  - purpose: billing
    text: To process billing and payments
  retention:
  - period: 30 days
    scope: call recordings
    text: Call recordings are deleted automatically after 30 days and can only be played through a link that works for one hour.
  - period: null
    scope: transcripts, summaries and texts
    text: Transcripts, summaries and texts are kept for as long as your account is active.
  - period: null
    scope: account information
    text: We retain your account information for as long as your account is active or as needed to provide the Service.
  rights:
  - right: access
    text: Access the personal information we hold about you
  - right: correction
    text: Correct inaccurate information
  - right: deletion
    text: Request deletion of your information
  - right: objection or restriction
    text: Object to or restrict certain processing
  - right: portability
    text: Data portability
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: prohibited
    text: We do not sell your personal information or your customers' call data to third parties.
  subprocessors:
    text: null
    url: null
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: null
name: BotPhone
provenance_date: '2026-12-24'
provider_name: BotPhone
provider_slug: botphone-tel
slug: botphone-tel-privacy-policy
source_date: '2026-12-24'
source_filename: botphone-tel-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://www.botphone.tel/privacy-policy
source_url: ''
source_yaml: "privacy_policy: 0.1.0\nprovider: BotPhone\naid: botphone-tel\nurl: https://www.botphone.tel/privacy-policy\nsource_date: '2026-12-24'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-12-24'\n  tool: enrichment pass local-v11\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: contact\n  text: Name, email address, and phone number when you sign up or contact us\n- category: financial\n  text: Billing information processed securely through our payment provider\n- category: device\n  text: Device and browser information\n- category: location\n  text: IP address and approximate location\n- category: communication\n  text: Call transcripts and summaries (used to power your AI agent and deliver summaries to you)\n- category: communication\n  text: Phone numbers of callers to your business\npurposes:\n- purpose: provide and operate the Service\n  text: To provide, operate, and improve the Service\n- purpose: configure and train AI phone\
  \ agent\n  text: To configure and train your AI phone agent\n- purpose: fraud detection\n  text: To detect and prevent fraud or abuse\n- purpose: billing\n  text: To process billing and payments\nretention:\n- scope: call recordings\n  period: 30 days\n  text: Call recordings are deleted automatically after 30 days and can only be played through a link that works for one hour.\n- scope: transcripts, summaries and texts\n  period: null\n  text: Transcripts, summaries and texts are kept for as long as your account is active.\n- scope: account information\n  period: null\n  text: We retain your account information for as long as your account is active or as needed to provide the Service.\nresidency: []\ntransfers: []\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: contact us\n  text: You may request deletion of your data at any time by contacting us.\nrights:\n- right: access\n  text: Access the personal information we hold\
  \ about you\n- right: correction\n  text: Correct inaccurate information\n- right: deletion\n  text: Request deletion of your information\n- right: objection or restriction\n  text: Object to or restrict certain processing\n- right: portability\n  text: Data portability\nsale_or_sharing:\n  stance: prohibited\n  text: We do not sell your personal information or your customers' call data to third parties.\n"
source_yaml_url: https://artifacts.apis.io/botphone-tel/privacy/botphone-tel-privacy-policy.yml
stated_fields:
- data_categories
- purposes
- retention
- deletion
- rights
- sale_or_sharing
summary_line: 20 quoted statements, read from BotPhone's own page on 2026-12-24.
synthetic: false
tags:
- Artificial Intelligence
- Telephony
- MCP
- Voice Agents
- Phone Calls
---
