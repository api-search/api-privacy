---
api_specs:
- filename: lawdiver-com-openapi.yml
  format: yaml
  label: LawDiver API
  slug: lawdiver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawdiver-com/openapi/lawdiver-com-openapi.yml
- filename: lawdiver-com-openapi-generated.yml
  format: yaml
  label: LawDiver API
  slug: lawdiver-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lawdiver-com/openapi/_ae-authored/lawdiver-com-openapi-generated.yml
claim_count: 22
description: ''
doc:
  data_categories:
  - category: identifying
    text: name, email address, password (hashed), firm/organization
  - category: contact
    text: messages you send to [email protected] or through in-product support
  - category: behavioral
    text: IP address, browser and device identifiers, pages viewed, search queries, timestamps, email engagement (whether links in our emails were clicked)
  - category: financial
    text: We do not collect payment information today, and we do not store full payment card numbers.
  - category: other
    text: documents, uploads, matter metadata, prompts, and other material you submit for processing, indexing, or storage
  deletion:
    route: Request deletion of account or contact privacy address
    text: When you request deletion of your account, we delete or de-identify associated personal information within a reasonable period (target 30 days)
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: Provide and improve the service
    text: Provide, operate, and improve lawdiver.com, including the caselaw database and account features
  - purpose: Process documents and queries
    text: Process, index, and analyze documents and queries you submit
  - purpose: Security and fraud prevention
    text: Authenticate users, secure the service, and prevent fraud and abuse
  - purpose: Communication
    text: Communicate with you about the service, support, and administrative notices
  - purpose: Legal compliance
    text: Comply with law, enforce our terms, and protect rights, safety, and property
  residency:
  - region: United States
    text: United States only. LawDiver is offered solely to persons located in the United States.
  retention:
  - period: null
    scope: Account and matter data
    text: Account and matter data are retained while your account is active and for a reasonable period afterward for backup, audit, and legal purposes.
  - period: target 30 days
    scope: Deleted accounts
    text: When you request deletion of your account, we delete or de-identify associated personal information within a reasonable period (target 30 days)
  rights:
  - right: Right to know/access
    text: Right to know/access — the categories and specific pieces of personal information we have collected about you, sources, purposes, and categories of recipients.
  - right: Right to delete
    text: Right to delete — to request deletion of personal information we hold about you.
  - right: Right to correct
    text: Right to correct — to request correction of inaccurate personal information.
  - right: Right to limit sensitive data use
    text: Right to limit sensitive data use — we do not use or disclose sensitive personal information for inferring characteristics or other restricted purposes.
  - right: Right to non-discrimination
    text: Right to non-discrimination — you will not be discriminated against for exercising these rights.
  role:
    text: We are the controller/operator of personal information described in this policy for the LawDiver service.
    value: controller
  sale_or_sharing:
    stance: prohibited
    text: We do not sell personal information and do not share personal information for cross-context behavioral advertising.
  subprocessors:
    text: The parties are listed under Third parties .
    url: null
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: LawDiver
provenance_date: '2026-11-09'
provider_name: LawDiver
provider_slug: lawdiver-com
slug: lawdiver-com-privacy-policy
source_date: '2026-11-09'
source_filename: lawdiver-com-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://lawdiver.com/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: LawDiver\naid: lawdiver-com\nurl: https://lawdiver.com/privacy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: controller\n  text: We are the controller/operator of personal information described in this policy for the LawDiver service.\ndata_categories:\n- category: identifying\n  text: name, email address, password (hashed), firm/organization\n- category: contact\n  text: messages you send to [email protected] or through in-product support\n- category: behavioral\n  text: IP address, browser and device identifiers, pages viewed, search queries, timestamps, email engagement (whether\n    links in our emails were\
  \ clicked)\n- category: financial\n  text: We do not collect payment information today, and we do not store full payment card numbers.\n- category: other\n  text: documents, uploads, matter metadata, prompts, and other material you submit for processing, indexing, or\n    storage\npurposes:\n- purpose: Provide and improve the service\n  text: Provide, operate, and improve lawdiver.com, including the caselaw database and account features\n- purpose: Process documents and queries\n  text: Process, index, and analyze documents and queries you submit\n- purpose: Security and fraud prevention\n  text: Authenticate users, secure the service, and prevent fraud and abuse\n- purpose: Communication\n  text: Communicate with you about the service, support, and administrative notices\n- purpose: Legal compliance\n  text: Comply with law, enforce our terms, and protect rights, safety, and property\nretention:\n- scope: Account and matter data\n  period: null\n  text: Account and matter data are retained\
  \ while your account is active and for a reasonable period afterward\n    for backup, audit, and legal purposes.\n- scope: Deleted accounts\n  period: target 30 days\n  text: When you request deletion of your account, we delete or de-identify associated personal information within\n    a reasonable period (target 30 days)\nresidency:\n- region: United States\n  text: United States only. LawDiver is offered solely to persons located in the United States.\ntransfers: []\nsubprocessors:\n  url: null\n  text: The parties are listed under Third parties .\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: Request deletion of account or contact privacy address\n  text: When you request deletion of your account, we delete or de-identify associated personal information within\n    a reasonable period (target 30 days)\nrights:\n- right: Right to know/access\n  text: Right to know/access — the categories and specific pieces of personal information we have collected about\n \
  \   you, sources, purposes, and categories of recipients.\n- right: Right to delete\n  text: Right to delete — to request deletion of personal information we hold about you.\n- right: Right to correct\n  text: Right to correct — to request correction of inaccurate personal information.\n- right: Right to limit sensitive data use\n  text: Right to limit sensitive data use — we do not use or disclose sensitive personal information for inferring\n    characteristics or other restricted purposes.\n- right: Right to non-discrimination\n  text: Right to non-discrimination — you will not be discriminated against for exercising these rights.\nsale_or_sharing:\n  stance: prohibited\n  text: We do not sell personal information and do not share personal information for cross-context behavioral advertising.\n"
source_yaml_url: https://artifacts.apis.io/lawdiver-com/privacy/lawdiver-com-privacy-policy.yml
stated_fields:
- role
- data_categories
- purposes
- retention
- residency
- subprocessors
- deletion
- rights
- sale_or_sharing
summary_line: 22 quoted statements, read from LawDiver's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Legal Tech
- Legal Research
- Free
- Case Law
- Citations
- MCP
---
