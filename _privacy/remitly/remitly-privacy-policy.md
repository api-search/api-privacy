---
api_specs:
- filename: remitly-payouts-openapi-generated.yml
  format: yaml
  label: Remitly Payouts API Payee accounts A Remitly account for each payee. Payees register for API
  slug: payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remitly/openapi/_ae-authored/remitly-payouts-openapi-generated.yml
- filename: remitly-transfers-openapi-generated.yml
  format: yaml
  label: Remitly Transfers API Direct transfers Cross-border sending inside your product. You col API
  slug: transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remitly/openapi/_ae-authored/remitly-transfers-openapi-generated.yml
claim_count: 24
description: ''
doc:
  data_categories:
  - category: identifying
    text: 'Basic Identifying Information : Including your full name (including aliases), postal address, e-mail address, phone number, date of birth'
  - category: contact
    text: postal address, e-mail address, phone number
  - category: financial
    text: 'Payment Information: Including your financial or payment instrument details (either debit/credit card) or bank account details.'
  - category: location
    text: your current location (using GPS technology, which some of our location enabled Services require your personal data for this to work)
  - category: behavioral
    text: 'Usage Information: Including information on your interactions with our Services or Sites or browsing or search activity.'
  - category: device
    text: unique device identifier (e.g. your device's IMEI number, MAC address, or mobile number), IP address
  - category: biometric
    text: 'Sensitive Personal Data: Including biometric data, mainly face scan information from photos and videos you provide for identity verification purposes'
  - category: communication
    text: 'Customer Support Information: Information you give to us when you contact customer services or our offices including call recordings'
  deletion:
    route: Email privacy@remitly.com or submit a request via email or chat/phone
    text: Data Deletion/Erasure You may request to erase your personal data, subject to applicable law.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: Comply with legal obligations
    text: We use your personal data to comply with our legal or regulatory obligations, to establish or exercise our rights, and to defend against a legal claim.
  - purpose: Security and fraud prevention
    text: We use your personal data to detect, investigate, prevent, or take action regarding possible malicious, deceptive, fraudulent, or illegal activity
  - purpose: Provide services
    text: We use your personal data when you access or use our Services, including to process your Transaction(s), maintain and manage your account, deliver/fulfill promotional offers or rewards, and process payments.
  - purpose: Marketing and promotions
    text: We use your personal data for marketing and promotional purposes, such as to send marketing, advertising, and promotional communications by email, text message or postal mail
  - purpose: Analytics and personalization
    text: We use your personal data to conduct research and analytics, including to improve our services and product offerings
  retention:
  - period: 10 years
    scope: Transaction and identity verification data
    text: Please note that by using our Services you expressly agree to us retaining your personal data (including data related to your Transactions and our collection and verification of your identity) for at least 10 years following the end of your legal relationship with us.
  rights:
  - right: Access and portability
    text: You may request that we provide you a copy of your personal data processed by us.
  - right: Correct
    text: You have the right to request that we update and correct inaccuracies in your personal data.
  - right: Delete
    text: You may request to erase your personal data, subject to applicable law.
  - right: Object to processing
    text: You have the right to object to us processing or transferring your personal data under certain circumstances.
  - right: Withdraw consent
    text: You have the right to withdraw your consent for us to process data, where our lawful basis for processing is based on that consent.
  - right: Opt out of sale or sharing (US states)
    text: 'Right to Opt-Out of the Sale or Sharing of Personal Information: You have the right to opt-out of the "sale" or "sharing" of your personal information'
  role:
    text: Any personal data provided to or gathered by our Services is controlled by the applicable Remitly affiliate based upon your country of residence.
    value: controller
  sale_or_sharing:
    stance: unstated
    text: null
  subprocessors:
    text: null
    url: null
  transfers:
  - mechanism: SCC
    text: specific contracts approved (such as standard contractual clauses) by the applicable data protection authority or government agency
  - mechanism: DPF
    text: Remitly complies with the EU-U.S. Data Privacy Framework (EU-U.S. DPF), the UK Extension to the EU-U.S. DPF (UK Extension), and the Swiss-U.S. Data Privacy Framework (Swiss-U.S. DPF)
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Remitly
provenance_date: '2026-11-10'
provider_name: Remitly
provider_slug: remitly
slug: remitly-privacy-policy
source_date: '2026-11-10'
source_filename: remitly-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://www.remitly.com/us/en/home/notice
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Remitly\naid: remitly\nurl: https://www.remitly.com/us/en/home/notice\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: controller\n  text: Any personal data provided to or gathered by our Services is controlled by the applicable Remitly affiliate\n    based upon your country of residence.\ndata_categories:\n- category: identifying\n  text: 'Basic Identifying Information : Including your full name (including aliases), postal address, e-mail address,\n    phone number, date of birth'\n- category: contact\n  text: postal address, e-mail address, phone number\n- category: financial\n  text: 'Payment Information: Including\
  \ your financial or payment instrument details (either debit/credit card)\n    or bank account details.'\n- category: location\n  text: your current location (using GPS technology, which some of our location enabled Services require your personal\n    data for this to work)\n- category: behavioral\n  text: 'Usage Information: Including information on your interactions with our Services or Sites or browsing or\n    search activity.'\n- category: device\n  text: unique device identifier (e.g. your device's IMEI number, MAC address, or mobile number), IP address\n- category: biometric\n  text: 'Sensitive Personal Data: Including biometric data, mainly face scan information from photos and videos\n    you provide for identity verification purposes'\n- category: communication\n  text: 'Customer Support Information: Information you give to us when you contact customer services or our offices\n    including call recordings'\npurposes:\n- purpose: Comply with legal obligations\n  text: We use\
  \ your personal data to comply with our legal or regulatory obligations, to establish or exercise our\n    rights, and to defend against a legal claim.\n- purpose: Security and fraud prevention\n  text: We use your personal data to detect, investigate, prevent, or take action regarding possible malicious,\n    deceptive, fraudulent, or illegal activity\n- purpose: Provide services\n  text: We use your personal data when you access or use our Services, including to process your Transaction(s),\n    maintain and manage your account, deliver/fulfill promotional offers or rewards, and process payments.\n- purpose: Marketing and promotions\n  text: We use your personal data for marketing and promotional purposes, such as to send marketing, advertising,\n    and promotional communications by email, text message or postal mail\n- purpose: Analytics and personalization\n  text: We use your personal data to conduct research and analytics, including to improve our services and product\n    offerings\n\
  retention:\n- scope: Transaction and identity verification data\n  period: 10 years\n  text: Please note that by using our Services you expressly agree to us retaining your personal data (including\n    data related to your Transactions and our collection and verification of your identity) for at least 10 years\n    following the end of your legal relationship with us.\nresidency: []\ntransfers:\n- mechanism: SCC\n  text: specific contracts approved (such as standard contractual clauses) by the applicable data protection authority\n    or government agency\n- mechanism: DPF\n  text: Remitly complies with the EU-U.S. Data Privacy Framework (EU-U.S. DPF), the UK Extension to the EU-U.S.\n    DPF (UK Extension), and the Swiss-U.S. Data Privacy Framework (Swiss-U.S. DPF)\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: Email privacy@remitly.com or submit a request via email or chat/phone\n  text: Data Deletion/Erasure You may\
  \ request to erase your personal data, subject to applicable law.\nrights:\n- right: Access and portability\n  text: You may request that we provide you a copy of your personal data processed by us.\n- right: Correct\n  text: You have the right to request that we update and correct inaccuracies in your personal data.\n- right: Delete\n  text: You may request to erase your personal data, subject to applicable law.\n- right: Object to processing\n  text: You have the right to object to us processing or transferring your personal data under certain circumstances.\n- right: Withdraw consent\n  text: You have the right to withdraw your consent for us to process data, where our lawful basis for processing\n    is based on that consent.\n- right: Opt out of sale or sharing (US states)\n  text: 'Right to Opt-Out of the Sale or Sharing of Personal Information: You have the right to opt-out of the \"sale\"\n    or \"sharing\" of your personal information'\nsale_or_sharing:\n  stance: unstated\n\
  \  text: null\n"
source_yaml_url: https://artifacts.apis.io/remitly/privacy/remitly-privacy-policy.yml
stated_fields:
- role
- data_categories
- purposes
- retention
- transfers
- deletion
- rights
summary_line: 24 quoted statements, read from Remitly's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Money Transfer
- Remittances
- Cross-Border Payments
- Payments
- Financial Services
---
