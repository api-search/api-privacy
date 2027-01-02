---
api_specs:
- filename: agora-io-openapi-generated.yml
  format: yaml
  label: Agora API
  slug: agora-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agora-io/openapi/_ae-authored/agora-io-openapi-generated.yml
claim_count: 24
description: ''
doc:
  data_categories:
  - category: identifying
    text: Name, email, phone number, password, company name, industry
  - category: contact
    text: Name, email, physical address, IP address, phone number, content of correspondence
  - category: financial
    text: Billing name, phone, address, payment method, company name
  - category: device
    text: Device type, OS version, CPU type, network type, end user ID
  - category: communication
    text: User messages; user metadata (nickname, portrait, email, phone, etc.); user tags
  - category: location
    text: Dynamic IP address
  deletion:
    route: Account dashboard
    text: you can choose to delete your account and associated information
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: Account creation and service delivery
    text: Account creation; Service delivery; product updates; support
  - purpose: Troubleshooting and quality assurance
    text: Troubleshooting; quality assurance
  - purpose: Marketing and analytics
    text: we have a legitimate interest in using your Personal Information to conduct business analytics and direct marketing
  residency:
  - region: U.S. and other regions
    text: to the U.S. and other regions where our data centers are located for storage and processing
  retention:
  - period: Duration of active account + 30 days after deletion
    scope: Account registration data
    text: Duration of active account + 30 days after deletion
  - period: Up to 30 days by default
    scope: Processor data (Conversational AI transcripts and audio dumps)
    text: Up to 30 days by default, unless otherwise configured in the applicable Enterprise Customer agreement; securely deleted upon expiry.
  - period: 3 years from last interaction
    scope: Communication and support
    text: 3 years from last interaction, or as required by law
  rights:
  - right: Access
    text: You have the right to access the Personal Information we hold about you
  - right: Erasure
    text: You have the right to request your Personal Information to be erased or deleted.
  - right: Correction
    text: You have the right to correct any Personal Information we hold about you that is inaccurate or incomplete.
  - right: Objection
    text: You have the right to object to our processing of your Personal Information where we are relying on a legitimate interest.
  - right: Opt-out of sharing (California)
    text: California residents may exercise rights (access, deletion, correction, opt-out of sharing) by contacting privacy@agora.io
  role:
    text: Table A (Agora as Data Controller) describes categories of Personal Information we collect directly
    value: both
  sale_or_sharing:
    stance: conditional
    text: We will not sell your Personal Information to any third party without your prior written consent.
  subprocessors:
    text: A list of current providers is available upon request at privacy@agora.io
    url: null
  transfers:
  - mechanism: DPF
    text: Agora is now part of the DPF program
  - mechanism: adequacy
    text: countries which have been found to provide adequate protection by the EU Commission
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Agora
provenance_date: '2026-11-09'
provider_name: Agora
provider_slug: agora-io
slug: agora-io-privacy-policy
source_date: '2026-11-09'
source_filename: agora-io-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://www.agora.io/en/privacy-policy/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Agora\naid: agora-io\nurl: https://www.agora.io/en/privacy-policy/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: both\n  text: Table A (Agora as Data Controller) describes categories of Personal Information we collect directly\ndata_categories:\n- category: identifying\n  text: Name, email, phone number, password, company name, industry\n- category: contact\n  text: Name, email, physical address, IP address, phone number, content of correspondence\n- category: financial\n  text: Billing name, phone, address, payment method, company name\n- category: device\n  text: Device type, OS version, CPU type, network\
  \ type, end user ID\n- category: communication\n  text: User messages; user metadata (nickname, portrait, email, phone, etc.); user tags\n- category: location\n  text: Dynamic IP address\npurposes:\n- purpose: Account creation and service delivery\n  text: Account creation; Service delivery; product updates; support\n- purpose: Troubleshooting and quality assurance\n  text: Troubleshooting; quality assurance\n- purpose: Marketing and analytics\n  text: we have a legitimate interest in using your Personal Information to conduct business analytics and direct\n    marketing\nretention:\n- scope: Account registration data\n  period: Duration of active account + 30 days after deletion\n  text: Duration of active account + 30 days after deletion\n- scope: Processor data (Conversational AI transcripts and audio dumps)\n  period: Up to 30 days by default\n  text: Up to 30 days by default, unless otherwise configured in the applicable Enterprise Customer agreement; securely\n    deleted upon expiry.\n\
  - scope: Communication and support\n  period: 3 years from last interaction\n  text: 3 years from last interaction, or as required by law\nresidency:\n- region: U.S. and other regions\n  text: to the U.S. and other regions where our data centers are located for storage and processing\ntransfers:\n- mechanism: DPF\n  text: Agora is now part of the DPF program\n- mechanism: adequacy\n  text: countries which have been found to provide adequate protection by the EU Commission\nsubprocessors:\n  url: null\n  text: A list of current providers is available upon request at privacy@agora.io\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: Account dashboard\n  text: you can choose to delete your account and associated information\nrights:\n- right: Access\n  text: You have the right to access the Personal Information we hold about you\n- right: Erasure\n  text: You have the right to request your Personal Information to be erased or deleted.\n- right: Correction\n  text: You\
  \ have the right to correct any Personal Information we hold about you that is inaccurate or incomplete.\n- right: Objection\n  text: You have the right to object to our processing of your Personal Information where we are relying on a legitimate\n    interest.\n- right: Opt-out of sharing (California)\n  text: California residents may exercise rights (access, deletion, correction, opt-out of sharing) by contacting\n    privacy@agora.io\nsale_or_sharing:\n  stance: conditional\n  text: We will not sell your Personal Information to any third party without your prior written consent.\n"
source_yaml_url: https://artifacts.apis.io/agora-io/privacy/agora-io-privacy-policy.yml
stated_fields:
- role
- data_categories
- purposes
- retention
- residency
- transfers
- subprocessors
- deletion
- rights
- sale_or_sharing
summary_line: 24 quoted statements, read from Agora's own page on 2026-11-09.
synthetic: false
tags:
- Real-Time Engagement
- Voice
- Video
- Signaling
- Conversational AI
- Streaming
- Chat
- Cloud Recording
- WebRTC
- Communications Platform
- Real-Time
---
