---
api_specs:
- filename: gpu-nz-account-api-openapi.yml
  format: yaml
  label: gpu.nz Account API
  slug: gpu-nz-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpu-nz/openapi/gpu-nz-account-api-openapi.yml
- filename: gpu-nz-auth-api-openapi.yml
  format: yaml
  label: gpu.nz Auth API
  slug: gpu-nz-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpu-nz/openapi/gpu-nz-auth-api-openapi.yml
- filename: gpu-nz-catalog-api-openapi.yml
  format: yaml
  label: gpu.nz Catalog API
  slug: gpu-nz-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpu-nz/openapi/gpu-nz-catalog-api-openapi.yml
- filename: gpu-nz-instances-api-openapi.yml
  format: yaml
  label: gpu.nz Instances API
  slug: gpu-nz-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpu-nz/openapi/gpu-nz-instances-api-openapi.yml
- filename: gpu-nz-keys-api-openapi.yml
  format: yaml
  label: gpu.nz Keys API
  slug: gpu-nz-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpu-nz/openapi/gpu-nz-keys-api-openapi.yml
- filename: gpu-nz-ssh-api-openapi.yml
  format: yaml
  label: gpu.nz Ssh API
  slug: gpu-nz-ssh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpu-nz/openapi/gpu-nz-ssh-api-openapi.yml
claim_count: 20
description: ''
doc:
  data_categories:
  - category: contact
    text: 'Account data: e-mail address, name (if you provided one), e-mail confirmation status.'
  - category: identifying
    text: 'Data from third-party sign-in: Telegram identifier and username (if the account is linked to Telegram); Google account address (if you sign in with Google).'
  - category: financial
    text: 'Records of balance, top-ups, charges and Server rental: configuration, launch and stop times, traffic volume, cost.'
  - category: device
    text: 'Technical data: IP address, browser and device data, sign-in and account activity logs, cookies.'
  - category: communication
    text: Messages you send to the support chat and any files attached to them.
  - category: other
    text: Public SSH keys you upload to access a Server.
  deletion:
    route: Withdraw consent by writing to support@gpu.nz; account is deleted
    text: Withdrawal means you stop using the Service and your account is deleted, except for data that the law requires us to keep.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: Account registration and sign-in
    text: Registration, sign-in and two-factor authentication
  - purpose: Providing services
    text: providing services and recording their cost
  - purpose: Security and fraud prevention
    text: keeping the Service secure and preventing abuse and fraud
  - purpose: Legal compliance
    text: complying with legal requirements
  - purpose: Service improvement
    text: improving the Service.
  residency:
  - region: Russian Federation
    text: Personal data of citizens of the Russian Federation is recorded, systematised, accumulated, stored, updated and retrieved using databases located in the territory of the Russian Federation.
  retention:
  - period: null
    scope: Account data
    text: Data is kept while the account exists and for 3 years after it is deleted, unless the law sets a longer period.
  rights:
  - right: Access/information
    text: You may obtain information about the processing of your data
  - right: Correction, blocking or destruction
    text: require that data be corrected, blocked or destroyed where it is incomplete, outdated, inaccurate or unlawfully obtained
  - right: Withdraw consent
    text: withdraw your consent by writing to support@gpu.nz
  - right: Complain
    text: You may complain about the Operator's actions to the competent data protection authority or to a court.
  role:
    text: Transtrade LLC (OsOO «Transtrade») (the “Operator”), which provides services through the gpu.nz service (the “Service”), processes when you use the gpu.nz website
    value: controller
  sale_or_sharing:
    stance: unstated
    text: null
  subprocessors:
    text: null
    url: null
  transfers:
  - mechanism: other
    text: Partners may be located outside the Russian Federation.
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: gpu.nz
provenance_date: '2026-11-09'
provider_name: gpu.nz
provider_slug: gpu-nz
slug: gpu-nz-privacy-policy
source_date: '2026-11-09'
source_filename: gpu-nz-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://gpu.nz/en/legal/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: gpu.nz\naid: gpu-nz\nurl: https://gpu.nz/en/legal/privacy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: controller\n  text: Transtrade LLC (OsOO «Transtrade») (the “Operator”), which provides services through the gpu.nz service\n    (the “Service”), processes when you use the gpu.nz website\ndata_categories:\n- category: contact\n  text: 'Account data: e-mail address, name (if you provided one), e-mail confirmation status.'\n- category: identifying\n  text: 'Data from third-party sign-in: Telegram identifier and username (if the account is linked to Telegram);\n    Google account address (if you sign in with\
  \ Google).'\n- category: financial\n  text: 'Records of balance, top-ups, charges and Server rental: configuration, launch and stop times, traffic volume,\n    cost.'\n- category: device\n  text: 'Technical data: IP address, browser and device data, sign-in and account activity logs, cookies.'\n- category: communication\n  text: Messages you send to the support chat and any files attached to them.\n- category: other\n  text: Public SSH keys you upload to access a Server.\npurposes:\n- purpose: Account registration and sign-in\n  text: Registration, sign-in and two-factor authentication\n- purpose: Providing services\n  text: providing services and recording their cost\n- purpose: Security and fraud prevention\n  text: keeping the Service secure and preventing abuse and fraud\n- purpose: Legal compliance\n  text: complying with legal requirements\n- purpose: Service improvement\n  text: improving the Service.\nretention:\n- scope: Account data\n  period: null\n  text: Data is kept while\
  \ the account exists and for 3 years after it is deleted, unless the law sets a longer\n    period.\nresidency:\n- region: Russian Federation\n  text: Personal data of citizens of the Russian Federation is recorded, systematised, accumulated, stored, updated\n    and retrieved using databases located in the territory of the Russian Federation.\ntransfers:\n- mechanism: other\n  text: Partners may be located outside the Russian Federation.\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: Withdraw consent by writing to support@gpu.nz; account is deleted\n  text: Withdrawal means you stop using the Service and your account is deleted, except for data that the law requires\n    us to keep.\nrights:\n- right: Access/information\n  text: You may obtain information about the processing of your data\n- right: Correction, blocking or destruction\n  text: require that data be corrected, blocked or destroyed where it is incomplete,\
  \ outdated, inaccurate or unlawfully\n    obtained\n- right: Withdraw consent\n  text: withdraw your consent by writing to support@gpu.nz\n- right: Complain\n  text: You may complain about the Operator's actions to the competent data protection authority or to a court.\nsale_or_sharing:\n  stance: unstated\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/gpu-nz/privacy/gpu-nz-privacy-policy.yml
stated_fields:
- role
- data_categories
- purposes
- retention
- residency
- transfers
- deletion
- rights
summary_line: 20 quoted statements, read from gpu.nz's own page on 2026-11-09.
synthetic: false
tags:
- Cloud
- GPU
- Rentals
- Artificial Intelligence
- Compute
---
