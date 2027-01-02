---
api_specs:
- filename: worthune-book-scan-api-openapi.yml
  format: yaml
  label: Worthune Book Scan API
  slug: worthune-book-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-book-scan-api-openapi.yml
- filename: worthune-decisions-api-openapi.yml
  format: yaml
  label: Worthune Decisions API
  slug: worthune-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-decisions-api-openapi.yml
- filename: worthune-embed-tokens-api-openapi.yml
  format: yaml
  label: Worthune Embed Tokens API
  slug: worthune-embed-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-embed-tokens-api-openapi.yml
- filename: worthune-evals-api-openapi.yml
  format: yaml
  label: Worthune Evals API
  slug: worthune-evals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-evals-api-openapi.yml
- filename: worthune-grade-api-openapi.yml
  format: yaml
  label: Worthune Grade API
  slug: worthune-grade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-grade-api-openapi.yml
- filename: worthune-households-api-openapi.yml
  format: yaml
  label: Worthune Households API
  slug: worthune-households-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-households-api-openapi.yml
- filename: worthune-models-api-openapi.yml
  format: yaml
  label: Worthune Models API
  slug: worthune-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-models-api-openapi.yml
- filename: worthune-openapi-json-api-openapi.yml
  format: yaml
  label: Worthune Openapi.json API
  slug: worthune-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-openapi-json-api-openapi.yml
- filename: worthune-project-api-openapi.yml
  format: yaml
  label: Worthune Project API
  slug: worthune-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-project-api-openapi.yml
- filename: worthune-records-api-openapi.yml
  format: yaml
  label: Worthune Records API
  slug: worthune-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-records-api-openapi.yml
- filename: worthune-telemetry-api-openapi.yml
  format: yaml
  label: Worthune Telemetry API
  slug: worthune-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-telemetry-api-openapi.yml
- filename: worthune-verify-api-openapi.yml
  format: yaml
  label: Worthune Verify API
  slug: worthune-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthune/openapi/worthune-verify-api-openapi.yml
claim_count: 21
description: ''
doc:
  data_categories:
  - category: identifying
    text: Name and email address
  - category: identifying
    text: Login credentials
  - category: device
    text: IP address and browser type
  - category: device
    text: Device identifiers
  - category: behavioral
    text: Session activity and pages viewed
  - category: financial
    text: Financial assumptions and planning variables
  - category: financial
    text: Billing details our payment processor (Stripe) provides
  deletion:
    route: Request deletion, or delete through the API or by closing the account
    text: Users may request deletion subject to legal retention obligations.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: Compute scenario outputs
    text: We use the inputs you provide to compute scenario outputs
  - purpose: Newsletters and product updates
    text: we may send newsletters, product updates, educational content, and feature announcements
  residency:
  - region: United States
    text: If you access the Services from outside the United States, you consent to transfer and processing in the United States.
  retention:
  - period: five (5) years
    scope: Account and scenario data
    text: We retain account and scenario data while your account remains active, and for up to five (5) years after account cancellation
  - period: 30 days
    scope: Soft-deleted FinFounders saved versions
    text: soft-deleted rows are permanently purged after 30 days and cannot be recovered
  rights:
  - right: Access
    text: Access to personal data
  - right: Correction
    text: Correction of inaccurate data
  - right: Deletion
    text: Deletion of personal data
  - right: Export or portability
    text: Export / portability
  - right: Withdrawal of consent
    text: Withdrawal of consent
  - right: Restriction
    text: Restriction of processing
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: prohibited
    text: We do not sell personal data.
  subprocessors:
    text: null
    url: null
  transfers:
  - mechanism: other
    text: you consent to transfer and processing in the United States
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Worthune
provenance_date: '2026-11-10'
provider_name: Worthune
provider_slug: worthune
slug: worthune-privacy-policy
source_date: '2026-11-10'
source_filename: worthune-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://worthune.com/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Worthune\naid: worthune\nurl: https://worthune.com/privacy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: identifying\n  text: Name and email address\n- category: identifying\n  text: Login credentials\n- category: device\n  text: IP address and browser type\n- category: device\n  text: Device identifiers\n- category: behavioral\n  text: Session activity and pages viewed\n- category: financial\n  text: Financial assumptions and planning variables\n- category: financial\n  text: Billing details our payment processor (Stripe) provides\npurposes:\n- purpose:\
  \ Compute scenario outputs\n  text: We use the inputs you provide to compute scenario outputs\n- purpose: Newsletters and product updates\n  text: we may send newsletters, product updates, educational content, and feature announcements\nretention:\n- scope: Account and scenario data\n  period: five (5) years\n  text: We retain account and scenario data while your account remains active, and for up to five (5) years after\n    account cancellation\n- scope: Soft-deleted FinFounders saved versions\n  period: 30 days\n  text: soft-deleted rows are permanently purged after 30 days and cannot be recovered\nresidency:\n- region: United States\n  text: If you access the Services from outside the United States, you consent to transfer and processing in the\n    United States.\ntransfers:\n- mechanism: other\n  text: you consent to transfer and processing in the United States\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: Request\
  \ deletion, or delete through the API or by closing the account\n  text: Users may request deletion subject to legal retention obligations.\nrights:\n- right: Access\n  text: Access to personal data\n- right: Correction\n  text: Correction of inaccurate data\n- right: Deletion\n  text: Deletion of personal data\n- right: Export or portability\n  text: Export / portability\n- right: Withdrawal of consent\n  text: Withdrawal of consent\n- right: Restriction\n  text: Restriction of processing\nsale_or_sharing:\n  stance: prohibited\n  text: We do not sell personal data.\n"
source_yaml_url: https://artifacts.apis.io/worthune/privacy/worthune-privacy-policy.yml
stated_fields:
- data_categories
- purposes
- retention
- residency
- transfers
- deletion
- rights
- sale_or_sharing
summary_line: 21 quoted statements, read from Worthune's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Finance
- WealthTech
- Platform
---
