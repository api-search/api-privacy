---
api_specs:
- filename: linear-app-openapi-generated.yml
  format: yaml
  label: Linear API
  slug: linear-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linear-app/openapi/_ae-authored/linear-app-openapi-generated.yml
claim_count: 32
description: ''
doc:
  data_categories:
  - category: identifying
    text: First and last name Email Date of birth Physical address Unique identifiers such as passwords
  - category: financial
    text: Payment card type Last 4 digits of payment card Billing address, phone number, and email
  - category: device
    text: IP address Device ID Domain server Type of device/operating system/browser used to access the Services
  - category: behavioral
    text: Web page interactions Referring webpage/source through which you accessed the Services
  - category: communication
    text: Identifying information in emails or letters you send us
  - category: identifying
    source: https://linear.app/dpa
    text: Categories of Personal Data include name, location, email address, date of birth, physical address, unique identifiers such as passwords.
  - category: financial
    source: https://linear.app/dpa
    text: billing information of individuals that Customer has associated with its account
  deletion:
    route: email hello@linear.app
    text: For more information about these rights, or to submit a request, please email us at hello@linear.app.
  dpa:
    available: true
    source: https://linear.app/dpa
    text: Data Processing Agreement – Linear
    url: https://linear.app/dpa
  purposes:
  - purpose: account management
    text: Creating and managing your account or other user profiles.
  - purpose: marketing
    text: Marketing and selling the Services.
  - purpose: legal compliance
    text: Fulfilling our legal obligations under applicable law, regulation, court order or other legal process
  - purpose: Fraud and misuse prevention
    source: https://linear.app/dpa
    text: to monitor, investigate, prevent and detect fraud, security incidents and other misuse of the Services
  residency:
  - region: United States
    text: The Services are hosted and operated in the United States (“U.S.”) through Linear and its service providers
  retention:
  - period: for as long as you have an open account with us
    scope: Personal Data about you
    text: We retain Personal Data about you for as long as you have an open account with us or as otherwise necessary to provide you with our Services.
  - period: three (3) years after the termination of the Agreement
    scope: Compliance records
    source: https://linear.app/dpa
    text: retain such records for a period of three (3) years after the termination of the Agreement
  rights:
  - right: access
    text: 'Access : You can request more information about the Personal Data we hold about you and request a copy of such Personal Data.'
  - right: rectification
    text: 'Rectification : If you believe that any Personal Data we are holding about you is incorrect or incomplete, you can request that we correct or supplement such data.'
  - right: erasure
    text: 'Erasure : You can request that we erase some or all of your Personal Data from our systems.'
  - right: portability
    text: 'Portability : You can ask for a copy of your Personal Data in a machine-readable format.'
  - right: objection
    text: 'Objection : You can contact us to let us know that you object to the further use or disclosure of your Personal Data for certain purposes, such as for direct marketing purposes.'
  - right: restriction of processing
    text: 'Restriction of Processing : You can ask us to restrict further processing of your Personal Data.'
  - right: withdraw consent
    text: 'Withdrawal of Consent : If we are processing your Personal Data based on your consent (as indicated at the time of collection of such data), you have the right to withdraw your consent at any time.'
  - right: Data export
    source: https://linear.app/dpa
    text: Customer can ask for a copy of its Personal Data in a machine-readable format.
  role:
    text: Linear will be the controller of your Personal Data processed in connection with the Services.
    value: controller
  sale_or_sharing:
    stance: conditional
    text: Depending on state laws that may be applicable to you, some of these disclosures may constitute a “sale” of your Personal Data.
  subprocessors:
    source: https://linear.app/dpa
    text: Linear provides a mechanism to subscribe to notifications of new Authorized Sub-Processors at https://linear.app/settings/account/notifications.
    url: null
  transfers:
  - mechanism: SCC
    text: a data processing agreement incorporating standard data protection clauses promulgated by the European Commission
  - mechanism: BCR
    text: binding corporate rules for data protection that align with the GDPR’s requirements
  - mechanism: other
    text: adherence to an industry- or technology-specific approved code of conduct blessed by the European Commission.
  - mechanism: SCC
    source: https://linear.app/dpa
    text: The parties agree that ex-EEA Transfers are made pursuant to the EU SCCs
  - mechanism: other
    source: https://linear.app/dpa
    text: The parties agree that ex-UK Transfers are made pursuant to the UK Addendum
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Linear
provenance_date: '2026-11-09'
provider_name: Linear
provider_slug: linear-app
slug: linear-app-privacy-policy
source_date: '2026-11-09'
source_filename: linear-app-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://linear.app/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Linear\naid: linear-app\nurl: https://linear.app/privacy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://linear.app/dpa\n  - https://linear.app/privacy\nrole:\n  value: controller\n  text: Linear will be the controller of your Personal Data processed in connection with the Services.\ndata_categories:\n- category: identifying\n  text: First and last name Email Date of birth Physical address Unique identifiers such as passwords\n- category: financial\n  text: Payment card type Last 4 digits of payment card Billing address, phone number, and email\n- category: device\n  text: IP address Device ID Domain server\
  \ Type of device/operating system/browser used to access the Services\n- category: behavioral\n  text: Web page interactions Referring webpage/source through which you accessed the Services\n- category: communication\n  text: Identifying information in emails or letters you send us\n- category: identifying\n  text: Categories of Personal Data include name, location, email address, date of birth, physical address, unique\n    identifiers such as passwords.\n  source: https://linear.app/dpa\n- category: financial\n  text: billing information of individuals that Customer has associated with its account\n  source: https://linear.app/dpa\npurposes:\n- purpose: account management\n  text: Creating and managing your account or other user profiles.\n- purpose: marketing\n  text: Marketing and selling the Services.\n- purpose: legal compliance\n  text: Fulfilling our legal obligations under applicable law, regulation, court order or other legal process\n- purpose: Fraud and misuse prevention\n\
  \  text: to monitor, investigate, prevent and detect fraud, security incidents and other misuse of the Services\n  source: https://linear.app/dpa\nretention:\n- scope: Personal Data about you\n  period: for as long as you have an open account with us\n  text: We retain Personal Data about you for as long as you have an open account with us or as otherwise necessary\n    to provide you with our Services.\n- scope: Compliance records\n  period: three (3) years after the termination of the Agreement\n  text: retain such records for a period of three (3) years after the termination of the Agreement\n  source: https://linear.app/dpa\nresidency:\n- region: United States\n  text: The Services are hosted and operated in the United States (“U.S.”) through Linear and its service providers\ntransfers:\n- mechanism: SCC\n  text: a data processing agreement incorporating standard data protection clauses promulgated by the European Commission\n- mechanism: BCR\n  text: binding corporate rules for data\
  \ protection that align with the GDPR’s requirements\n- mechanism: other\n  text: adherence to an industry- or technology-specific approved code of conduct blessed by the European Commission.\n- mechanism: SCC\n  text: The parties agree that ex-EEA Transfers are made pursuant to the EU SCCs\n  source: https://linear.app/dpa\n- mechanism: other\n  text: The parties agree that ex-UK Transfers are made pursuant to the UK Addendum\n  source: https://linear.app/dpa\nsubprocessors:\n  url: null\n  text: Linear provides a mechanism to subscribe to notifications of new Authorized Sub-Processors at https://linear.app/settings/account/notifications.\n  source: https://linear.app/dpa\ndpa:\n  available: true\n  url: https://linear.app/dpa\n  text: Data Processing Agreement – Linear\n  source: https://linear.app/dpa\ndeletion:\n  route: email hello@linear.app\n  text: For more information about these rights, or to submit a request, please email us at hello@linear.app.\nrights:\n- right: access\n \
  \ text: 'Access : You can request more information about the Personal Data we hold about you and request a copy\n    of such Personal Data.'\n- right: rectification\n  text: 'Rectification : If you believe that any Personal Data we are holding about you is incorrect or incomplete,\n    you can request that we correct or supplement such data.'\n- right: erasure\n  text: 'Erasure : You can request that we erase some or all of your Personal Data from our systems.'\n- right: portability\n  text: 'Portability : You can ask for a copy of your Personal Data in a machine-readable format.'\n- right: objection\n  text: 'Objection : You can contact us to let us know that you object to the further use or disclosure of your\n    Personal Data for certain purposes, such as for direct marketing purposes.'\n- right: restriction of processing\n  text: 'Restriction of Processing : You can ask us to restrict further processing of your Personal Data.'\n- right: withdraw consent\n  text: 'Withdrawal of Consent\
  \ : If we are processing your Personal Data based on your consent (as indicated at\n    the time of collection of such data), you have the right to withdraw your consent at any time.'\n- right: Data export\n  text: Customer can ask for a copy of its Personal Data in a machine-readable format.\n  source: https://linear.app/dpa\nsale_or_sharing:\n  stance: conditional\n  text: Depending on state laws that may be applicable to you, some of these disclosures may constitute a “sale”\n    of your Personal Data.\n"
source_yaml_url: https://artifacts.apis.io/linear-app/privacy/linear-app-privacy-policy.yml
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
summary_line: 32 quoted statements, read from Linear's own page on 2026-11-09.
synthetic: false
tags:
- Project Management
- Issue Tracking
- Productivity
- Software-as-a-Service
- GraphQL
- Developer Tools
- Agents
---
