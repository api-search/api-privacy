---
api_specs:
- filename: alien-openapi-generated.yml
  format: yaml
  label: Alien API
  slug: alien-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alien/openapi/_ae-authored/alien-openapi-generated.yml
claim_count: 20
description: ''
doc:
  data_categories:
  - category: identifying
    text: your name and selfie image, your mobile phone number
  - category: contact
    text: phone numbers from your device contact list (with your permission, as described in Section 3)
  - category: device
    text: device type, operating system, unique device identifiers, advertising identifiers (such as IDFA or Advertising ID)
  - category: biometric
    text: The App uses video recordings to create facial recognition identifiers and to train machine learning models.
  - category: financial
    text: your card and transaction data, and device information
  - category: behavioral
    text: logs of how you interact with the App
  - category: communication
    text: Your messages, the files you share, what your agent produces for you, its memory
  deletion:
    route: In the app, or by contacting support@alien.org
    text: Upon account deletion or your request, encrypted contact data is deleted within thirty (30) days.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: Deliver and administer App features
    text: Deliver and administer App features and services
  - purpose: Social graph verification
    text: Build and maintain a social graph from contact relationships to verify that each user is a unique human being through the Collaborative Human Verification Protocol (CHVP)
  - purpose: Advertising
    text: Device identifiers (such as Advertising ID and IDFA) from the App are shared with Meta Platforms, Inc. for advertising purposes, including ad delivery, and optimization.
  - purpose: Alien Agent responses
    text: To answer you, your agent sends the relevant parts of your conversation, its memory and your connected data to the AI models that power it.
  residency:
  - region: United States
    text: Biometric data (including selfie images, video recordings, and facial recognition identifiers) is stored on secure servers in the United States.
  retention:
  - period: one (1) year
    scope: Video recordings with consent
    text: Video recordings will be retained for a maximum period of one (1) year from the date of collection
  - period: thirty (30) days
    scope: Encrypted contact data on deletion
    text: Upon such a request, encrypted contact data will be deleted within thirty (30) days, subject to any legal retention requirements.
  - period: null
    scope: Facial recognition identifiers
    text: Kept as long as your account is active to make the App work.
  rights:
  - right: Review, modify, or delete information
    text: You may review, modify, or delete information through your account settings or by contacting us at the email provided in Section 21.
  - right: Withdraw biometric consent
    text: You may withdraw your consent at any time by contacting us at the email address provided in Section 21.
  role:
    text: This Privacy Policy (“Policy”) outlines how Alien (“we,” “us,” or “our”) handles your personal information
    value: controller
  sale_or_sharing:
    stance: unstated
    text: null
  subprocessors:
    text: null
    url: null
  transfers:
  - mechanism: SCC
    text: For users in the European Union, data transfers comply with applicable data protection frameworks including Standard Contractual Clauses to ensure GDPR compliance.
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Alien
provenance_date: '2026-11-09'
provider_name: Alien
provider_slug: alien
slug: alien-privacy-policy
source_date: '2026-11-09'
source_filename: alien-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://alien.org/legal/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Alien\naid: alien\nurl: https://alien.org/legal/privacy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: controller\n  text: This Privacy Policy (“Policy”) outlines how Alien (“we,” “us,” or “our”) handles your personal information\ndata_categories:\n- category: identifying\n  text: your name and selfie image, your mobile phone number\n- category: contact\n  text: phone numbers from your device contact list (with your permission, as described in Section 3)\n- category: device\n  text: device type, operating system, unique device identifiers, advertising identifiers (such as IDFA or Advertising\n    ID)\n- category:\
  \ biometric\n  text: The App uses video recordings to create facial recognition identifiers and to train machine learning models.\n- category: financial\n  text: your card and transaction data, and device information\n- category: behavioral\n  text: logs of how you interact with the App\n- category: communication\n  text: Your messages, the files you share, what your agent produces for you, its memory\npurposes:\n- purpose: Deliver and administer App features\n  text: Deliver and administer App features and services\n- purpose: Social graph verification\n  text: Build and maintain a social graph from contact relationships to verify that each user is a unique human\n    being through the Collaborative Human Verification Protocol (CHVP)\n- purpose: Advertising\n  text: Device identifiers (such as Advertising ID and IDFA) from the App are shared with Meta Platforms, Inc. for\n    advertising purposes, including ad delivery, and optimization.\n- purpose: Alien Agent responses\n  text: To answer\
  \ you, your agent sends the relevant parts of your conversation, its memory and your connected data\n    to the AI models that power it.\nretention:\n- scope: Video recordings with consent\n  period: one (1) year\n  text: Video recordings will be retained for a maximum period of one (1) year from the date of collection\n- scope: Encrypted contact data on deletion\n  period: thirty (30) days\n  text: Upon such a request, encrypted contact data will be deleted within thirty (30) days, subject to any legal\n    retention requirements.\n- scope: Facial recognition identifiers\n  period: null\n  text: Kept as long as your account is active to make the App work.\nresidency:\n- region: United States\n  text: Biometric data (including selfie images, video recordings, and facial recognition identifiers) is stored\n    on secure servers in the United States.\ntransfers:\n- mechanism: SCC\n  text: For users in the European Union, data transfers comply with applicable data protection frameworks including\n\
  \    Standard Contractual Clauses to ensure GDPR compliance.\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: In the app, or by contacting support@alien.org\n  text: Upon account deletion or your request, encrypted contact data is deleted within thirty (30) days.\nrights:\n- right: Review, modify, or delete information\n  text: You may review, modify, or delete information through your account settings or by contacting us at the email\n    provided in Section 21.\n- right: Withdraw biometric consent\n  text: You may withdraw your consent at any time by contacting us at the email address provided in Section 21.\nsale_or_sharing:\n  stance: unstated\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/alien/privacy/alien-privacy-policy.yml
stated_fields:
- role
- data_categories
- purposes
- retention
- residency
- transfers
- deletion
- rights
summary_line: 20 quoted statements, read from Alien's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cryptocurrency
- Identity
- Authentication
- OAuth
- OpenID Connect
- Proof of Humanity
- Blockchain
- Solana
- Agents
---
