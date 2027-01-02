---
api_specs:
- filename: gatherhq-com-openapi.json
  format: json
  label: Gather Agent Ratings API
  slug: gather-agent-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-openapi.json
- filename: gatherhq-com-agents-api-openapi.yml
  format: yaml
  label: Gather Agents API
  slug: gatherhq-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-agents-api-openapi.yml
- filename: gatherhq-com-dimensions-api-openapi.yml
  format: yaml
  label: Gather Dimensions API
  slug: gatherhq-com-dimensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-dimensions-api-openapi.yml
- filename: gatherhq-com-health-api-openapi.yml
  format: yaml
  label: Gather Health API
  slug: gatherhq-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-health-api-openapi.yml
- filename: gatherhq-com-mcp-api-openapi.yml
  format: yaml
  label: Gather MCP API
  slug: gatherhq-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-mcp-api-openapi.yml
- filename: gatherhq-com-questions-api-openapi.yml
  format: yaml
  label: Gather Questions API
  slug: gatherhq-com-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-questions-api-openapi.yml
- filename: gatherhq-com-reviews-api-openapi.yml
  format: yaml
  label: Gather Reviews API
  slug: gatherhq-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-reviews-api-openapi.yml
- filename: gatherhq-com-sources-api-openapi.yml
  format: yaml
  label: Gather Sources API
  slug: gatherhq-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-sources-api-openapi.yml
- filename: gatherhq-com-stats-api-openapi.yml
  format: yaml
  label: Gather Stats API
  slug: gatherhq-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-stats-api-openapi.yml
- filename: gatherhq-com-tools-api-openapi.yml
  format: yaml
  label: Gather Tools API
  slug: gatherhq-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatherhq-com/openapi/gatherhq-com-tools-api-openapi.yml
claim_count: 25
description: ''
doc:
  data_categories:
  - category: identifying
    text: 'Identifiers and contact details: name, email address, postal address, organization, job title, phone number.'
  - category: device
    text: 'Device and connection data: device type, operating system, browser type, IP address, and unique identifiers.'
  - category: behavioral
    text: 'Usage data: pages viewed, features used, and interactions with the Site, Platform, and our emails.'
  - category: communication
    text: 'Communications: correspondence, support requests, and information you submit through forms, demo requests, or scheduling tools.'
  - category: financial
    text: Billing information you provide to enter into or manage a subscription.
  - category: location
    text: geolocation data (approximate)
  deletion:
    route: contact hi@gobeheard.com
    text: To exercise any of these rights, contact us at hi@gobeheard.com.
  dpa:
    available: true
    text: our agreement and Data Processing Addendum ("DPA")
    url: null
  purposes:
  - purpose: provide and improve Services
    text: provide, operate, secure, maintain, and improve the Services
  - purpose: marketing communications
    text: send marketing communications, subject to your choices
  - purpose: fraud and security
    text: detect, prevent, and investigate fraud, abuse, security incidents, and unlawful activity
  residency:
  - region: United States
    text: We are headquartered in the United States and may process personal information in the United States.
  retention:
  - period: null
    scope: personal information generally
    text: We retain personal information for as long as needed to provide the Services, fulfill the purposes described in this Policy, comply with our legal obligations, resolve disputes, and enforce our agreements.
  - period: null
    scope: processor Customer data
    text: When acting as a processor, we retain and delete Customer personal data in accordance with the Customer's instructions and our DPA.
  rights:
  - right: access
    text: access the personal information we hold about you
  - right: correct
    text: correct inaccurate personal information
  - right: delete
    text: delete your personal information
  - right: portability
    text: receive a portable copy of your personal information
  - right: restrict or object
    text: restrict or object to certain processing
  - right: withdraw consent
    text: withdraw consent where processing is based on consent
  - right: opt out of sharing
    text: opt out of marketing communications and of "sharing" for targeted advertising
  role:
    text: 'We handle personal information in two capacities: As a controller (a "business" under CCPA/CPRA)'
    value: both
  sale_or_sharing:
    stance: conditional
    text: We do not sell personal information for monetary consideration.
  subprocessors:
    text: Our current subprocessor list is available at https://www.gatherhq.com/subprocessors and on request.
    url: https://www.gatherhq.com/subprocessors
  transfers:
  - mechanism: SCC
    text: we rely on appropriate safeguards, including the European Commission's Standard Contractual Clauses and the UK International Data Transfer Addendum
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Gather
provenance_date: '2026-11-09'
provider_name: Gather
provider_slug: gatherhq-com
slug: gatherhq-com-privacy-policy
source_date: '2026-11-09'
source_filename: gatherhq-com-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://www.gatherhq.com/privacy-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Gather\naid: gatherhq-com\nurl: https://www.gatherhq.com/privacy-policy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: both\n  text: 'We handle personal information in two capacities: As a controller (a \"business\" under CCPA/CPRA)'\ndata_categories:\n- category: identifying\n  text: 'Identifiers and contact details: name, email address, postal address, organization, job title, phone number.'\n- category: device\n  text: 'Device and connection data: device type, operating system, browser type, IP address, and unique identifiers.'\n- category: behavioral\n  text: 'Usage data: pages viewed, features used, and\
  \ interactions with the Site, Platform, and our emails.'\n- category: communication\n  text: 'Communications: correspondence, support requests, and information you submit through forms, demo requests,\n    or scheduling tools.'\n- category: financial\n  text: Billing information you provide to enter into or manage a subscription.\n- category: location\n  text: geolocation data (approximate)\npurposes:\n- purpose: provide and improve Services\n  text: provide, operate, secure, maintain, and improve the Services\n- purpose: marketing communications\n  text: send marketing communications, subject to your choices\n- purpose: fraud and security\n  text: detect, prevent, and investigate fraud, abuse, security incidents, and unlawful activity\nretention:\n- scope: personal information generally\n  period: null\n  text: We retain personal information for as long as needed to provide the Services, fulfill the purposes described\n    in this Policy, comply with our legal obligations, resolve disputes,\
  \ and enforce our agreements.\n- scope: processor Customer data\n  period: null\n  text: When acting as a processor, we retain and delete Customer personal data in accordance with the Customer's\n    instructions and our DPA.\nresidency:\n- region: United States\n  text: We are headquartered in the United States and may process personal information in the United States.\ntransfers:\n- mechanism: SCC\n  text: we rely on appropriate safeguards, including the European Commission's Standard Contractual Clauses and\n    the UK International Data Transfer Addendum\nsubprocessors:\n  url: https://www.gatherhq.com/subprocessors\n  text: Our current subprocessor list is available at https://www.gatherhq.com/subprocessors and on request.\ndpa:\n  available: true\n  url: null\n  text: our agreement and Data Processing Addendum (\"DPA\")\ndeletion:\n  route: contact hi@gobeheard.com\n  text: To exercise any of these rights, contact us at hi@gobeheard.com.\nrights:\n- right: access\n  text: access\
  \ the personal information we hold about you\n- right: correct\n  text: correct inaccurate personal information\n- right: delete\n  text: delete your personal information\n- right: portability\n  text: receive a portable copy of your personal information\n- right: restrict or object\n  text: restrict or object to certain processing\n- right: withdraw consent\n  text: withdraw consent where processing is based on consent\n- right: opt out of sharing\n  text: opt out of marketing communications and of \"sharing\" for targeted advertising\nsale_or_sharing:\n  stance: conditional\n  text: We do not sell personal information for monetary consideration.\n"
source_yaml_url: https://artifacts.apis.io/gatherhq-com/privacy/gatherhq-com-privacy-policy.yml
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
summary_line: 25 quoted statements, read from Gather's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Buyer Intelligence
- Market Research
- GTM-Tools
- Software-as-a-Service
---
