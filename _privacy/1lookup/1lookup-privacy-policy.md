---
api_specs:
- filename: 1lookup-openapi.yml
  format: yaml
  label: 1lookup.dev API
  slug: 1lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup/openapi/1lookup-openapi.yml
claim_count: 28
description: ''
doc:
  data_categories:
  - category: identifying
    text: Name, business name, work email, password, phone number, job role
  - category: contact
    text: Billing name and address, tax details, and the last four digits and expiry of your card.
  - category: device
    text: IP address, browser type and version, operating system, device type, screen size, language, and general location inferred from IP
  - category: behavioral
    text: Pages viewed, referring page, links clicked, search terms used on our site, session duration, and timestamps
  - category: communication
    text: Support tickets, emails, sales enquiries, meeting bookings, survey and review responses
  - category: financial
    text: Billing name and address, tax details, and the last four digits and expiry of your card.
  deletion:
    route: Email privacy@1lookup.io or use our contact form
    text: Email privacy@1lookup.io or use our contact form . Tell us what right you want to exercise
  dpa:
    available: true
    text: Where required, a data processing addendum between us and the customer governs this processing and takes precedence over this policy for that data.
    url: null
  purposes:
  - purpose: Provide the Service
    text: 'To provide the Service: creating and administering your account, authenticating you, processing lookups, and returning results'
  - purpose: Billing
    text: 'To bill you: processing payments, metering usage, preventing payment fraud, and collecting amounts owed'
  - purpose: Security
    text: 'To secure the Service: detecting and preventing fraud, abuse, unauthorized access, and violations of our Terms'
  - purpose: Improve the Service
    text: 'To improve the Service: analyzing usage and performance, debugging, measuring data quality, and developing new features'
  - purpose: Marketing to businesses
    text: 'To market to businesses: sending newsletters and product information you asked for, measuring our advertising, and reaching potential customers.'
  residency:
  - region: United States
    text: We are based in the United States, and we and our service providers process personal information in the United States and in other countries.
  retention:
  - period: For as long as your account is open, and then up to 24 months after closure
    scope: Account and profile information
    text: For as long as your account is open, and then up to 24 months after closure
  - period: Up to 7 years after the transaction
    scope: Billing and transaction records
    text: Up to 7 years after the transaction, to meet tax, accounting, and audit obligations
  - period: Typically up to 90 days in identifiable form
    scope: API and access logs
    text: Typically up to 90 days in identifiable form, then deleted or aggregated
  - period: Up to 36 months after the last contact
    scope: Support and communication records
    text: Up to 36 months after the last contact
  - period: Up to 24 months
    scope: Fraud, abuse, and trial abuse signals
    text: Up to 24 months, so that repeat abuse and duplicate trials can be identified
  rights:
  - right: Know and access
    text: Ask what personal information we hold about you and get a copy
  - right: Correct
    text: Ask us to fix inaccurate or incomplete information
  - right: Delete
    text: Ask us to delete your personal information, subject to legal exceptions
  - right: Portability
    text: Get a copy in a structured, machine-readable format, or have it sent to another provider where technically feasible
  - right: Opt out of sale or sharing
    text: Stop the advertising sharing described in Section 8
  - right: Object or restrict
    text: Object to processing based on legitimate interests, or ask us to restrict processing in certain circumstances
  role:
    text: we are the controller for it
    value: both
  sale_or_sharing:
    stance: conditional
    text: We do not sell your personal information for money.
  subprocessors:
    text: null
    url: null
  transfers:
  - mechanism: SCC
    text: we rely on appropriate safeguards, including the European Commission’s Standard Contractual Clauses and the UK International Data Transfer Addendum
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: 1Lookup
provenance_date: '2026-11-09'
provider_name: 1lookup.dev
provider_slug: 1lookup
slug: 1lookup-privacy-policy
source_date: '2026-11-09'
source_filename: 1lookup-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://www.1lookup.io/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: 1Lookup\naid: 1lookup\nurl: https://www.1lookup.io/privacy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: both\n  text: we are the controller for it\ndata_categories:\n- category: identifying\n  text: Name, business name, work email, password, phone number, job role\n- category: contact\n  text: Billing name and address, tax details, and the last four digits and expiry of your card.\n- category: device\n  text: IP address, browser type and version, operating system, device type, screen size, language, and general\n    location inferred from IP\n- category: behavioral\n  text: Pages viewed, referring page, links\
  \ clicked, search terms used on our site, session duration, and timestamps\n- category: communication\n  text: Support tickets, emails, sales enquiries, meeting bookings, survey and review responses\n- category: financial\n  text: Billing name and address, tax details, and the last four digits and expiry of your card.\npurposes:\n- purpose: Provide the Service\n  text: 'To provide the Service: creating and administering your account, authenticating you, processing lookups,\n    and returning results'\n- purpose: Billing\n  text: 'To bill you: processing payments, metering usage, preventing payment fraud, and collecting amounts owed'\n- purpose: Security\n  text: 'To secure the Service: detecting and preventing fraud, abuse, unauthorized access, and violations of our\n    Terms'\n- purpose: Improve the Service\n  text: 'To improve the Service: analyzing usage and performance, debugging, measuring data quality, and developing\n    new features'\n- purpose: Marketing to businesses\n  text:\
  \ 'To market to businesses: sending newsletters and product information you asked for, measuring our advertising,\n    and reaching potential customers.'\nretention:\n- scope: Account and profile information\n  period: For as long as your account is open, and then up to 24 months after closure\n  text: For as long as your account is open, and then up to 24 months after closure\n- scope: Billing and transaction records\n  period: Up to 7 years after the transaction\n  text: Up to 7 years after the transaction, to meet tax, accounting, and audit obligations\n- scope: API and access logs\n  period: Typically up to 90 days in identifiable form\n  text: Typically up to 90 days in identifiable form, then deleted or aggregated\n- scope: Support and communication records\n  period: Up to 36 months after the last contact\n  text: Up to 36 months after the last contact\n- scope: Fraud, abuse, and trial abuse signals\n  period: Up to 24 months\n  text: Up to 24 months, so that repeat abuse and duplicate\
  \ trials can be identified\nresidency:\n- region: United States\n  text: We are based in the United States, and we and our service providers process personal information in the\n    United States and in other countries.\ntransfers:\n- mechanism: SCC\n  text: we rely on appropriate safeguards, including the European Commission’s Standard Contractual Clauses and\n    the UK International Data Transfer Addendum\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: true\n  url: null\n  text: Where required, a data processing addendum between us and the customer governs this processing and takes\n    precedence over this policy for that data.\ndeletion:\n  route: Email privacy@1lookup.io or use our contact form\n  text: Email privacy@1lookup.io or use our contact form . Tell us what right you want to exercise\nrights:\n- right: Know and access\n  text: Ask what personal information we hold about you and get a copy\n- right: Correct\n  text: Ask us to fix inaccurate or incomplete information\n\
  - right: Delete\n  text: Ask us to delete your personal information, subject to legal exceptions\n- right: Portability\n  text: Get a copy in a structured, machine-readable format, or have it sent to another provider where technically\n    feasible\n- right: Opt out of sale or sharing\n  text: Stop the advertising sharing described in Section 8\n- right: Object or restrict\n  text: Object to processing based on legitimate interests, or ask us to restrict processing in certain circumstances\nsale_or_sharing:\n  stance: conditional\n  text: We do not sell your personal information for money.\n"
source_yaml_url: https://artifacts.apis.io/1lookup/privacy/1lookup-privacy-policy.yml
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
summary_line: 28 quoted statements, read from 1Lookup's own page on 2026-11-09.
synthetic: false
tags:
- Phone Validation
- Email Verification
- IP Intelligence
- Data Enrichment
- Company Data
- Fraud and Risk
- Public Registries
- MCP / agent-native
- REST API
---
