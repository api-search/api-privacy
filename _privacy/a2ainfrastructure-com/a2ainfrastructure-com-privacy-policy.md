---
api_specs:
- filename: a2ainfrastructure-com-audit-api-openapi.yml
  format: yaml
  label: A2A Infrastructure Audit API
  slug: a2ainfrastructure-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2ainfrastructure-com/openapi/a2ainfrastructure-com-audit-api-openapi.yml
- filename: a2ainfrastructure-com-docs-api-openapi.yml
  format: yaml
  label: A2A Infrastructure Docs API
  slug: a2ainfrastructure-com-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2ainfrastructure-com/openapi/a2ainfrastructure-com-docs-api-openapi.yml
- filename: a2ainfrastructure-com-evaluate-api-openapi.yml
  format: yaml
  label: A2A Infrastructure Evaluate API
  slug: a2ainfrastructure-com-evaluate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2ainfrastructure-com/openapi/a2ainfrastructure-com-evaluate-api-openapi.yml
- filename: a2ainfrastructure-com-signup-api-openapi.yml
  format: yaml
  label: A2A Infrastructure Signup API
  slug: a2ainfrastructure-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2ainfrastructure-com/openapi/a2ainfrastructure-com-signup-api-openapi.yml
- filename: a2ainfrastructure-com-usage-api-openapi.yml
  format: yaml
  label: A2A Infrastructure Usage API
  slug: a2ainfrastructure-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2ainfrastructure-com/openapi/a2ainfrastructure-com-usage-api-openapi.yml
claim_count: 26
description: ''
doc:
  data_categories:
  - category: identifying
    text: Account details (name, email address, password)
  - category: financial
    text: Payment information (processed securely via Stripe)
  - category: location
    text: IP address and approximate location
  - category: device
    text: Browser type, device type, and operating system
  - category: behavioral
    text: Pages visited, features used, and session duration
  - category: communication
    text: Communications with our support team
  deletion:
    route: Request deletion via Data Protection Officer or account termination
    text: Account data is deleted within 90 days of termination
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: Provide and maintain the Service
    text: Provide, operate, and maintain the Service
  - purpose: Process transactions and billing
    text: Process transactions and send billing notifications
  - purpose: Fraud and security
    text: Detect, prevent, and address fraud or security issues
  - purpose: Analytics and improvement
    text: Analyse usage to improve the Service
  retention:
  - period: 45 days
    scope: Usage counters
    text: Usage counters are retained for 45 days and auto-expire
  - period: 90 days
    scope: Account data
    text: Account data is deleted within 90 days of termination
  - period: 30 days
    scope: Data export window
    text: You may request a data export within 30 days of account termination
  rights:
  - right: Access
    text: Right of access — request a copy of the personal data we hold about you
  - right: Rectification
    text: Right to rectification — request correction of inaccurate data
  - right: Erasure
    text: Right to erasure — request deletion of your personal data ("right to be forgotten")
  - right: Restriction
    text: Right to restrict processing — request that we limit how we use your data
  - right: Portability
    text: Right to data portability — receive your data in a structured, machine-readable format (use our data export API)
  - right: Object
    text: Right to object — object to processing based on legitimate interests
  - right: Withdraw consent
    text: Right to withdraw consent — withdraw consent at any time where processing is based on consent
  - right: Delete (CCPA)
    text: Right to delete — request deletion of your personal information
  - right: Opt-out of sale (CCPA)
    text: Right to opt-out — opt out of the sale of personal information (we do not sell personal data)
  role:
    text: Tyga.Cloud Ltd (company number 14643275), registered in England and Wales ("we", "us", "our"), collects, uses, and protects personal data
    value: controller
  sale_or_sharing:
    stance: prohibited
    text: We do not sell your personal data.
  subprocessors:
    text: null
    url: null
  transfers:
  - mechanism: SCC
    text: including Standard Contractual Clauses (SCCs) approved by the UK Information Commissioner's Office
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: A2A Infrastructure
provenance_date: '2026-11-09'
provider_name: A2A Infrastructure
provider_slug: a2ainfrastructure-com
slug: a2ainfrastructure-com-privacy-policy
source_date: '2026-11-09'
source_filename: a2ainfrastructure-com-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://a2ainfrastructure.com/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: A2A Infrastructure\naid: a2ainfrastructure-com\nurl: https://a2ainfrastructure.com/privacy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: controller\n  text: Tyga.Cloud Ltd (company number 14643275), registered in England and Wales (\"we\", \"us\", \"our\"), collects,\n    uses, and protects personal data\ndata_categories:\n- category: identifying\n  text: Account details (name, email address, password)\n- category: financial\n  text: Payment information (processed securely via Stripe)\n- category: location\n  text: IP address and approximate location\n- category: device\n  text: Browser type, device type, and\
  \ operating system\n- category: behavioral\n  text: Pages visited, features used, and session duration\n- category: communication\n  text: Communications with our support team\npurposes:\n- purpose: Provide and maintain the Service\n  text: Provide, operate, and maintain the Service\n- purpose: Process transactions and billing\n  text: Process transactions and send billing notifications\n- purpose: Fraud and security\n  text: Detect, prevent, and address fraud or security issues\n- purpose: Analytics and improvement\n  text: Analyse usage to improve the Service\nretention:\n- scope: Usage counters\n  period: 45 days\n  text: Usage counters are retained for 45 days and auto-expire\n- scope: Account data\n  period: 90 days\n  text: Account data is deleted within 90 days of termination\n- scope: Data export window\n  period: 30 days\n  text: You may request a data export within 30 days of account termination\nresidency: []\ntransfers:\n- mechanism: SCC\n  text: including Standard Contractual\
  \ Clauses (SCCs) approved by the UK Information Commissioner's Office\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: Request deletion via Data Protection Officer or account termination\n  text: Account data is deleted within 90 days of termination\nrights:\n- right: Access\n  text: Right of access — request a copy of the personal data we hold about you\n- right: Rectification\n  text: Right to rectification — request correction of inaccurate data\n- right: Erasure\n  text: Right to erasure — request deletion of your personal data (\"right to be forgotten\")\n- right: Restriction\n  text: Right to restrict processing — request that we limit how we use your data\n- right: Portability\n  text: Right to data portability — receive your data in a structured, machine-readable format (use our data export\n    API)\n- right: Object\n  text: Right to object — object to processing based on legitimate interests\n- right: Withdraw\
  \ consent\n  text: Right to withdraw consent — withdraw consent at any time where processing is based on consent\n- right: Delete (CCPA)\n  text: Right to delete — request deletion of your personal information\n- right: Opt-out of sale (CCPA)\n  text: Right to opt-out — opt out of the sale of personal information (we do not sell personal data)\nsale_or_sharing:\n  stance: prohibited\n  text: We do not sell your personal data.\n"
source_yaml_url: https://artifacts.apis.io/a2ainfrastructure-com/privacy/a2ainfrastructure-com-privacy-policy.yml
stated_fields:
- role
- data_categories
- purposes
- retention
- transfers
- deletion
- rights
- sale_or_sharing
summary_line: 26 quoted statements, read from A2A Infrastructure's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Compliance
- Enterprise
- Governance
- Infrastructure
---
