---
api_specs:
- filename: amber-electric-amber-api-openapi.yml
  format: yaml
  label: Amber Electric Amber API
  slug: amber-electric-amber-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amber-electric/openapi/amber-electric-amber-api-openapi.yml
- filename: amber-electric-sites-api-openapi.yml
  format: yaml
  label: Amber Electric Sites API
  slug: amber-electric-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amber-electric/openapi/amber-electric-sites-api-openapi.yml
- filename: amber-electric-state-api-openapi.yml
  format: yaml
  label: Amber Electric State API
  slug: amber-electric-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amber-electric/openapi/amber-electric-state-api-openapi.yml
claim_count: 18
description: ''
doc:
  data_categories:
  - category: identifying
    text: your name, your date of birth, your address, email address, telephone number
  - category: financial
    text: payment details to enable direct debit payments of your electricity bills
  - category: location
    text: information about the energy consumption at the premises
  - category: demographic
    text: concession details (if applicable), health information (if applicable, for example if life support equipment is used at your address)
  - category: behavioral
    text: information on how you use our website or the Amber app
  - category: device
    text: data (Usage Data) through energy resources at your premises, including your household battery system, hot water system, pool pump or other appliance that generates data
  deletion:
    route: request via email to info@amber.com.au
    text: If you think that we are holding inaccurate information, you can ask us to change or delete it.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: service provision
    text: setting up and maintaining your electricity supply
  - purpose: marketing
    text: emailing you with relevant information about your account with us, or about products and services we offer which may benefit you
  - purpose: credit checks and debt collection
    text: carrying out credit checks, receiving payments and collecting debts
  - purpose: aggregate sharing
    text: Amber may from time to time, anonymise and aggregate your Usage Data with other data it collects, and share this aggregated data with other third parties including Government agencies, regulators and energy suppliers.
  residency:
  - region: outside Australia
    text: it may be necessary to transfer information outside of Australia in order to process it and provide our services to you (for example when storing information using cloud service providers)
  retention:
  - period: null
    scope: regulatory records
    text: This is subject to our regulatory obligations which require us to hold certain types of information for specified time periods.
  rights:
  - right: access
    text: You can ask us to share with you the information we hold about you.
  - right: correction or deletion
    text: If you think that we are holding inaccurate information, you can ask us to change or delete it.
  - right: opt out of marketing
    text: you can opt out of these communications at any time by emailing info@amber.com.au
  - right: complaints
    text: If you feel we have not complied with this policy or our Privacy Obligations please contact us so we can investigate.
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: unstated
    text: null
  subprocessors:
    text: null
    url: null
  transfers:
  - mechanism: other
    text: The countries it may be necessary to transfer personal data to include the United States of America.
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Amber Electric
provenance_date: '2026-11-09'
provider_name: Amber Electric
provider_slug: amber-electric
slug: amber-electric-privacy-policy
source_date: '2026-11-09'
source_filename: amber-electric-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://www.amber.com.au/legal/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Amber Electric\naid: amber-electric\nurl: https://www.amber.com.au/legal/privacy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: identifying\n  text: your name, your date of birth, your address, email address, telephone number\n- category: financial\n  text: payment details to enable direct debit payments of your electricity bills\n- category: location\n  text: information about the energy consumption at the premises\n- category: demographic\n  text: concession details (if applicable), health information (if applicable, for example if life support equipment\n\
  \    is used at your address)\n- category: behavioral\n  text: information on how you use our website or the Amber app\n- category: device\n  text: data (Usage Data) through energy resources at your premises, including your household battery system, hot\n    water system, pool pump or other appliance that generates data\npurposes:\n- purpose: service provision\n  text: setting up and maintaining your electricity supply\n- purpose: marketing\n  text: emailing you with relevant information about your account with us, or about products and services we offer\n    which may benefit you\n- purpose: credit checks and debt collection\n  text: carrying out credit checks, receiving payments and collecting debts\n- purpose: aggregate sharing\n  text: Amber may from time to time, anonymise and aggregate your Usage Data with other data it collects, and share\n    this aggregated data with other third parties including Government agencies, regulators and energy suppliers.\nretention:\n- scope: regulatory\
  \ records\n  period: null\n  text: This is subject to our regulatory obligations which require us to hold certain types of information for\n    specified time periods.\nresidency:\n- region: outside Australia\n  text: it may be necessary to transfer information outside of Australia in order to process it and provide our\n    services to you (for example when storing information using cloud service providers)\ntransfers:\n- mechanism: other\n  text: The countries it may be necessary to transfer personal data to include the United States of America.\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: request via email to info@amber.com.au\n  text: If you think that we are holding inaccurate information, you can ask us to change or delete it.\nrights:\n- right: access\n  text: You can ask us to share with you the information we hold about you.\n- right: correction or deletion\n  text: If you think that we are holding inaccurate\
  \ information, you can ask us to change or delete it.\n- right: opt out of marketing\n  text: you can opt out of these communications at any time by emailing info@amber.com.au\n- right: complaints\n  text: If you feel we have not complied with this policy or our Privacy Obligations please contact us so we can\n    investigate.\nsale_or_sharing:\n  stance: unstated\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/amber-electric/privacy/amber-electric-privacy-policy.yml
stated_fields:
- data_categories
- purposes
- retention
- residency
- transfers
- deletion
- rights
summary_line: 18 quoted statements, read from Amber Electric's own page on 2026-11-09.
synthetic: false
tags:
- Energy
- Australia
- Electricity
- Utilities
- Consumer Data Right
- Energy Markets
- Renewables
- Solar
- Batteries
- DER
- Smart Metering
- Wholesale Pricing
---
