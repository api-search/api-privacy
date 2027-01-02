---
api_specs:
- filename: heidi-health-ask-heidi-api-openapi.yml
  format: yaml
  label: Heidi Health Ask Heidi API
  slug: heidi-health-ask-heidi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-ask-heidi-api-openapi.yml
- filename: heidi-health-authentication-api-openapi.yml
  format: yaml
  label: Heidi Health Authentication API
  slug: heidi-health-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-authentication-api-openapi.yml
- filename: heidi-health-clinical-coding-api-openapi.yml
  format: yaml
  label: Heidi Health Clinical Coding API
  slug: heidi-health-clinical-coding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-clinical-coding-api-openapi.yml
- filename: heidi-health-consult-notes-api-openapi.yml
  format: yaml
  label: Heidi Health Consult Notes API
  slug: heidi-health-consult-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-consult-notes-api-openapi.yml
- filename: heidi-health-documents-api-openapi.yml
  format: yaml
  label: Heidi Health Documents API
  slug: heidi-health-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-documents-api-openapi.yml
- filename: heidi-health-patient-profiles-api-openapi.yml
  format: yaml
  label: Heidi Health Patient Profiles API
  slug: heidi-health-patient-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-patient-profiles-api-openapi.yml
- filename: heidi-health-session-context-api-openapi.yml
  format: yaml
  label: Heidi Health Session Context API
  slug: heidi-health-session-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-session-context-api-openapi.yml
- filename: heidi-health-sessions-api-openapi.yml
  format: yaml
  label: Heidi Health Sessions API
  slug: heidi-health-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-sessions-api-openapi.yml
- filename: heidi-health-templates-api-openapi.yml
  format: yaml
  label: Heidi Health Templates API
  slug: heidi-health-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-templates-api-openapi.yml
- filename: heidi-health-transcription-api-openapi.yml
  format: yaml
  label: Heidi Health Transcription API
  slug: heidi-health-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-transcription-api-openapi.yml
- filename: heidi-health-heidi-api-api-openapi.yml
  format: yaml
  label: Heidi Health Heidi API
  slug: heidi-health-heidi-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-heidi-api-api-openapi.yml
claim_count: 28
description: ''
doc:
  data_categories:
  - category: identifying
    text: Your name, address, age or date of birth, gender, contact number and email address.
  - category: health
    text: We collect Health Information about Practitioners and Patients when Practitioners or Patients access or use our products
  - category: financial
    text: Payment information you provide so you can pay for services, which may include credit card information, bank account details and health scheme card and claim details.
  - category: location
    text: Your device ID, device type, geo-location information, computer and connection information, statistics on page views, traffic to and from our sites, IP address and standard web log information.
  - category: behavioral
    text: Information about how you work, including preferences you tell us and patterns in the edits you make, used to tailor outputs to you.
  - category: communication
    text: we collect the queries, prompts and other content you enter, any material you upload or attach, and the outputs generated in response.
  deletion:
    route: Contact compliance@heidihealth.com or use the deletion mechanisms in the account settings
    text: Delete — ask us to delete your account and the information held in it, subject to information we are required or permitted by law to keep
  dpa:
    available: true
    text: 'we ensure that: 11.1. data processing agreements are in place'
    url: null
  purposes:
  - purpose: Access and services
    text: To enable you to access and use our Site, Platform and other services.
  - purpose: Practitioner-facing products
    text: To generate clinical notes, letters, summaries and related documentation on behalf of Practitioners for their review and approval
  - purpose: Marketing
    text: To send you marketing and promotional messages and other information that may interest you (see section 10)
  - purpose: Safety and integrity
    text: we use automated systems to screen queries, inputs and activity for fraud, abuse or unsafe use
  residency:
  - region: Australia, US, UK, EU, Canada, Switzerland
    text: Depending on your region, information is currently stored in Australia, the United States, the United Kingdom, the European Union (Germany and Ireland), Canada or Switzerland
  - region: Canada
    text: Information about Canadian users is stored in Canada (AWS Canada Central, Montréal)
  retention:
  - period: 12 months
    scope: Account information
    text: For the life of your account and up to 12 months after closure.
  - period: null
    scope: Audio
    text: Audio is used to create your transcript and is deleted as soon as processing is complete, unless you enable a feature that saves recordings.
  - period: 24 months
    scope: Recruitment information
    text: Up to 24 months after the recruitment process ends, unless you ask us to keep your application on file.
  - period: 12 months
    scope: Security and audit logs
    text: At least 12 months.
  rights:
  - right: Access
    text: Access — request a copy of your information
  - right: Correct
    text: Correct — ask us to correct or update your information
  - right: Delete
    text: Delete — ask us to delete your account and the information held in it
  - right: Port
    text: Port — receive certain information in a structured, commonly used, machine-readable format
  - right: Object
    text: Restrict or object — restrict or object to certain processing, including direct marketing
  - right: Withdraw consent
    text: Withdraw consent — withdraw consent at any time, where processing is based on consent
  role:
    text: We act in two different roles, and it matters which one applies to you.
    value: both
  sale_or_sharing:
    stance: prohibited
    text: Sponsors receive only aggregate, de-identified reporting
  subprocessors:
    text: null
    url: null
  transfers:
  - mechanism: SCC
    text: standard contractual clauses (including the UK Addendum or International Data Transfer Agreement, where applicable)
  - mechanism: adequacy
    text: or an adequacy decision
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Heidi Health
provenance_date: '2026-11-09'
provider_name: Heidi Health
provider_slug: heidi-health
slug: heidi-health-privacy-policy
source_date: '2026-11-09'
source_filename: heidi-health-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://www.heidihealth.com/en-us/legal/privacy-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Heidi Health\naid: heidi-health\nurl: https://www.heidihealth.com/en-us/legal/privacy-policy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: both\n  text: We act in two different roles, and it matters which one applies to you.\ndata_categories:\n- category: identifying\n  text: Your name, address, age or date of birth, gender, contact number and email address.\n- category: health\n  text: We collect Health Information about Practitioners and Patients when Practitioners or Patients access or\n    use our products\n- category: financial\n  text: Payment information you provide so you can pay for services, which\
  \ may include credit card information,\n    bank account details and health scheme card and claim details.\n- category: location\n  text: Your device ID, device type, geo-location information, computer and connection information, statistics on\n    page views, traffic to and from our sites, IP address and standard web log information.\n- category: behavioral\n  text: Information about how you work, including preferences you tell us and patterns in the edits you make, used\n    to tailor outputs to you.\n- category: communication\n  text: we collect the queries, prompts and other content you enter, any material you upload or attach, and the\n    outputs generated in response.\npurposes:\n- purpose: Access and services\n  text: To enable you to access and use our Site, Platform and other services.\n- purpose: Practitioner-facing products\n  text: To generate clinical notes, letters, summaries and related documentation on behalf of Practitioners for\n    their review and approval\n- purpose:\
  \ Marketing\n  text: To send you marketing and promotional messages and other information that may interest you (see section\n    10)\n- purpose: Safety and integrity\n  text: we use automated systems to screen queries, inputs and activity for fraud, abuse or unsafe use\nretention:\n- scope: Account information\n  period: 12 months\n  text: For the life of your account and up to 12 months after closure.\n- scope: Audio\n  period: null\n  text: Audio is used to create your transcript and is deleted as soon as processing is complete, unless you enable\n    a feature that saves recordings.\n- scope: Recruitment information\n  period: 24 months\n  text: Up to 24 months after the recruitment process ends, unless you ask us to keep your application on file.\n- scope: Security and audit logs\n  period: 12 months\n  text: At least 12 months.\nresidency:\n- region: Australia, US, UK, EU, Canada, Switzerland\n  text: Depending on your region, information is currently stored in Australia, the United\
  \ States, the United Kingdom,\n    the European Union (Germany and Ireland), Canada or Switzerland\n- region: Canada\n  text: Information about Canadian users is stored in Canada (AWS Canada Central, Montréal)\ntransfers:\n- mechanism: SCC\n  text: standard contractual clauses (including the UK Addendum or International Data Transfer Agreement, where\n    applicable)\n- mechanism: adequacy\n  text: or an adequacy decision\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: true\n  url: null\n  text: 'we ensure that: 11.1. data processing agreements are in place'\ndeletion:\n  route: Contact compliance@heidihealth.com or use the deletion mechanisms in the account settings\n  text: Delete — ask us to delete your account and the information held in it, subject to information we are required\n    or permitted by law to keep\nrights:\n- right: Access\n  text: Access — request a copy of your information\n- right: Correct\n  text: Correct — ask us to correct or update your information\n\
  - right: Delete\n  text: Delete — ask us to delete your account and the information held in it\n- right: Port\n  text: Port — receive certain information in a structured, commonly used, machine-readable format\n- right: Object\n  text: Restrict or object — restrict or object to certain processing, including direct marketing\n- right: Withdraw consent\n  text: Withdraw consent — withdraw consent at any time, where processing is based on consent\nsale_or_sharing:\n  stance: prohibited\n  text: Sponsors receive only aggregate, de-identified reporting\n"
source_yaml_url: https://artifacts.apis.io/heidi-health/privacy/heidi-health-privacy-policy.yml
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
summary_line: 28 quoted statements, read from Heidi Health's own page on 2026-11-09.
synthetic: false
tags:
- Healthcare
- Health Tech
- AI Medical Scribe
- Ambient AI
- Clinical Documentation
- Clinical Decision Support
- Artificial Intelligence
- Speech-to-Text
- Transcription
- EHR Integration
- Electronic Health Records
- Telehealth
- Clinical Coding
- ICD-10
- SNOMED
- HIPAA
- GDPR
- SOC 2
- ISO 27001
- ISO 42001
- Wearables
- Voice
- Audio
- Australia
- Melbourne
---
