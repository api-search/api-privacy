---
api_specs:
- filename: writestack-access-groups-api-openapi.yml
  format: yaml
  label: WriteStack Access Groups API
  slug: writestack-access-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-access-groups-api-openapi.yml
- filename: writestack-api-keys-api-openapi.yml
  format: yaml
  label: WriteStack API Keys API
  slug: writestack-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-api-keys-api-openapi.yml
- filename: writestack-billing-api-openapi.yml
  format: yaml
  label: WriteStack Billing API
  slug: writestack-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-billing-api-openapi.yml
- filename: writestack-deployments-api-openapi.yml
  format: yaml
  label: WriteStack Deployments API
  slug: writestack-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-deployments-api-openapi.yml
- filename: writestack-domains-api-openapi.yml
  format: yaml
  label: WriteStack Domains API
  slug: writestack-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-domains-api-openapi.yml
- filename: writestack-observability-api-openapi.yml
  format: yaml
  label: WriteStack Observability API
  slug: writestack-observability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-observability-api-openapi.yml
- filename: writestack-projects-api-openapi.yml
  format: yaml
  label: WriteStack Projects API
  slug: writestack-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-projects-api-openapi.yml
- filename: writestack-registrar-api-openapi.yml
  format: yaml
  label: WriteStack Registrar API
  slug: writestack-registrar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-registrar-api-openapi.yml
- filename: writestack-speed-insights-api-openapi.yml
  format: yaml
  label: WriteStack Speed Insights API
  slug: writestack-speed-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-speed-insights-api-openapi.yml
- filename: writestack-user-api-openapi.yml
  format: yaml
  label: WriteStack User API
  slug: writestack-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-user-api-openapi.yml
- filename: writestack-web-api-openapi.yml
  format: yaml
  label: WriteStack Web API
  slug: writestack-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-web-api-openapi.yml
- filename: writestack-webhooks-api-openapi.yml
  format: yaml
  label: WriteStack Webhooks API
  slug: writestack-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writestack/openapi/writestack-webhooks-api-openapi.yml
claim_count: 16
description: ''
doc:
  data_categories:
  - category: identifying
    text: Name, email address, profile photo, and password (stored as a hash) when you create an account
  - category: contact
    text: Support messages, feedback, and emails you send us
  - category: financial
    text: Subscription status, Stripe customer and subscription identifiers, and limited payment metadata.
  - category: location
    text: approximate location derived from IP address
  - category: behavioral
    text: Product usage events, feature interactions, pages viewed
  - category: device
    text: browser type, and device information
  - category: communication
    text: Direct-message metadata used to help you connect with people who engage with your content, such as thread participants, handles, timestamps, and unread counts.
  deletion:
    route: Email support or delete in product
    text: When you delete content or close your account, we delete or de-identify associated personal data within a reasonable period
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: Operate and improve the service
    text: We handle user data only to provide, maintain, secure, and improve WriteStack's single purpose
  - purpose: Process payments
    text: Process payments, manage subscriptions, and send transactional or product emails
  - purpose: Advertising conversion measurement
    text: for website analytics and advertising conversion measurement on writestack.io
  residency:
  - region: United States and other countries
    text: We may process and store user data in the United States and other countries where we or our service providers operate.
  retention:
  - period: null
    scope: Account data
    text: We retain user data while your account is active and for as long as needed to provide the Service, meet legal or accounting requirements, resolve disputes, and prevent abuse.
  rights:
  - right: Access, correction, deletion
    text: To request access, correction, or deletion of your personal data, email orel@writestack.io or support@writestack.io .
  - right: Object or complain
    text: including the right to object to certain processing or to lodge a complaint with a supervisory authority
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: prohibited
    text: We do not sell personal information.
  subprocessors:
    text: null
    url: null
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: WriteStack
provenance_date: '2026-11-10'
provider_name: WriteStack
provider_slug: writestack
slug: writestack-privacy-policy
source_date: '2026-11-10'
source_filename: writestack-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://www.writestack.io/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: WriteStack\naid: writestack\nurl: https://www.writestack.io/privacy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: identifying\n  text: Name, email address, profile photo, and password (stored as a hash) when you create an account\n- category: contact\n  text: Support messages, feedback, and emails you send us\n- category: financial\n  text: Subscription status, Stripe customer and subscription identifiers, and limited payment metadata.\n- category: location\n  text: approximate location derived from IP address\n- category: behavioral\n  text: Product usage\
  \ events, feature interactions, pages viewed\n- category: device\n  text: browser type, and device information\n- category: communication\n  text: Direct-message metadata used to help you connect with people who engage with your content, such as thread\n    participants, handles, timestamps, and unread counts.\npurposes:\n- purpose: Operate and improve the service\n  text: We handle user data only to provide, maintain, secure, and improve WriteStack's single purpose\n- purpose: Process payments\n  text: Process payments, manage subscriptions, and send transactional or product emails\n- purpose: Advertising conversion measurement\n  text: for website analytics and advertising conversion measurement on writestack.io\nretention:\n- scope: Account data\n  period: null\n  text: We retain user data while your account is active and for as long as needed to provide the Service, meet\n    legal or accounting requirements, resolve disputes, and prevent abuse.\nresidency:\n- region: United States\
  \ and other countries\n  text: We may process and store user data in the United States and other countries where we or our service providers\n    operate.\ntransfers: []\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: Email support or delete in product\n  text: When you delete content or close your account, we delete or de-identify associated personal data within\n    a reasonable period\nrights:\n- right: Access, correction, deletion\n  text: To request access, correction, or deletion of your personal data, email orel@writestack.io or support@writestack.io\n    .\n- right: Object or complain\n  text: including the right to object to certain processing or to lodge a complaint with a supervisory authority\nsale_or_sharing:\n  stance: prohibited\n  text: We do not sell personal information.\n"
source_yaml_url: https://artifacts.apis.io/writestack/privacy/writestack-privacy-policy.yml
stated_fields:
- data_categories
- purposes
- retention
- residency
- deletion
- rights
- sale_or_sharing
summary_line: 16 quoted statements, read from WriteStack's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Substack
- Growth
- Analytics
- Content Creation
---
