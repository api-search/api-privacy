---
api_specs:
- filename: taskbullet-com-actions-api-openapi.yml
  format: yaml
  label: taskbullet-com Actions API
  slug: taskbullet-com-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-actions-api-openapi.yml
- filename: taskbullet-com-balance-api-openapi.yml
  format: yaml
  label: taskbullet-com Balance API
  slug: taskbullet-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-balance-api-openapi.yml
- filename: taskbullet-com-delegate-api-openapi.yml
  format: yaml
  label: taskbullet-com Delegate API
  slug: taskbullet-com-delegate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-delegate-api-openapi.yml
- filename: taskbullet-com-tasks-api-openapi.yml
  format: yaml
  label: taskbullet-com Tasks API
  slug: taskbullet-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-tasks-api-openapi.yml
claim_count: 17
description: ''
doc:
  data_categories:
  - category: contact
    text: Contact details — name, email address, mobile/phone number, and company name you provide through forms, account setup, scheduling, or Google sign-in.
  - category: behavioral
    text: Usage data — pages visited, time on site, and interactions collected through Google Analytics and Vercel Analytics.
  - category: communication
    text: Chat transcripts — messages exchanged with our AI-powered chat assistant to improve support quality.
  - category: financial
    text: Payment information — processed securely through Stripe. We never store card numbers on our servers.
  deletion:
    route: email support@taskbullet.net
    text: You may request deletion of your data by emailing support@taskbullet.net.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: deliver and manage services
    text: To deliver and manage our Flexible Hour Virtual Assistant Services.
  - purpose: account communications and billing
    text: To communicate about your account, tasks, and billing (including SMS where you have opted in).
  - purpose: improve website and services
    text: To improve our website, services, and customer experience.
  - purpose: Google user data features
    text: TaskBullet uses Google user data only to provide the user-facing features you request
  retention:
  - period: while the account is active
    scope: account data
    text: Account data is retained while the account is active.
  - period: while the connection is active
    scope: Google OAuth tokens
    text: TaskBullet stores the connected Google email address and encrypted OAuth tokens while the connection is active
  - period: null
    scope: billing records
    text: We keep billing records as required for tax and accounting.
  - period: 96 hours at most
    scope: shared passwords
    text: We automatically and permanently delete it when it is viewed, when the task ends, 24 hours after your assistant next logs in, or after 96 hours at most.
  rights:
  - right: access, correction and deletion
    text: You may request access to, correction of, or deletion of your personal data at any time by emailing support@taskbullet.net .
  - right: deletion within 30 days
    text: We aim to complete verified deletion requests within 30 days for data we control (account, billing metadata, dashboard conversations).
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: prohibited
    text: We do not sell your personal information.
  subprocessors:
    text: We use these processors to run the service. A change that adds a processor handling personal data will be reflected here.
    url: null
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: taskbullet-com
provenance_date: '2026-11-10'
provider_name: taskbullet-com
provider_slug: taskbullet-com
slug: taskbullet-com-privacy-policy
source_date: '2026-11-10'
source_filename: taskbullet-com-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://taskbullet.com/legal/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: taskbullet-com\naid: taskbullet-com\nurl: https://taskbullet.com/legal/privacy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: contact\n  text: Contact details — name, email address, mobile/phone number, and company name you provide through forms,\n    account setup, scheduling, or Google sign-in.\n- category: behavioral\n  text: Usage data — pages visited, time on site, and interactions collected through Google Analytics and Vercel\n    Analytics.\n- category: communication\n  text: Chat transcripts — messages exchanged with our AI-powered chat assistant to\
  \ improve support quality.\n- category: financial\n  text: Payment information — processed securely through Stripe. We never store card numbers on our servers.\npurposes:\n- purpose: deliver and manage services\n  text: To deliver and manage our Flexible Hour Virtual Assistant Services.\n- purpose: account communications and billing\n  text: To communicate about your account, tasks, and billing (including SMS where you have opted in).\n- purpose: improve website and services\n  text: To improve our website, services, and customer experience.\n- purpose: Google user data features\n  text: TaskBullet uses Google user data only to provide the user-facing features you request\nretention:\n- scope: account data\n  period: while the account is active\n  text: Account data is retained while the account is active.\n- scope: Google OAuth tokens\n  period: while the connection is active\n  text: TaskBullet stores the connected Google email address and encrypted OAuth tokens while the connection\
  \ is\n    active\n- scope: billing records\n  period: null\n  text: We keep billing records as required for tax and accounting.\n- scope: shared passwords\n  period: 96 hours at most\n  text: We automatically and permanently delete it when it is viewed, when the task ends, 24 hours after your assistant\n    next logs in, or after 96 hours at most.\nresidency: []\ntransfers: []\nsubprocessors:\n  url: null\n  text: We use these processors to run the service. A change that adds a processor handling personal data will be\n    reflected here.\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: email support@taskbullet.net\n  text: You may request deletion of your data by emailing support@taskbullet.net.\nrights:\n- right: access, correction and deletion\n  text: You may request access to, correction of, or deletion of your personal data at any time by emailing support@taskbullet.net\n    .\n- right: deletion within 30 days\n  text: We aim to complete verified deletion\
  \ requests within 30 days for data we control (account, billing metadata,\n    dashboard conversations).\nsale_or_sharing:\n  stance: prohibited\n  text: We do not sell your personal information.\n"
source_yaml_url: https://artifacts.apis.io/taskbullet-com/privacy/taskbullet-com-privacy-policy.yml
stated_fields:
- data_categories
- purposes
- retention
- subprocessors
- deletion
- rights
- sale_or_sharing
summary_line: 17 quoted statements, read from taskbullet-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Virtual Assistant
- Software-as-a-Service
- US Business
- Productivity
---
