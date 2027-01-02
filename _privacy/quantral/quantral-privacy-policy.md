---
api_specs:
- filename: quantral-agent-api-openapi.yml
  format: yaml
  label: Quantral Agent API
  slug: quantral-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-agent-api-openapi.yml
- filename: quantral-authors-api-openapi.yml
  format: yaml
  label: Quantral Authors API
  slug: quantral-authors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-authors-api-openapi.yml
- filename: quantral-companies-api-openapi.yml
  format: yaml
  label: Quantral Companies API
  slug: quantral-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-companies-api-openapi.yml
- filename: quantral-events-api-openapi.yml
  format: yaml
  label: Quantral Events API
  slug: quantral-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-events-api-openapi.yml
- filename: quantral-industries-api-openapi.yml
  format: yaml
  label: Quantral Industries API
  slug: quantral-industries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-industries-api-openapi.yml
- filename: quantral-me-api-openapi.yml
  format: yaml
  label: Quantral Me API
  slug: quantral-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-me-api-openapi.yml
- filename: quantral-signals-api-openapi.yml
  format: yaml
  label: Quantral Signals API
  slug: quantral-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-signals-api-openapi.yml
- filename: quantral-stories-api-openapi.yml
  format: yaml
  label: Quantral Stories API
  slug: quantral-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantral/openapi/quantral-stories-api-openapi.yml
claim_count: 24
description: ''
doc:
  data_categories:
  - category: identifying
    text: your name, email address, a hashed password if you sign up with email, and an optional profile image.
  - category: contact
    text: Reservation email , when you reserve a spot from the website.
  - category: financial
    text: subscription status and customer identifiers from RevenueCat and Stripe, and invoice records.
  - category: location
    text: approximate location derived from your IP address
  - category: device
    text: device and browser type, collected through analytics cookies on the website and the web app.
  - category: behavioral
    text: 'App activity : your watchlist and how you use features'
  - category: other
    text: 'Authentication data : session and refresh tokens'
  deletion:
    route: in-app account screen or email
    text: You can delete your account at any time from the account screen in the app.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: contract performance
    text: 'To create and run your account and provide the Service, and to process your subscription: performance of a contract with you.'
  - purpose: security and abuse prevention
    text: 'To keep the Service secure, prevent abuse, and debug: our legitimate interests.'
  - purpose: analytics
    text: 'To measure traffic and understand how the website and app are used through analytics: your consent for non-essential cookies where consent is required, and otherwise our legitimate interest in understanding usage in aggregate.'
  - purpose: advertising measurement
    text: 'To measure whether our ads work, for example whether a Google ad click led to a signup or a trial: your consent where consent is required, and otherwise our legitimate interest in measuring our own marketing.'
  - purpose: tax and accounting
    text: 'To keep tax and accounting records such as invoices: compliance with a legal obligation.'
  residency:
  - region: EU
    text: PostHog provides product analytics, hosted in the EU
  retention:
  - period: while your account is open, and for a short period after you delete it
    scope: account data
    text: 'Account data: while your account is open, and for a short period after you delete it.'
  - period: until they expire or you sign out
    scope: authentication tokens
    text: 'Authentication tokens: until they expire or you sign out.'
  - period: for as long as Bulgarian law requires us to keep them
    scope: invoices and tax records
    text: 'Invoices and tax records: for as long as Bulgarian law requires us to keep them.'
  - period: per the defaults of our hosting provider
    scope: logs
    text: 'Logs: per the defaults of our hosting provider.'
  rights:
  - right: access, correction, deletion, portability, objection and restriction
    text: the right to access, correct, delete, or port your information, and to object to or restrict processing
  - right: complaint to data protection authority
    text: You also have the right to complain to your local data protection authority.
  role:
    text: Mayako LTD is the data controller.
    value: controller
  sale_or_sharing:
    stance: prohibited
    text: We do not sell your information.
  subprocessors:
    text: null
    url: null
  transfers:
  - mechanism: SCC
    text: Where your information is transferred outside the EEA, the transfer is covered by appropriate safeguards, such as the European Commission’s standard contractual clauses or an applicable adequacy framework.
  - mechanism: adequacy
    text: an applicable adequacy framework
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Quantral
provenance_date: '2026-11-10'
provider_name: Quantral
provider_slug: quantral
slug: quantral-privacy-policy
source_date: '2026-11-10'
source_filename: quantral-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://quantral.com/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Quantral\naid: quantral\nurl: https://quantral.com/privacy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: controller\n  text: Mayako LTD is the data controller.\ndata_categories:\n- category: identifying\n  text: your name, email address, a hashed password if you sign up with email, and an optional profile image.\n- category: contact\n  text: Reservation email , when you reserve a spot from the website.\n- category: financial\n  text: subscription status and customer identifiers from RevenueCat and Stripe, and invoice records.\n- category: location\n  text: approximate location derived from your IP address\n\
  - category: device\n  text: device and browser type, collected through analytics cookies on the website and the web app.\n- category: behavioral\n  text: 'App activity : your watchlist and how you use features'\n- category: other\n  text: 'Authentication data : session and refresh tokens'\npurposes:\n- purpose: contract performance\n  text: 'To create and run your account and provide the Service, and to process your subscription: performance of\n    a contract with you.'\n- purpose: security and abuse prevention\n  text: 'To keep the Service secure, prevent abuse, and debug: our legitimate interests.'\n- purpose: analytics\n  text: 'To measure traffic and understand how the website and app are used through analytics: your consent for\n    non-essential cookies where consent is required, and otherwise our legitimate interest in understanding usage\n    in aggregate.'\n- purpose: advertising measurement\n  text: 'To measure whether our ads work, for example whether a Google ad click led\
  \ to a signup or a trial: your\n    consent where consent is required, and otherwise our legitimate interest in measuring our own marketing.'\n- purpose: tax and accounting\n  text: 'To keep tax and accounting records such as invoices: compliance with a legal obligation.'\nretention:\n- scope: account data\n  period: while your account is open, and for a short period after you delete it\n  text: 'Account data: while your account is open, and for a short period after you delete it.'\n- scope: authentication tokens\n  period: until they expire or you sign out\n  text: 'Authentication tokens: until they expire or you sign out.'\n- scope: invoices and tax records\n  period: for as long as Bulgarian law requires us to keep them\n  text: 'Invoices and tax records: for as long as Bulgarian law requires us to keep them.'\n- scope: logs\n  period: per the defaults of our hosting provider\n  text: 'Logs: per the defaults of our hosting provider.'\nresidency:\n- region: EU\n  text: PostHog provides\
  \ product analytics, hosted in the EU\ntransfers:\n- mechanism: SCC\n  text: Where your information is transferred outside the EEA, the transfer is covered by appropriate safeguards,\n    such as the European Commission’s standard contractual clauses or an applicable adequacy framework.\n- mechanism: adequacy\n  text: an applicable adequacy framework\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: in-app account screen or email\n  text: You can delete your account at any time from the account screen in the app.\nrights:\n- right: access, correction, deletion, portability, objection and restriction\n  text: the right to access, correct, delete, or port your information, and to object to or restrict processing\n- right: complaint to data protection authority\n  text: You also have the right to complain to your local data protection authority.\nsale_or_sharing:\n  stance: prohibited\n  text: We do not sell your information.\n"
source_yaml_url: https://artifacts.apis.io/quantral/privacy/quantral-privacy-policy.yml
stated_fields:
- role
- data_categories
- purposes
- retention
- residency
- transfers
- deletion
- rights
- sale_or_sharing
summary_line: 24 quoted statements, read from Quantral's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Finance
- Data
- Analytics
- Artificial Intelligence
---
