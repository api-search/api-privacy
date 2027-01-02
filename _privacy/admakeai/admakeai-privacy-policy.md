---
api_specs:
- filename: admakeai-openapi.yml
  format: yaml
  label: AdMakeAI REST API
  slug: admakeai-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/admakeai/openapi/admakeai-openapi.yml
claim_count: 21
description: ''
doc:
  data_categories:
  - category: contact
    text: we may receive additional information about you such as your name, email address, phone number, the contents of the message and/or attachments you may send us
  - category: device
    text: The information collected by log files include internet protocol (IP) addresses, browser type, Internet Service Provider (ISP), date and time stamp, referring/exit pages, and possibly the number of clicks.
  - category: behavioral
    text: the pages on the website that the visitor accessed or visited
  - category: communication
    text: the IDs of items you ask about
  deletion:
    route: email request; in-app deletion of ads, uploads and projects
    text: To delete your account and its content, email [email protected] and we will respond within one month.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: operate website
    text: Provide, operate, and maintain our website
  - purpose: marketing
    text: for marketing and promotional purposes
  - purpose: fraud prevention
    text: Find and prevent fraud
  - purpose: AI connector requests
    text: We use this data only to carry out the request and run your account
  residency:
  - region: United States and other countries
    text: They may process data in the United States and other countries.
  retention:
  - period: while your account is active
    scope: AI connector content
    text: We keep your content while your account is active.
  - period: one hour
    scope: access token
    text: a hashed access token (valid for one hour)
  - period: 90 days
    scope: refresh token
    text: a hashed refresh token (valid for 90 days)
  - period: until those backups are deleted
    scope: backups
    text: Copies may remain in backups until those backups are deleted.
  rights:
  - right: access
    text: 'The right to access: You have the right to request copies of your personal data.'
  - right: rectification
    text: 'The right to rectification: You have the right to request that we correct any information you believe is inaccurate.'
  - right: erasure
    text: 'The right to erasure: You have the right to request that we erase your personal data, under certain conditions.'
  - right: portability
    text: 'The right to data portability: You have the right to request that we transfer the data that we have collected to another organization, or directly to you, under certain conditions.'
  - right: CCPA request to not sell
    text: Request that a business that sells a consumer's personal data, not sell the consumer's personal data.
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: prohibited
    text: We do not sell your personal data
  subprocessors:
    text: Zernio for Meta ad uploads and reporting, Stripe for payments, Resend for email, and Sentry for error monitoring.
    url: null
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: AdMakeAI
provenance_date: '2026-11-09'
provider_name: AdMakeAI
provider_slug: admakeai
slug: admakeai-privacy-policy
source_date: '2026-11-09'
source_filename: admakeai-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://admakeai.com/resources/privacy-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: AdMakeAI\naid: admakeai\nurl: https://admakeai.com/resources/privacy-policy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: contact\n  text: we may receive additional information about you such as your name, email address, phone number, the contents\n    of the message and/or attachments you may send us\n- category: device\n  text: The information collected by log files include internet protocol (IP) addresses, browser type, Internet\n    Service Provider (ISP), date and time stamp, referring/exit pages, and possibly the number of clicks.\n- category: behavioral\n\
  \  text: the pages on the website that the visitor accessed or visited\n- category: communication\n  text: the IDs of items you ask about\npurposes:\n- purpose: operate website\n  text: Provide, operate, and maintain our website\n- purpose: marketing\n  text: for marketing and promotional purposes\n- purpose: fraud prevention\n  text: Find and prevent fraud\n- purpose: AI connector requests\n  text: We use this data only to carry out the request and run your account\nretention:\n- scope: AI connector content\n  period: while your account is active\n  text: We keep your content while your account is active.\n- scope: access token\n  period: one hour\n  text: a hashed access token (valid for one hour)\n- scope: refresh token\n  period: 90 days\n  text: a hashed refresh token (valid for 90 days)\n- scope: backups\n  period: until those backups are deleted\n  text: Copies may remain in backups until those backups are deleted.\nresidency:\n- region: United States and other countries\n  text:\
  \ They may process data in the United States and other countries.\ntransfers: []\nsubprocessors:\n  url: null\n  text: Zernio for Meta ad uploads and reporting, Stripe for payments, Resend for email, and Sentry for error monitoring.\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: email request; in-app deletion of ads, uploads and projects\n  text: To delete your account and its content, email [email protected] and we will respond within one month.\nrights:\n- right: access\n  text: 'The right to access: You have the right to request copies of your personal data.'\n- right: rectification\n  text: 'The right to rectification: You have the right to request that we correct any information you believe is\n    inaccurate.'\n- right: erasure\n  text: 'The right to erasure: You have the right to request that we erase your personal data, under certain conditions.'\n- right: portability\n  text: 'The right to data portability: You have the right to request that we transfer\
  \ the data that we have collected\n    to another organization, or directly to you, under certain conditions.'\n- right: CCPA request to not sell\n  text: Request that a business that sells a consumer's personal data, not sell the consumer's personal data.\nsale_or_sharing:\n  stance: prohibited\n  text: We do not sell your personal data\n"
source_yaml_url: https://artifacts.apis.io/admakeai/privacy/admakeai-privacy-policy.yml
stated_fields:
- data_categories
- purposes
- retention
- residency
- subprocessors
- deletion
- rights
- sale_or_sharing
summary_line: 21 quoted statements, read from AdMakeAI's own page on 2026-11-09.
synthetic: false
tags:
- Advertising
- Marketing
- AdTech
- Generative AI
- Image Generation
- Video Generation
- Meta Ads
- Competitive Intelligence
- MCP
- Agents
- Agent Skills
---
