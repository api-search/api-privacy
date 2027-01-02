---
api_specs:
- filename: agentphone-agent-webhooks-api-openapi.yml
  format: yaml
  label: AgentPhone Agent Webhooks API
  slug: agentphone-agent-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-agent-webhooks-api-openapi.yml
- filename: agentphone-agents-api-openapi.yml
  format: yaml
  label: AgentPhone Agents API
  slug: agentphone-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-agents-api-openapi.yml
- filename: agentphone-calls-api-openapi.yml
  format: yaml
  label: AgentPhone Calls API
  slug: agentphone-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-calls-api-openapi.yml
- filename: agentphone-contacts-api-openapi.yml
  format: yaml
  label: AgentPhone Contacts API
  slug: agentphone-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-contacts-api-openapi.yml
- filename: agentphone-conversations-api-openapi.yml
  format: yaml
  label: AgentPhone Conversations API
  slug: agentphone-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-conversations-api-openapi.yml
- filename: agentphone-location-api-openapi.yml
  format: yaml
  label: AgentPhone Location API
  slug: agentphone-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-location-api-openapi.yml
- filename: agentphone-messages-api-openapi.yml
  format: yaml
  label: AgentPhone Messages API
  slug: agentphone-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-messages-api-openapi.yml
- filename: agentphone-numbers-api-openapi.yml
  format: yaml
  label: AgentPhone Numbers API
  slug: agentphone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-numbers-api-openapi.yml
- filename: agentphone-registration-api-openapi.yml
  format: yaml
  label: AgentPhone Registration API
  slug: agentphone-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-registration-api-openapi.yml
- filename: agentphone-usage-api-openapi.yml
  format: yaml
  label: AgentPhone Usage API
  slug: agentphone-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-usage-api-openapi.yml
- filename: agentphone-webhooks-api-openapi.yml
  format: yaml
  label: AgentPhone Webhooks API
  slug: agentphone-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-webhooks-api-openapi.yml
- filename: agentphone-agent-signup-api-openapi.yml
  format: yaml
  label: AgentPhone Agent Signup API
  slug: agentphone-agent-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-agent-signup-api-openapi.yml
- filename: agentphone-contact-cards-api-openapi.yml
  format: yaml
  label: AgentPhone contact cards API
  slug: agentphone-contact-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-contact-cards-api-openapi.yml
- filename: agentphone-feedback-api-openapi.yml
  format: yaml
  label: AgentPhone Feedback API
  slug: agentphone-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-feedback-api-openapi.yml
- filename: agentphone-integrations-api-openapi.yml
  format: yaml
  label: AgentPhone Integrations API
  slug: agentphone-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-integrations-api-openapi.yml
- filename: agentphone-sip-trunks-api-openapi.yml
  format: yaml
  label: AgentPhone Sip Trunks API
  slug: agentphone-sip-trunks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-sip-trunks-api-openapi.yml
- filename: agentphone-verification-api-openapi.yml
  format: yaml
  label: AgentPhone Verification API
  slug: agentphone-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-verification-api-openapi.yml
- filename: agentphone-whatsapp-api-openapi.yml
  format: yaml
  label: AgentPhone WhatsApp API
  slug: agentphone-whatsapp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-whatsapp-api-openapi.yml
- filename: agentphone-caller-name-api-openapi.yml
  format: yaml
  label: AgentPhone caller name API
  slug: agentphone-caller-name-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-caller-name-api-openapi.yml
- filename: agentphone-subaccounts-api-openapi.yml
  format: yaml
  label: AgentPhone Subaccounts API
  slug: agentphone-subaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentphone/openapi/agentphone-subaccounts-api-openapi.yml
claim_count: 23
description: ''
doc:
  data_categories:
  - category: contact
    text: name, email, organization, billing address, payment information (handled by our payment processor — we never store full card numbers)
  - category: communication
    text: Customer Data — call audio, transcripts, message bodies, attachments, contact lists, agent prompts, and webhook configuration that you submit through the Service.
  - category: device
    text: Product telemetry — log lines, request and response metadata, IP address, device and browser information, dashboard click events, and crash reports.
  - category: communication
    text: Telephony metadata — the phone numbers (yours and the other party's), call start and end times, duration, message direction, delivery status, error codes, carrier identifiers
  deletion:
    route: Email privacy requests to [email protected] or use the privacy controls in the dashboard
    text: To exercise these rights, email [email protected] from the address on your account, or use the privacy controls in the dashboard.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: Provide the Service
    text: Provide the Service — provision numbers, route calls and messages, generate transcripts, deliver webhooks, run the dashboard.
  - purpose: Billing and carrier payments
    text: Bill you and pay carriers, taxes, and regulatory fees.
  - purpose: Security
    text: Secure the Service — detect fraud, abuse, spam, brute-force attempts, and traffic that violates carrier rules.
  - purpose: Legal compliance
    text: Comply with law — including TCPA, CAN-SPAM, GDPR, CCPA, and lawful requests from carriers and regulators.
  - purpose: Service improvement
    text: Improve the Service — understand how features perform, debug issues, and prioritize work.
  residency:
  - region: United States
    text: We are based in the United States and process data there and in other countries.
  retention:
  - period: for the life of the account, plus up to 24 months after deletion
    scope: Account data
    text: Account data — for the life of the account, plus up to 24 months after deletion for billing reconciliation, dispute resolution, and audit.
  - period: while your account is active
    scope: Customer Data
    text: Customer Data (calls, messages, recordings, transcripts) — retained while your account is active.
  - period: up to 24 months
    scope: Telephony metadata
    text: Telephony metadata — for up to 24 months , to support carrier reconciliation and security investigations.
  - period: 30–90 days
    scope: Logs and product telemetry
    text: Logs and product telemetry — generally 30–90 days , and longer when an investigation is open.
  rights:
  - right: Access
    text: Access — request a copy of the personal information we hold about you.
  - right: Correction
    text: Correction — ask us to correct information that is inaccurate.
  - right: Deletion
    text: Deletion — ask us to delete personal information, subject to legal retention obligations.
  - right: Portability
    text: Portability — receive your information in a portable format.
  - right: Objection / restriction
    text: Objection / restriction — object to or restrict certain processing.
  - right: Withdraw consent
    text: Withdraw consent — where we rely on consent, you can withdraw it without affecting prior processing.
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: prohibited
    text: We do not sell personal information.
  subprocessors:
    text: null
    url: null
  transfers:
  - mechanism: SCC
    text: we rely on the European Commission's Standard Contractual Clauses (with the UK Addendum where applicable) or another lawful transfer mechanism.
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: AgentPhone
provenance_date: '2026-11-09'
provider_name: AgentPhone
provider_slug: agentphone
slug: agentphone-privacy-policy
source_date: '2026-11-09'
source_filename: agentphone-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://agentphone.ai/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: AgentPhone\naid: agentphone\nurl: https://agentphone.ai/privacy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: contact\n  text: name, email, organization, billing address, payment information (handled by our payment processor — we never\n    store full card numbers)\n- category: communication\n  text: Customer Data — call audio, transcripts, message bodies, attachments, contact lists, agent prompts, and\n    webhook configuration that you submit through the Service.\n- category: device\n  text: Product telemetry — log lines, request and response metadata,\
  \ IP address, device and browser information,\n    dashboard click events, and crash reports.\n- category: communication\n  text: Telephony metadata — the phone numbers (yours and the other party's), call start and end times, duration,\n    message direction, delivery status, error codes, carrier identifiers\npurposes:\n- purpose: Provide the Service\n  text: Provide the Service — provision numbers, route calls and messages, generate transcripts, deliver webhooks,\n    run the dashboard.\n- purpose: Billing and carrier payments\n  text: Bill you and pay carriers, taxes, and regulatory fees.\n- purpose: Security\n  text: Secure the Service — detect fraud, abuse, spam, brute-force attempts, and traffic that violates carrier\n    rules.\n- purpose: Legal compliance\n  text: Comply with law — including TCPA, CAN-SPAM, GDPR, CCPA, and lawful requests from carriers and regulators.\n- purpose: Service improvement\n  text: Improve the Service — understand how features perform, debug issues, and\
  \ prioritize work.\nretention:\n- scope: Account data\n  period: for the life of the account, plus up to 24 months after deletion\n  text: Account data — for the life of the account, plus up to 24 months after deletion for billing reconciliation,\n    dispute resolution, and audit.\n- scope: Customer Data\n  period: while your account is active\n  text: Customer Data (calls, messages, recordings, transcripts) — retained while your account is active.\n- scope: Telephony metadata\n  period: up to 24 months\n  text: Telephony metadata — for up to 24 months , to support carrier reconciliation and security investigations.\n- scope: Logs and product telemetry\n  period: 30–90 days\n  text: Logs and product telemetry — generally 30–90 days , and longer when an investigation is open.\nresidency:\n- region: United States\n  text: We are based in the United States and process data there and in other countries.\ntransfers:\n- mechanism: SCC\n  text: we rely on the European Commission's Standard Contractual\
  \ Clauses (with the UK Addendum where applicable)\n    or another lawful transfer mechanism.\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: Email privacy requests to [email protected] or use the privacy controls in the dashboard\n  text: To exercise these rights, email [email protected] from the address on your account, or use the privacy controls\n    in the dashboard.\nrights:\n- right: Access\n  text: Access — request a copy of the personal information we hold about you.\n- right: Correction\n  text: Correction — ask us to correct information that is inaccurate.\n- right: Deletion\n  text: Deletion — ask us to delete personal information, subject to legal retention obligations.\n- right: Portability\n  text: Portability — receive your information in a portable format.\n- right: Objection / restriction\n  text: Objection / restriction — object to or restrict certain processing.\n- right: Withdraw consent\n  text: Withdraw\
  \ consent — where we rely on consent, you can withdraw it without affecting prior processing.\nsale_or_sharing:\n  stance: prohibited\n  text: We do not sell personal information.\n"
source_yaml_url: https://artifacts.apis.io/agentphone/privacy/agentphone-privacy-policy.yml
stated_fields:
- data_categories
- purposes
- retention
- residency
- transfers
- deletion
- rights
- sale_or_sharing
summary_line: 23 quoted statements, read from AgentPhone's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Telephony
- Phone Numbers
- SMS
- Voice
- AI Agents
- Messaging
- Communications
- Webhook
- MCP
- I Message
---
