---
api_specs:
- filename: jam-discovery-api-openapi.yml
  format: yaml
  label: Jam Discovery API
  slug: jam-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jam/openapi/jam-discovery-api-openapi.yml
- filename: jam-health-api-openapi.yml
  format: yaml
  label: Jam Health API
  slug: jam-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jam/openapi/jam-health-api-openapi.yml
- filename: jam-identity-api-openapi.yml
  format: yaml
  label: Jam Identity API
  slug: jam-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jam/openapi/jam-identity-api-openapi.yml
- filename: jam-oauth-api-openapi.yml
  format: yaml
  label: Jam OAuth API
  slug: jam-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jam/openapi/jam-oauth-api-openapi.yml
- filename: jam-openapi-json-api-openapi.yml
  format: yaml
  label: Jam Openapi.json API
  slug: jam-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jam/openapi/jam-openapi-json-api-openapi.yml
claim_count: 20
description: ''
doc:
  data_categories:
  - category: identifying
    text: If you create an account, we collect information needed to create, authenticate, and manage your access to the Service, including your email address and related account details.
  - category: financial
    text: If you use paid features, we may collect information needed to process payments, such as payment card details and authentication information.
  - category: location
    text: This may include screen recordings, video, audio, screenshots, comments, URLs, timestamps, interaction metadata, browser details, device and operating system metadata, console logs, network requests
  - category: device
    text: browser details, device and operating system metadata, console logs, network requests
  - category: biometric
    text: We do not use it to create biometric identifiers, to run facial or voice recognition, or to train machine learning models.
  - category: communication
    text: If you contact us with questions, support requests, feedback, survey responses, or market research responses, we collect the information you choose to provide.
  deletion:
    route: email hello@jam.dev
    text: ask us to delete that content by contacting hello@jam.dev.
  dpa:
    available: null
    text: If you use Jam on behalf of a company or organization, please also review the Data Processing Agreement in our Terms of Service.
    url: null
  purposes:
  - purpose: provide the Service
    text: To provide the Service, including creating, storing, displaying, sharing, and managing Jams.
  - purpose: authenticate accounts
    text: To authenticate accounts and keep accounts secure.
  - purpose: process payments
    text: To process payments for paid features.
  - purpose: analytics and improvement
    text: To analyze how people use the Service so we can improve reliability, usability, performance, and product quality.
  - purpose: marketing
    text: To tell you about products or services we think may interest you, where allowed by law.
  retention:
  - period: null
    scope: personal data generally
    text: Generally, we store data until it is no longer needed to provide the Service or until your account is deleted, whichever comes first, unless a longer retention period is required or permitted by law.
  rights:
  - right: access
    text: To request access, correction, deletion, or another privacy right, email hello@jam.dev with the subject line "Personal data request."
  - right: correction
    text: ask us to correct or update inaccurate, incomplete, or outdated Personal Data
  - right: portability
    text: ask us to export Personal Data you provided to us to another company, where technically feasible
  - right: objection
    text: object to certain Processing of Personal Data
  - right: withdraw consent
    text: withdraw consent at any time where Processing is based on consent
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: conditional
    text: We do not sell your Personal Data to outside organizations for their own marketing.
  subprocessors:
    text: null
    url: null
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Jam
provenance_date: '2026-11-09'
provider_name: Jam
provider_slug: jam
slug: jam-privacy-policy
source_date: '2026-11-09'
source_filename: jam-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://jam.dev/legal/privacy-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Jam\naid: jam\nurl: https://jam.dev/legal/privacy-policy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: identifying\n  text: If you create an account, we collect information needed to create, authenticate, and manage your access\n    to the Service, including your email address and related account details.\n- category: financial\n  text: If you use paid features, we may collect information needed to process payments, such as payment card details\n    and authentication information.\n- category: location\n  text: This may include screen recordings, video, audio,\
  \ screenshots, comments, URLs, timestamps, interaction metadata,\n    browser details, device and operating system metadata, console logs, network requests\n- category: device\n  text: browser details, device and operating system metadata, console logs, network requests\n- category: biometric\n  text: We do not use it to create biometric identifiers, to run facial or voice recognition, or to train machine\n    learning models.\n- category: communication\n  text: If you contact us with questions, support requests, feedback, survey responses, or market research responses,\n    we collect the information you choose to provide.\npurposes:\n- purpose: provide the Service\n  text: To provide the Service, including creating, storing, displaying, sharing, and managing Jams.\n- purpose: authenticate accounts\n  text: To authenticate accounts and keep accounts secure.\n- purpose: process payments\n  text: To process payments for paid features.\n- purpose: analytics and improvement\n  text: To analyze\
  \ how people use the Service so we can improve reliability, usability, performance, and product\n    quality.\n- purpose: marketing\n  text: To tell you about products or services we think may interest you, where allowed by law.\nretention:\n- scope: personal data generally\n  period: null\n  text: Generally, we store data until it is no longer needed to provide the Service or until your account is deleted,\n    whichever comes first, unless a longer retention period is required or permitted by law.\nresidency: []\ntransfers: []\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: null\n  url: null\n  text: If you use Jam on behalf of a company or organization, please also review the Data Processing Agreement\n    in our Terms of Service.\ndeletion:\n  route: email hello@jam.dev\n  text: ask us to delete that content by contacting hello@jam.dev.\nrights:\n- right: access\n  text: To request access, correction, deletion, or another privacy right, email hello@jam.dev with the subject\n\
  \    line \"Personal data request.\"\n- right: correction\n  text: ask us to correct or update inaccurate, incomplete, or outdated Personal Data\n- right: portability\n  text: ask us to export Personal Data you provided to us to another company, where technically feasible\n- right: objection\n  text: object to certain Processing of Personal Data\n- right: withdraw consent\n  text: withdraw consent at any time where Processing is based on consent\nsale_or_sharing:\n  stance: conditional\n  text: We do not sell your Personal Data to outside organizations for their own marketing.\n"
source_yaml_url: https://artifacts.apis.io/jam/privacy/jam-privacy-policy.yml
stated_fields:
- data_categories
- purposes
- retention
- dpa
- deletion
- rights
- sale_or_sharing
summary_line: 20 quoted statements, read from Jam's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Developer Tools
- Bug Reporting
- Debugging
- Quality Assurance
- Observability
- Screen Recording
- MCP
---
