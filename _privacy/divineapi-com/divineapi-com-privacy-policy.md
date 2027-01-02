---
api_specs:
- filename: divineapi-com-daily-tarot-api-openapi.yml
  format: yaml
  label: DivineAPI Daily Tarot API
  slug: divineapi-com-daily-tarot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/divineapi-com/openapi/divineapi-com-daily-tarot-api-openapi.yml
- filename: divineapi-com-fortune-cookie-api-openapi.yml
  format: yaml
  label: DivineAPI Fortune Cookie API
  slug: divineapi-com-fortune-cookie-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/divineapi-com/openapi/divineapi-com-fortune-cookie-api-openapi.yml
- filename: divineapi-com-indian-api-api-openapi.yml
  format: yaml
  label: DivineAPI Indian API
  slug: divineapi-com-indian-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/divineapi-com/openapi/divineapi-com-indian-api-api-openapi.yml
- filename: divineapi-com-reports-api-openapi.yml
  format: yaml
  label: DivineAPI Reports API
  slug: divineapi-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/divineapi-com/openapi/divineapi-com-reports-api-openapi.yml
- filename: divineapi-com-western-api-api-openapi.yml
  format: yaml
  label: DivineAPI Western API
  slug: divineapi-com-western-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/divineapi-com/openapi/divineapi-com-western-api-api-openapi.yml
- filename: divineapi-com-western-api-openapi.yml
  format: yaml
  label: DivineAPI Western API
  slug: divineapi-com-western-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/divineapi-com/openapi/divineapi-com-western-api-openapi.yml
- filename: divineapi-com-wisdom-reading-api-openapi.yml
  format: yaml
  label: DivineAPI Wisdom Reading API
  slug: divineapi-com-wisdom-reading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/divineapi-com/openapi/divineapi-com-wisdom-reading-api-openapi.yml
claim_count: 23
description: ''
doc:
  data_categories:
  - category: contact
    text: Your name, contact details, and email address.
  - category: demographic
    text: Locality details such as a postcode.
  - category: behavioral
    text: Personal information related to your likes and interests.
  - category: other
    text: Other information required for surveys and feedback.
  deletion:
    route: Written request or email to admin@divineapi.com
    text: Customer account records are kept for the life of the account and deleted within 7 days of a written request.
  dpa:
    available: true
    text: under our Data Processing Agreement at https://divineapi.com/legal/dpa .
    url: https://divineapi.com/legal/dpa
  purposes:
  - purpose: Maintain profile for tailored results
    text: Maintain a record of your profile to provide tailored results.
  - purpose: Service improvement
    text: Improve our existing standards and work ethics.
  - purpose: Email updates
    text: Send regular updates via email or messages about the latest developments at DivineAPI.
  - purpose: Customize results
    text: Customize results and services to match your preferences.
  residency:
  - region: India
    text: 'Our infrastructure is in India: AWS in Mumbai (ap-south-1) for the database and backups, and DigitalOcean in Bangalore for application hosting.'
  retention:
  - period: 90 days
    scope: API request logs, PDF report content, chatbot sessions and error logs
    text: API request logs, PDF report content, chatbot sessions and error logs are deleted from live systems within 90 days.
  - period: null
    scope: Backups
    text: Backups are held for disaster recovery on a rolling 90-day window.
  - period: null
    scope: Customer account records
    text: Customer account records are kept for the life of the account and deleted within 7 days of a written request.
  - period: up to 8 years
    scope: Invoices and payment records
    text: Invoices and payment records are kept for the period Indian tax and accounting law requires, currently up to 8 years from the end of the financial year.
  rights:
  - right: access, correct, delete, restrict
    text: If you are in the EU or UK you have the right to access, correct, delete or restrict the processing of your personal data
  - right: object to legitimate interests processing
    text: to object to processing based on legitimate interests
  - right: data portability
    text: to receive your data in a portable format
  - right: withdraw consent
    text: and to withdraw consent.
  - right: complain to data protection authority
    text: You also have the right to complain to your local data protection authority.
  role:
    text: As a controller , for our own customers
    value: both
  sale_or_sharing:
    stance: unstated
    text: null
  subprocessors:
    text: The third parties that help us run the service, what they do and where they are located are listed at https://divineapi.com/legal/subprocessors .
    url: https://divineapi.com/legal/subprocessors
  transfers:
  - mechanism: SCC
    text: For our own customers we rely on the EU Standard Contractual Clauses and the UK International Data Transfer Addendum.
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: divineapi-com
provenance_date: '2026-11-09'
provider_name: DivineAPI
provider_slug: divineapi-com
slug: divineapi-com-privacy-policy
source_date: '2026-11-09'
source_filename: divineapi-com-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://divineapi.com/privacy-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: divineapi-com\naid: divineapi-com\nurl: https://divineapi.com/privacy-policy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: both\n  text: As a controller , for our own customers\ndata_categories:\n- category: contact\n  text: Your name, contact details, and email address.\n- category: demographic\n  text: Locality details such as a postcode.\n- category: behavioral\n  text: Personal information related to your likes and interests.\n- category: other\n  text: Other information required for surveys and feedback.\npurposes:\n- purpose: Maintain profile for tailored results\n  text: Maintain a record of your profile\
  \ to provide tailored results.\n- purpose: Service improvement\n  text: Improve our existing standards and work ethics.\n- purpose: Email updates\n  text: Send regular updates via email or messages about the latest developments at DivineAPI.\n- purpose: Customize results\n  text: Customize results and services to match your preferences.\nretention:\n- scope: API request logs, PDF report content, chatbot sessions and error logs\n  period: 90 days\n  text: API request logs, PDF report content, chatbot sessions and error logs are deleted from live systems within\n    90 days.\n- scope: Backups\n  period: null\n  text: Backups are held for disaster recovery on a rolling 90-day window.\n- scope: Customer account records\n  period: null\n  text: Customer account records are kept for the life of the account and deleted within 7 days of a written request.\n- scope: Invoices and payment records\n  period: up to 8 years\n  text: Invoices and payment records are kept for the period Indian tax and\
  \ accounting law requires, currently up\n    to 8 years from the end of the financial year.\nresidency:\n- region: India\n  text: 'Our infrastructure is in India: AWS in Mumbai (ap-south-1) for the database and backups, and DigitalOcean\n    in Bangalore for application hosting.'\ntransfers:\n- mechanism: SCC\n  text: For our own customers we rely on the EU Standard Contractual Clauses and the UK International Data Transfer\n    Addendum.\nsubprocessors:\n  url: https://divineapi.com/legal/subprocessors\n  text: The third parties that help us run the service, what they do and where they are located are listed at https://divineapi.com/legal/subprocessors\n    .\ndpa:\n  available: true\n  url: https://divineapi.com/legal/dpa\n  text: under our Data Processing Agreement at https://divineapi.com/legal/dpa .\ndeletion:\n  route: Written request or email to admin@divineapi.com\n  text: Customer account records are kept for the life of the account and deleted within 7 days of a written request.\n\
  rights:\n- right: access, correct, delete, restrict\n  text: If you are in the EU or UK you have the right to access, correct, delete or restrict the processing of your\n    personal data\n- right: object to legitimate interests processing\n  text: to object to processing based on legitimate interests\n- right: data portability\n  text: to receive your data in a portable format\n- right: withdraw consent\n  text: and to withdraw consent.\n- right: complain to data protection authority\n  text: You also have the right to complain to your local data protection authority.\nsale_or_sharing:\n  stance: unstated\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/divineapi-com/privacy/divineapi-com-privacy-policy.yml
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
summary_line: 23 quoted statements, read from divineapi-com's own page on 2026-11-09.
synthetic: false
tags:
- Astrology
- Data
- Developers
- Platform
- Horoscope
- Numerology
- Tarot
- Vedic Astrology
- Western Astrology
- API Platform
---
