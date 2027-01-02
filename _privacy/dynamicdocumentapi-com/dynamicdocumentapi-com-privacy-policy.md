---
api_specs:
- filename: dynamicdocumentapi-com-account-api-openapi.yml
  format: yaml
  label: Dynamic Document API Account API
  slug: dynamicdocumentapi-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-account-api-openapi.yml
- filename: dynamicdocumentapi-com-batches-api-openapi.yml
  format: yaml
  label: Dynamic Document API Batches API
  slug: dynamicdocumentapi-com-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-batches-api-openapi.yml
- filename: dynamicdocumentapi-com-e-invoices-api-openapi.yml
  format: yaml
  label: Dynamic Document API E Invoices API
  slug: dynamicdocumentapi-com-e-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-e-invoices-api-openapi.yml
- filename: dynamicdocumentapi-com-email-api-openapi.yml
  format: yaml
  label: Dynamic Document API Email API
  slug: dynamicdocumentapi-com-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-email-api-openapi.yml
- filename: dynamicdocumentapi-com-pdf-tools-api-openapi.yml
  format: yaml
  label: Dynamic Document API PDF tools API
  slug: dynamicdocumentapi-com-pdf-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-pdf-tools-api-openapi.yml
- filename: dynamicdocumentapi-com-renders-api-openapi.yml
  format: yaml
  label: Dynamic Document API Renders API
  slug: dynamicdocumentapi-com-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-renders-api-openapi.yml
- filename: dynamicdocumentapi-com-signed-links-api-openapi.yml
  format: yaml
  label: Dynamic Document API Signed links API
  slug: dynamicdocumentapi-com-signed-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-signed-links-api-openapi.yml
- filename: dynamicdocumentapi-com-storage-api-openapi.yml
  format: yaml
  label: Dynamic Document API Storage API
  slug: dynamicdocumentapi-com-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-storage-api-openapi.yml
- filename: dynamicdocumentapi-com-templates-api-openapi.yml
  format: yaml
  label: Dynamic Document API Templates API
  slug: dynamicdocumentapi-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-templates-api-openapi.yml
- filename: dynamicdocumentapi-com-uploads-api-openapi.yml
  format: yaml
  label: Dynamic Document API Uploads API
  slug: dynamicdocumentapi-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-uploads-api-openapi.yml
- filename: dynamicdocumentapi-com-webhooks-api-openapi.yml
  format: yaml
  label: Dynamic Document API Webhooks API
  slug: dynamicdocumentapi-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dynamicdocumentapi-com/openapi/dynamicdocumentapi-com-webhooks-api-openapi.yml
claim_count: 29
description: ''
doc:
  data_categories:
  - category: contact
    text: Name, email, password hash, language, time zone, marketing preference
  - category: financial
    text: Billing contact, billing address, tax ID, subscription status
  - category: device
    text: IP address and browser signals during sign-up and login
  - category: behavioral
    text: pages viewed, time, referrer, device and browser, approximate location (Google Analytics)
  - category: communication
    text: Emails you send us, with attachments
  deletion:
    route: Delete your workspace or account in the dashboard
    text: 'Much of it is also self-service in the workspace: change your account details, download your templates and files, or delete your workspace or account.'
  dpa:
    available: true
    text: We are a processor for whatever is inside the documents you generate — the payload you send to the API, the templates you build, the files we return. We process that only on your instructions, under the Data Processing Agreement
    url: https://dynamicdocumentapi.com/dpa
  purposes:
  - purpose: Creating and running your account
    text: Creating and running your account
  - purpose: Billing and tax records
    text: Charging for paid plans and keeping tax records
  - purpose: Security and abuse protection
    text: Detecting attacks, investigating incidents, showing you who did what
  - purpose: Website analytics with consent
    text: Understanding how the website and the dashboard are used and which channels lead to sign-ups and purchases, so we can improve them
  residency:
  - region: European Union (Germany)
    text: We run the Service in the European Union. Servers and file storage are in data centres in Germany
  retention:
  - period: 7 days
    scope: Generated files
    text: 'Generated files 7 days by default (files from test keys: 1 day).'
  - period: 1 year
    scope: Audit log
    text: Audit log 1 year; visible in the dashboard for 30, 90 or 365 days depending on plan
  - period: 1 year
    scope: Security logs
    text: Security logs 1 year
  - period: 6 years
    scope: Billing records
    text: Billing records 6 years, as Cypriot tax law requires
  - period: 3 years
    scope: Emails and support conversations
    text: Emails and support conversations 3 years
  - period: 14 days
    scope: Access logs
    text: Access logs of the application 14 days
  rights:
  - right: Access
    text: You can ask us to give you a copy of your data
  - right: Correction
    text: correct it
  - right: Deletion
    text: delete it
  - right: Restriction
    text: restrict its processing
  - right: Portability
    text: hand it to another provider in a portable format
  - right: Objection
    text: You can object to processing we base on legitimate interests, including profiling
  - right: Withdraw consent
    text: You can withdraw consent at any time, with effect for the future.
  role:
    text: We are the controller for data about you as a visitor, account holder or contact
    value: both
  sale_or_sharing:
    stance: prohibited
    text: We do not sell personal data and we do not share it for cross-context behavioural advertising.
  subprocessors:
    text: The current list, with purpose and location, is on the sub-processors page
    url: https://dynamicdocumentapi.com/sub-processors
  transfers:
  - mechanism: DPF
    text: US companies certified under the EU–US Data Privacy Framework
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Dynamic Document API
provenance_date: '2026-11-09'
provider_name: Dynamic Document API
provider_slug: dynamicdocumentapi-com
slug: dynamicdocumentapi-com-privacy-policy
source_date: '2026-11-09'
source_filename: dynamicdocumentapi-com-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://dynamicdocumentapi.com/privacy/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Dynamic Document API\naid: dynamicdocumentapi-com\nurl: https://dynamicdocumentapi.com/privacy/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: both\n  text: We are the controller for data about you as a visitor, account holder or contact\ndata_categories:\n- category: contact\n  text: Name, email, password hash, language, time zone, marketing preference\n- category: financial\n  text: Billing contact, billing address, tax ID, subscription status\n- category: device\n  text: IP address and browser signals during sign-up and login\n- category: behavioral\n  text: pages viewed, time, referrer, device and browser,\
  \ approximate location (Google Analytics)\n- category: communication\n  text: Emails you send us, with attachments\npurposes:\n- purpose: Creating and running your account\n  text: Creating and running your account\n- purpose: Billing and tax records\n  text: Charging for paid plans and keeping tax records\n- purpose: Security and abuse protection\n  text: Detecting attacks, investigating incidents, showing you who did what\n- purpose: Website analytics with consent\n  text: Understanding how the website and the dashboard are used and which channels lead to sign-ups and purchases,\n    so we can improve them\nretention:\n- scope: Generated files\n  period: 7 days\n  text: 'Generated files 7 days by default (files from test keys: 1 day).'\n- scope: Audit log\n  period: 1 year\n  text: Audit log 1 year; visible in the dashboard for 30, 90 or 365 days depending on plan\n- scope: Security logs\n  period: 1 year\n  text: Security logs 1 year\n- scope: Billing records\n  period: 6 years\n  text:\
  \ Billing records 6 years, as Cypriot tax law requires\n- scope: Emails and support conversations\n  period: 3 years\n  text: Emails and support conversations 3 years\n- scope: Access logs\n  period: 14 days\n  text: Access logs of the application 14 days\nresidency:\n- region: European Union (Germany)\n  text: We run the Service in the European Union. Servers and file storage are in data centres in Germany\ntransfers:\n- mechanism: DPF\n  text: US companies certified under the EU–US Data Privacy Framework\nsubprocessors:\n  url: https://dynamicdocumentapi.com/sub-processors\n  text: The current list, with purpose and location, is on the sub-processors page\ndpa:\n  available: true\n  url: https://dynamicdocumentapi.com/dpa\n  text: We are a processor for whatever is inside the documents you generate — the payload you send to the API,\n    the templates you build, the files we return. We process that only on your instructions, under the Data Processing\n    Agreement\ndeletion:\n  route:\
  \ Delete your workspace or account in the dashboard\n  text: 'Much of it is also self-service in the workspace: change your account details, download your templates\n    and files, or delete your workspace or account.'\nrights:\n- right: Access\n  text: You can ask us to give you a copy of your data\n- right: Correction\n  text: correct it\n- right: Deletion\n  text: delete it\n- right: Restriction\n  text: restrict its processing\n- right: Portability\n  text: hand it to another provider in a portable format\n- right: Objection\n  text: You can object to processing we base on legitimate interests, including profiling\n- right: Withdraw consent\n  text: You can withdraw consent at any time, with effect for the future.\nsale_or_sharing:\n  stance: prohibited\n  text: We do not sell personal data and we do not share it for cross-context behavioural advertising.\n"
source_yaml_url: https://artifacts.apis.io/dynamicdocumentapi-com/privacy/dynamicdocumentapi-com-privacy-policy.yml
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
summary_line: 29 quoted statements, read from Dynamic Document API's own page on 2026-11-09.
synthetic: false
tags:
- Company
- PDF
- Document Rendering
- Factur-X
- ZUGFeRD
- XRechnung
- E-Invoicing
- REST API
---
