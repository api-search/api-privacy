---
api_specs:
- filename: sully-ai-openapi-generated.yml
  format: yaml
  label: Sully AI API
  slug: scribe
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sully-ai/openapi/_ae-authored/sully-ai-openapi-generated.yml
claim_count: 22
description: ''
doc:
  data_categories:
  - category: identifying
    text: Name Date of birth Insurance information
  - category: health
    text: Patient chart information (Visit Notes, Lab Tests, Orders, Results, Medication, and everything under your chart in the doctor’s EMR).
  - category: financial
    text: Payment method
  - category: contact
    text: Home address
  - category: professional
    text: Job title Employer name Work address Work email Work phone number
  - category: device
    text: The information may include internet protocol (IP) addresses, the region or general location where your computer or device is accessing the internet, browser type, operating system
  deletion:
    route: request via privacy@sully.ai or account settings
    text: All personal data that Sully.ai controls may be deleted upon verified request from Data Subjects or their authorized agents.
  dpa:
    available: true
    text: For more details on how we process personal data on behalf of our customers, including information about our data handling practices and sub-processors, please see our Data Processing Agreement (DPA).
    url: null
  purposes:
  - purpose: provide services to prospects and customers
    text: We use this information to provide prospects and customers with services.
  - purpose: improve website and analyze trends
    text: We use this information to help improve Our site to better suit Our users’ needs.
  residency:
  - region: United States
    text: Information We collect about you will be processed in the United States.
  retention:
  - period: as long as your account is active or as needed to provide you services
    scope: personal information generally
    text: We will retain your information for as long as your account is active or as needed to provide you services.
  - period: a minimum of six (6) years from the date of its creation, or the date when it last was in effect, whichever is later
    scope: HIPAA data
    text: Data subject to the Health Insurance Portability and Accountability Act (“HIPAA”) will be retained for a minimum of six (6) years from the date of its creation, or the date when it last was in effect, whichever is later.
  rights:
  - right: access
    text: If you wish to confirm that Sully.ai is processing your personal data, or to have access to the personal data Sully.ai may have about you, please contact us.
  - right: correction
    text: You have a right to correct (rectify) the record of your personal data maintained by Sully.ai if it is inaccurate.
  - right: erasure
    text: You may request that Sully.ai erase that data or cease processing it, subject to certain exceptions.
  - right: portability
    text: When technically feasible, Sully.ai will—at your request—provide your personal data to you.
  - right: objection
    text: In addition, you can object to the processing of your personal information, ask us to restrict the processing of your personal information, or request portability of your personal information.
  - right: opt-out of sale
    text: If the business sells Personal Information, you have a right to opt-out of that sale.
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: prohibited
    text: We do not sell personal information to anyone and only share it with third parties who are facilitating the delivery of Our services.
  subprocessors:
    text: 'A list of Our third party sub processors can be found here: Square Waystar Elation Health Google OpenAI Twilio'
    url: null
  transfers:
  - mechanism: SCC
    text: Sully.ai is providing for appropriate safeguards by entering binding, standard data protection clauses, enforceable by data subjects in the EEA and the UK.
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Sully AI
provenance_date: '2026-11-10'
provider_name: Sully AI
provider_slug: sully-ai
slug: sully-ai-privacy-policy
source_date: '2026-11-10'
source_filename: sully-ai-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://www.sully.ai/privacy-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Sully AI\naid: sully-ai\nurl: https://www.sully.ai/privacy-policy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: identifying\n  text: Name Date of birth Insurance information\n- category: health\n  text: Patient chart information (Visit Notes, Lab Tests, Orders, Results, Medication, and everything under your\n    chart in the doctor’s EMR).\n- category: financial\n  text: Payment method\n- category: contact\n  text: Home address\n- category: professional\n  text: Job title Employer name Work address Work email Work phone number\n- category: device\n  text:\
  \ The information may include internet protocol (IP) addresses, the region or general location where your\n    computer or device is accessing the internet, browser type, operating system\npurposes:\n- purpose: provide services to prospects and customers\n  text: We use this information to provide prospects and customers with services.\n- purpose: improve website and analyze trends\n  text: We use this information to help improve Our site to better suit Our users’ needs.\nretention:\n- scope: personal information generally\n  period: as long as your account is active or as needed to provide you services\n  text: We will retain your information for as long as your account is active or as needed to provide you services.\n- scope: HIPAA data\n  period: a minimum of six (6) years from the date of its creation, or the date when it last was in effect, whichever\n    is later\n  text: Data subject to the Health Insurance Portability and Accountability Act (“HIPAA”) will be retained for a\n  \
  \  minimum of six (6) years from the date of its creation, or the date when it last was in effect, whichever is\n    later.\nresidency:\n- region: United States\n  text: Information We collect about you will be processed in the United States.\ntransfers:\n- mechanism: SCC\n  text: Sully.ai is providing for appropriate safeguards by entering binding, standard data protection clauses,\n    enforceable by data subjects in the EEA and the UK.\nsubprocessors:\n  url: null\n  text: 'A list of Our third party sub processors can be found here: Square Waystar Elation Health Google OpenAI\n    Twilio'\ndpa:\n  available: true\n  url: null\n  text: For more details on how we process personal data on behalf of our customers, including information about\n    our data handling practices and sub-processors, please see our Data Processing Agreement (DPA).\ndeletion:\n  route: request via privacy@sully.ai or account settings\n  text: All personal data that Sully.ai controls may be deleted upon verified\
  \ request from Data Subjects or their\n    authorized agents.\nrights:\n- right: access\n  text: If you wish to confirm that Sully.ai is processing your personal data, or to have access to the personal\n    data Sully.ai may have about you, please contact us.\n- right: correction\n  text: You have a right to correct (rectify) the record of your personal data maintained by Sully.ai if it is inaccurate.\n- right: erasure\n  text: You may request that Sully.ai erase that data or cease processing it, subject to certain exceptions.\n- right: portability\n  text: When technically feasible, Sully.ai will—at your request—provide your personal data to you.\n- right: objection\n  text: In addition, you can object to the processing of your personal information, ask us to restrict the processing\n    of your personal information, or request portability of your personal information.\n- right: opt-out of sale\n  text: If the business sells Personal Information, you have a right to opt-out of that sale.\n\
  sale_or_sharing:\n  stance: prohibited\n  text: We do not sell personal information to anyone and only share it with third parties who are facilitating\n    the delivery of Our services.\n"
source_yaml_url: https://artifacts.apis.io/sully-ai/privacy/sully-ai-privacy-policy.yml
stated_fields:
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
summary_line: 22 quoted statements, read from Sully AI's own page on 2026-11-10.
synthetic: false
tags:
- Healthcare
- Health Tech
- Medical AI
- Clinical AI
- AI Scribe
- Ambient Scribe
- Clinical Documentation
- SOAP Notes
- Medical Coding
- ICD-10
- CPT
- SNOMED
- Speech-to-Text
- Audio Transcription
- Real-Time Streaming
- WebSocket
- Webhook
- EHR Integration
- Epic
- Cerner
- HIPAA
- AI Agents
- Workflow Automation
- Healthcare Automation
---
