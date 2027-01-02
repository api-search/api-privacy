---
api_specs:
- filename: hivemq-asyncapi.yml
  format: yaml
  label: HiveMQ MQTT over WebSocket
  slug: mqtt-websocket
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/hivemq/refs/heads/main/asyncapi/hivemq-asyncapi.yml
- filename: hivemq-data-hub-api-openapi.yml
  format: yaml
  label: HiveMQ Data Hub API
  slug: hivemq-data-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivemq/openapi/hivemq-data-hub-api-openapi.yml
- filename: hivemq-management-api-openapi.yml
  format: yaml
  label: HiveMQ Management API
  slug: hivemq-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivemq/openapi/hivemq-management-api-openapi.yml
- filename: hivemq-mqtt-api-openapi.yml
  format: yaml
  label: HiveMQ Mqtt API
  slug: hivemq-mqtt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivemq/openapi/hivemq-mqtt-api-openapi.yml
claim_count: 15
description: ''
doc:
  data_categories:
  - category: professional
    text: This information may include your name, job title, role, company name, industry, business email address, business phone number, mailing address, and publicly available professional profile information.
  - category: communication
    text: may process personal data that you choose to share with us through these platforms (such as your public profile information, comments, messages, or reactions)
  deletion:
    route: contact privacy@hivemq.com
    text: we will take reasonable steps to delete such information as required by applicable law
  dpa:
    available: null
    text: any applicable Data Processing Addendum (“DPA”)
    url: null
  purposes:
  - purpose: business-to-business sales and marketing
    text: We use this information for business-to-business sales, marketing, and relationship management purposes
  - purpose: website operation, security, billing and support
    text: HiveMQ processes personal data for purposes including website operation, security, fraud prevention, account management, service delivery, billing, customer support
  - purpose: AI Agents model improvement
    text: HiveMQ may use AI Agents interaction data, including inputs, outputs, and related usage metadata, to improve and train AI models owned and operated by HiveMQ
  retention:
  - period: null
    scope: customer data
    text: Customer Data retention and deletion following termination are governed by the applicable contract.
  - period: null
    scope: usage and system data
    text: Usage and system data may be retained longer for security, compliance, billing, and operational purposes
  rights:
  - right: access
    text: access your personal data; correct inaccurate data; request deletion or restriction; object to processing; withdraw consent; receive data portability
  - right: opt out of sale or sharing (CCPA)
    text: the right to opt out of the sale or sharing of personal information (if applicable)
  role:
    text: HiveMQ acts as a data processor (or service provider), not as a controller
    value: both
  sale_or_sharing:
    stance: prohibited
    text: HiveMQ does not sell personal information and does not share personal information for cross-context behavioral advertising within the meaning of the CCPA/CPRA.
  subprocessors:
    text: null
    url: null
  transfers:
  - mechanism: SCC
    text: EU Standard Contractual Clauses (SCCs)
  - mechanism: other
    text: UK International Data Transfer Addendum; adequacy decisions; or other lawful transfer mechanisms.
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: HiveMQ
provenance_date: '2026-11-09'
provider_name: HiveMQ
provider_slug: hivemq
slug: hivemq-privacy-policy
source_date: '2026-11-09'
source_filename: hivemq-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://www.hivemq.com/legal/privacy-policy/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: HiveMQ\naid: hivemq\nurl: https://www.hivemq.com/legal/privacy-policy/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: both\n  text: HiveMQ acts as a data processor (or service provider), not as a controller\ndata_categories:\n- category: professional\n  text: This information may include your name, job title, role, company name, industry, business email address,\n    business phone number, mailing address, and publicly available professional profile information.\n- category: communication\n  text: may process personal data that you choose to share with us through these platforms (such as your public\n    profile\
  \ information, comments, messages, or reactions)\npurposes:\n- purpose: business-to-business sales and marketing\n  text: We use this information for business-to-business sales, marketing, and relationship management purposes\n- purpose: website operation, security, billing and support\n  text: HiveMQ processes personal data for purposes including website operation, security, fraud prevention, account\n    management, service delivery, billing, customer support\n- purpose: AI Agents model improvement\n  text: HiveMQ may use AI Agents interaction data, including inputs, outputs, and related usage metadata, to improve\n    and train AI models owned and operated by HiveMQ\nretention:\n- scope: customer data\n  period: null\n  text: Customer Data retention and deletion following termination are governed by the applicable contract.\n- scope: usage and system data\n  period: null\n  text: Usage and system data may be retained longer for security, compliance, billing, and operational purposes\n\
  residency: []\ntransfers:\n- mechanism: SCC\n  text: EU Standard Contractual Clauses (SCCs)\n- mechanism: other\n  text: UK International Data Transfer Addendum; adequacy decisions; or other lawful transfer mechanisms.\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: null\n  url: null\n  text: any applicable Data Processing Addendum (“DPA”)\ndeletion:\n  route: contact privacy@hivemq.com\n  text: we will take reasonable steps to delete such information as required by applicable law\nrights:\n- right: access\n  text: access your personal data; correct inaccurate data; request deletion or restriction; object to processing;\n    withdraw consent; receive data portability\n- right: opt out of sale or sharing (CCPA)\n  text: the right to opt out of the sale or sharing of personal information (if applicable)\nsale_or_sharing:\n  stance: prohibited\n  text: HiveMQ does not sell personal information and does not share personal information for cross-context behavioral\n    advertising\
  \ within the meaning of the CCPA/CPRA.\n"
source_yaml_url: https://artifacts.apis.io/hivemq/privacy/hivemq-privacy-policy.yml
stated_fields:
- role
- data_categories
- purposes
- retention
- transfers
- dpa
- deletion
- rights
- sale_or_sharing
summary_line: 15 quoted statements, read from HiveMQ's own page on 2026-11-09.
synthetic: false
tags:
- MQTT
- IoT
- Messaging
- Message Broker
- Pub/Sub
- WebSocket
- Real-Time
---
