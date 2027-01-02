---
api_specs:
- filename: fxsocket-com-platform-api-openapi.yml
  format: yaml
  label: FxSocket Platform API
  slug: fxsocket-com-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxsocket-com/openapi/fxsocket-com-platform-api-openapi.yml
claim_count: 22
description: ''
doc:
  data_categories:
  - category: contact
    text: 'Account Information: Name, email, billing details, and contact information when you register or subscribe.'
  - category: financial
    text: 'Payment Information: Securely processed via Stripe; we do not store full credit card details.'
  - category: device
    text: 'Usage Data: Information on how you use our services, including API logs, IP addresses, browser type, and operating system.'
  - category: behavioral
    text: 'Session Recordings: How you interact with our website and dashboard, recorded with our self-hosted session replay tool as described in Section 5.'
  - category: identifying
    text: your Google account ID, the email address Google confirms for it and, when this creates your FxSocket account, your first and last name.
  deletion:
    route: Account deletion or email to info@fxsocket.com
    text: The link to your Google account is deleted with your FxSocket account; to remove it earlier, write to us at info@fxsocket.com.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: Provide and maintain services
    text: Provide and maintain our services, including customer support.
  - purpose: Process payments
    text: Process payments and manage subscriptions.
  - purpose: Communications
    text: Communicate updates, offers, and important service information.
  - purpose: Improve services
    text: Improve our website and services, including finding bugs and usability problems.
  - purpose: Legal compliance
    text: Comply with legal obligations.
  residency:
  - region: EEA
    text: Your data may be processed within the EEA or in other countries with adequate data protection standards.
  retention:
  - period: 14 days
    scope: outbound webhook log
    text: The outbound webhook log, with the events it holds, is deleted after 14 days;
  - period: null
    scope: personal data
    text: Your personal data is retained only as long as necessary to provide services, meet legal requirements, or resolve issues.
  rights:
  - right: Access
    text: Access the personal data we hold about you.
  - right: Correction
    text: Correct inaccurate or incomplete data.
  - right: Deletion
    text: Request deletion of your data.
  - right: Portability
    text: Request data portability in a structured, machine-readable format.
  - right: Restriction or objection
    text: Restrict or object to data processing.
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: prohibited
    text: We do not sell, rent, or share your personal data with any third parties for marketing purposes.
  subprocessors:
    text: We use the following third-party services to operate FxSocket.
    url: null
  transfers:
  - mechanism: other
    text: Where data is transferred outside the EEA, we ensure appropriate safeguards are in place.
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: FxSocket
provenance_date: '2026-11-09'
provider_name: FxSocket
provider_slug: fxsocket-com
slug: fxsocket-com-privacy-policy
source_date: '2026-11-09'
source_filename: fxsocket-com-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://fxsocket.com/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: FxSocket\naid: fxsocket-com\nurl: https://fxsocket.com/privacy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: contact\n  text: 'Account Information: Name, email, billing details, and contact information when you register or subscribe.'\n- category: financial\n  text: 'Payment Information: Securely processed via Stripe; we do not store full credit card details.'\n- category: device\n  text: 'Usage Data: Information on how you use our services, including API logs, IP addresses, browser type, and\n    operating system.'\n- category: behavioral\n  text: 'Session\
  \ Recordings: How you interact with our website and dashboard, recorded with our self-hosted session\n    replay tool as described in Section 5.'\n- category: identifying\n  text: your Google account ID, the email address Google confirms for it and, when this creates your FxSocket account,\n    your first and last name.\npurposes:\n- purpose: Provide and maintain services\n  text: Provide and maintain our services, including customer support.\n- purpose: Process payments\n  text: Process payments and manage subscriptions.\n- purpose: Communications\n  text: Communicate updates, offers, and important service information.\n- purpose: Improve services\n  text: Improve our website and services, including finding bugs and usability problems.\n- purpose: Legal compliance\n  text: Comply with legal obligations.\nretention:\n- scope: outbound webhook log\n  period: 14 days\n  text: The outbound webhook log, with the events it holds, is deleted after 14 days;\n- scope: personal data\n  period:\
  \ null\n  text: Your personal data is retained only as long as necessary to provide services, meet legal requirements, or\n    resolve issues.\nresidency:\n- region: EEA\n  text: Your data may be processed within the EEA or in other countries with adequate data protection standards.\ntransfers:\n- mechanism: other\n  text: Where data is transferred outside the EEA, we ensure appropriate safeguards are in place.\nsubprocessors:\n  url: null\n  text: We use the following third-party services to operate FxSocket.\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: Account deletion or email to info@fxsocket.com\n  text: The link to your Google account is deleted with your FxSocket account; to remove it earlier, write to us\n    at info@fxsocket.com.\nrights:\n- right: Access\n  text: Access the personal data we hold about you.\n- right: Correction\n  text: Correct inaccurate or incomplete data.\n- right: Deletion\n  text: Request deletion of your data.\n- right: Portability\n\
  \  text: Request data portability in a structured, machine-readable format.\n- right: Restriction or objection\n  text: Restrict or object to data processing.\nsale_or_sharing:\n  stance: prohibited\n  text: We do not sell, rent, or share your personal data with any third parties for marketing purposes.\n"
source_yaml_url: https://artifacts.apis.io/fxsocket-com/privacy/fxsocket-com-privacy-policy.yml
stated_fields:
- data_categories
- purposes
- retention
- residency
- transfers
- subprocessors
- deletion
- rights
- sale_or_sharing
summary_line: 22 quoted statements, read from FxSocket's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Trading
- Cloud
- Meta Trader
- C Trader
- MCP
---
