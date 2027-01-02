---
api_specs:
- filename: vast-ai-accounts-api-openapi.yml
  format: yaml
  label: Vast.ai Accounts API
  slug: vast-ai-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-accounts-api-openapi.yml
- filename: vast-ai-billing-api-openapi.yml
  format: yaml
  label: Vast.ai Billing API
  slug: vast-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-billing-api-openapi.yml
- filename: vast-ai-instances-api-openapi.yml
  format: yaml
  label: Vast.ai Instances API
  slug: vast-ai-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-instances-api-openapi.yml
- filename: vast-ai-machines-api-openapi.yml
  format: yaml
  label: Vast.ai Machines API
  slug: vast-ai-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-machines-api-openapi.yml
- filename: vast-ai-network-volumes-api-openapi.yml
  format: yaml
  label: Vast.ai Network Volumes API
  slug: vast-ai-network-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-network-volumes-api-openapi.yml
- filename: vast-ai-search-api-openapi.yml
  format: yaml
  label: Vast.ai Search API
  slug: vast-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-search-api-openapi.yml
- filename: vast-ai-serverless-api-openapi.yml
  format: yaml
  label: Vast.ai Serverless API
  slug: vast-ai-serverless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-serverless-api-openapi.yml
- filename: vast-ai-team-api-openapi.yml
  format: yaml
  label: Vast.ai Team API
  slug: vast-ai-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-team-api-openapi.yml
- filename: vast-ai-templates-api-openapi.yml
  format: yaml
  label: Vast.ai Templates API
  slug: vast-ai-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-templates-api-openapi.yml
- filename: vast-ai-volumes-api-openapi.yml
  format: yaml
  label: Vast.ai Volumes API
  slug: vast-ai-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-volumes-api-openapi.yml
- filename: vast-ai-notifications-api-openapi.yml
  format: yaml
  label: Vast.ai Notifications API
  slug: vast-ai-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-ai/openapi/vast-ai-notifications-api-openapi.yml
claim_count: 22
description: ''
doc:
  data_categories:
  - category: contact
    text: That information may include each user’s name, address, email address and telephone number
  - category: financial
    text: financial information such as your payment method (valid credit card number, type, expiration date or other financial information)
  - category: device
    text: Internet Protocol (IP) address, operating system, br/owser type
  - category: behavioral
    text: information about your interests and activities
  - category: demographic
    text: your gender, age, date of birth, username, hometown and other demographic or relevant information
  deletion:
    route: account settings or contacting Company
    text: Upon your request, we will deactivate or delete your account and contact information from our active databases.
  dpa:
    available: true
    text: we adhere to our standard Data Protection Agreement, which can be accessed here
    url: null
  purposes:
  - purpose: deliver requested products and services
    text: (1) to deliver the products and services that you have requested
  - purpose: analytics and website improvement
    text: Company analyzes Non-Personally-Identifying Information gathered from users of the Website to help Company better understand how the Website is being used.
  - purpose: targeted advertising
    text: to develop and display content and advertising tailored to your interests on the Website and other sites
  residency:
  - region: United States
    text: The Website is hosted in the United States of America and is subject to U.S. state and federal law.
  retention:
  - period: as long as you have an account or profile
    scope: personal data
    text: We will retain your Personal Data for as long as you have an account or profile with us.
  - period: indefinitely
    scope: aggregated or anonymous data
    text: for data that has been aggregated or otherwise rendered anonymous in such a manner that you are no longer identifiable, indefinitely.
  rights:
  - right: access and update
    text: the right to access and update your Personal Data
  - right: restriction
    text: restrict how it is used
  - right: portability
    text: transfer certain Personal Data to another controller
  - right: withdraw consent
    text: withdraw your consent at any time
  - right: erasure
    text: the right to have us erase certain Personal Data about you
  - right: complaint
    text: You may also have the right to complain to a supervisory authority about our processing of your Personal Data.
  role:
    text: Vast.ai is the data controller of the Personal Data you provide on or through our Site.
    value: both
  sale_or_sharing:
    stance: conditional
    text: We may also share it with third parties and our affiliate companies to develop and deliver targeted advertising on the Website and on websites of third parties.
  subprocessors:
    text: null
    url: null
  transfers:
  - mechanism: SCC
    text: the Standard Contractual Clauses adopted by the European Commission
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Vast.ai
provenance_date: '2026-11-10'
provider_name: Vast.ai
provider_slug: vast-ai
slug: vast-ai-privacy-policy
source_date: '2026-11-10'
source_filename: vast-ai-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://vast.ai/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Vast.ai\naid: vast-ai\nurl: https://vast.ai/privacy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: both\n  text: Vast.ai is the data controller of the Personal Data you provide on or through our Site.\ndata_categories:\n- category: contact\n  text: That information may include each user’s name, address, email address and telephone number\n- category: financial\n  text: financial information such as your payment method (valid credit card number, type, expiration date or other\n    financial information)\n- category: device\n  text: Internet Protocol (IP) address, operating system, br/owser type\n- category: behavioral\n\
  \  text: information about your interests and activities\n- category: demographic\n  text: your gender, age, date of birth, username, hometown and other demographic or relevant information\npurposes:\n- purpose: deliver requested products and services\n  text: (1) to deliver the products and services that you have requested\n- purpose: analytics and website improvement\n  text: Company analyzes Non-Personally-Identifying Information gathered from users of the Website to help Company\n    better understand how the Website is being used.\n- purpose: targeted advertising\n  text: to develop and display content and advertising tailored to your interests on the Website and other sites\nretention:\n- scope: personal data\n  period: as long as you have an account or profile\n  text: We will retain your Personal Data for as long as you have an account or profile with us.\n- scope: aggregated or anonymous data\n  period: indefinitely\n  text: for data that has been aggregated or otherwise rendered\
  \ anonymous in such a manner that you are no longer\n    identifiable, indefinitely.\nresidency:\n- region: United States\n  text: The Website is hosted in the United States of America and is subject to U.S. state and federal law.\ntransfers:\n- mechanism: SCC\n  text: the Standard Contractual Clauses adopted by the European Commission\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: true\n  url: null\n  text: we adhere to our standard Data Protection Agreement, which can be accessed here\ndeletion:\n  route: account settings or contacting Company\n  text: Upon your request, we will deactivate or delete your account and contact information from our active databases.\nrights:\n- right: access and update\n  text: the right to access and update your Personal Data\n- right: restriction\n  text: restrict how it is used\n- right: portability\n  text: transfer certain Personal Data to another controller\n- right: withdraw consent\n  text: withdraw your consent at any time\n- right:\
  \ erasure\n  text: the right to have us erase certain Personal Data about you\n- right: complaint\n  text: You may also have the right to complain to a supervisory authority about our processing of your Personal\n    Data.\nsale_or_sharing:\n  stance: conditional\n  text: We may also share it with third parties and our affiliate companies to develop and deliver targeted advertising\n    on the Website and on websites of third parties.\n"
source_yaml_url: https://artifacts.apis.io/vast-ai/privacy/vast-ai-privacy-policy.yml
stated_fields:
- role
- data_categories
- purposes
- retention
- residency
- transfers
- dpa
- deletion
- rights
- sale_or_sharing
summary_line: 22 quoted statements, read from Vast.ai's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Cloud
- Compute
- GPU
- Machine Learning
- Marketplace
- Serverless
---
