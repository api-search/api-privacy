---
api_specs:
- filename: peony-openapi-generated.yml
  format: yaml
  label: Peony API
  slug: peony-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peony/openapi/_ae-authored/peony-openapi-generated.yml
claim_count: 23
description: ''
doc:
  data_categories:
  - category: identifying
    text: When you create an account, we collect your name, email address, company name, and password.
  - category: financial
    text: If you subscribe to a paid plan, our payment processor (Stripe) collects your billing information.
  - category: location
    text: approximate geographic location (city and country derived from IP)
  - category: device
    text: IP address, approximate geographic location (city and country derived from IP), device type, operating system, browser, pages viewed, time spent per page, and download activity
  - category: behavioral
    text: pages viewed, time spent per page, and download activity
  - category: other
    text: You may upload documents, files, and other content to your data rooms.
  deletion:
    route: Self-service deletion from the dashboard
    text: You can delete individual documents, entire data rooms, or your full account at any time from your dashboard — no support ticket required.
  dpa:
    available: true
    text: If your organization requires a Data Processing Agreement for GDPR or regulatory compliance, a standard DPA is available on request on the Deal Team and Enterprise plans.
    url: null
  purposes:
  - purpose: Provide, maintain, and improve the Services
    text: Provide, maintain, and improve the Services
  - purpose: Generate analytics and engagement reports
    text: Generate analytics and engagement reports for data room administrators
  - purpose: Power AI features
    text: Power AI features (document extraction, Q&A, auto-indexing)
  - purpose: Process transactions
    text: Process transactions and send billing-related communications
  - purpose: Respond to support requests
    text: Respond to support requests
  residency:
  - region: United States
    text: Your data may be processed in the United States (AWS us-east-1 region).
  retention:
  - period: null
    scope: Account data
    text: We retain your account data for as long as your account is active.
  - period: lifetime of the data room
    scope: Viewer analytics data
    text: Viewer analytics data is retained for the lifetime of the data room.
  - period: 30 days
    scope: Deleted account data
    text: When you delete your account, we delete your data within 30 days, except where we are required by law to retain it.
  rights:
  - right: Access
    text: access your personal data, rectify inaccurate data, request deletion of your data, restrict or object to processing, request data portability, and withdraw consent at any time.
  - right: Know what personal information is collected (California)
    text: know what personal information we collect, request deletion of your data, and opt out of the sale of personal information.
  role:
    text: This Privacy Policy describes how Peony (US) Inc. ("Peony," "we," "us," or "our") collects, uses, discloses, and protects your personal data
    value: controller
  sale_or_sharing:
    stance: prohibited
    text: We never sell your data.
  subprocessors:
    text: Amazon Web Services (AWS) — cloud infrastructure and data storage (us-east-1 region)
    url: null
  transfers:
  - mechanism: SCC
    text: We rely on Standard Contractual Clauses (SCCs) and other appropriate safeguards for transfers of personal data from the UK/EEA to the United States.
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Peony
provenance_date: '2026-11-10'
provider_name: Peony
provider_slug: peony
slug: peony-privacy-policy
source_date: '2026-11-10'
source_filename: peony-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://www.peony.ink/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Peony\naid: peony\nurl: https://www.peony.ink/privacy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: controller\n  text: This Privacy Policy describes how Peony (US) Inc. (\"Peony,\" \"we,\" \"us,\" or \"our\") collects, uses, discloses,\n    and protects your personal data\ndata_categories:\n- category: identifying\n  text: When you create an account, we collect your name, email address, company name, and password.\n- category: financial\n  text: If you subscribe to a paid plan, our payment processor (Stripe) collects your billing information.\n- category: location\n  text: approximate geographic location (city\
  \ and country derived from IP)\n- category: device\n  text: IP address, approximate geographic location (city and country derived from IP), device type, operating system,\n    browser, pages viewed, time spent per page, and download activity\n- category: behavioral\n  text: pages viewed, time spent per page, and download activity\n- category: other\n  text: You may upload documents, files, and other content to your data rooms.\npurposes:\n- purpose: Provide, maintain, and improve the Services\n  text: Provide, maintain, and improve the Services\n- purpose: Generate analytics and engagement reports\n  text: Generate analytics and engagement reports for data room administrators\n- purpose: Power AI features\n  text: Power AI features (document extraction, Q&A, auto-indexing)\n- purpose: Process transactions\n  text: Process transactions and send billing-related communications\n- purpose: Respond to support requests\n  text: Respond to support requests\nretention:\n- scope: Account data\n\
  \  period: null\n  text: We retain your account data for as long as your account is active.\n- scope: Viewer analytics data\n  period: lifetime of the data room\n  text: Viewer analytics data is retained for the lifetime of the data room.\n- scope: Deleted account data\n  period: 30 days\n  text: When you delete your account, we delete your data within 30 days, except where we are required by law to\n    retain it.\nresidency:\n- region: United States\n  text: Your data may be processed in the United States (AWS us-east-1 region).\ntransfers:\n- mechanism: SCC\n  text: We rely on Standard Contractual Clauses (SCCs) and other appropriate safeguards for transfers of personal\n    data from the UK/EEA to the United States.\nsubprocessors:\n  url: null\n  text: Amazon Web Services (AWS) — cloud infrastructure and data storage (us-east-1 region)\ndpa:\n  available: true\n  url: null\n  text: If your organization requires a Data Processing Agreement for GDPR or regulatory compliance, a standard\n\
  \    DPA is available on request on the Deal Team and Enterprise plans.\ndeletion:\n  route: Self-service deletion from the dashboard\n  text: You can delete individual documents, entire data rooms, or your full account at any time from your dashboard\n    — no support ticket required.\nrights:\n- right: Access\n  text: access your personal data, rectify inaccurate data, request deletion of your data, restrict or object to\n    processing, request data portability, and withdraw consent at any time.\n- right: Know what personal information is collected (California)\n  text: know what personal information we collect, request deletion of your data, and opt out of the sale of personal\n    information.\nsale_or_sharing:\n  stance: prohibited\n  text: We never sell your data.\n"
source_yaml_url: https://artifacts.apis.io/peony/privacy/peony-privacy-policy.yml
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
- sale_or_sharing
summary_line: 23 quoted statements, read from Peony's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Virtual Data Room
- Document Sharing
- Due Diligence
- Mergers and Acquisitions
- Document Security
- E-Signature
- Software-as-a-Service
---
