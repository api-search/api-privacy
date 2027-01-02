---
api_specs:
- filename: tinyfish-automation-api-openapi.yml
  format: yaml
  label: TinyFish Automation API
  slug: tinyfish-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-automation-api-openapi.yml
- filename: tinyfish-runs-api-openapi.yml
  format: yaml
  label: TinyFish Runs API
  slug: tinyfish-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-runs-api-openapi.yml
- filename: tinyfish-tinyfish-browser-api-api-openapi.yml
  format: yaml
  label: TinyFish Browser API
  slug: tinyfish-tinyfish-browser-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-tinyfish-browser-api-api-openapi.yml
- filename: tinyfish-tinyfish-search-api-api-openapi.yml
  format: yaml
  label: TinyFish Search API
  slug: tinyfish-tinyfish-search-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-tinyfish-search-api-api-openapi.yml
- filename: tinyfish-usage-api-openapi.yml
  format: yaml
  label: TinyFish Usage API
  slug: tinyfish-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-usage-api-openapi.yml
- filename: tinyfish-vault-api-openapi.yml
  format: yaml
  label: TinyFish Vault API
  slug: tinyfish-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-vault-api-openapi.yml
- filename: tinyfish-fetch-api-openapi.yml
  format: yaml
  label: TinyFish Fetch API
  slug: tinyfish-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinyfish/openapi/tinyfish-fetch-api-openapi.yml
claim_count: 15
description: ''
doc:
  data_categories:
  - category: identifying
    text: Name, email address, company name, and account credentials when you create an account.
  - category: device
    text: Device type, operating system, browser type, IP address, and unique device identifiers.
  - category: behavioral
    text: Information about how you interact with our Services, including pages visited, features used, and time spent on our platform.
  - category: financial
    text: Billing address and payment card details when you subscribe to our paid services.
  deletion:
    route: Contact us
    text: When we no longer need your information, we will securely delete or anonymize it.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: Provide services
    text: Operate, maintain, and improve our Services, including processing your requests and providing customer support.
  - purpose: Marketing communications
    text: Send you technical notices, updates, security alerts, and promotional messages (you may opt out at any time).
  - purpose: Fraud prevention
    text: Detect, prevent, and address technical issues, security incidents, and fraudulent activity.
  - purpose: Legal compliance
    text: Comply with applicable laws, regulations, and legal processes, or respond to lawful requests from public authorities.
  retention:
  - period: null
    scope: Personal information
    text: We retain your personal information for as long as necessary to fulfill the purposes outlined in this Privacy Policy, unless a longer retention period is required or permitted by law.
  rights:
  - right: Access, correct, delete, restrict processing
    text: Under GDPR, you have the right to access, correct, delete, or restrict processing of your personal data.
  - right: Data portability and objection
    text: You may also request data portability and object to certain processing activities.
  - right: Know, deletion, opt out of sale
    text: Under CCPA, you have the right to know what personal information we collect, request deletion, and opt out of the sale of your information (though we do not sell personal information).
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: prohibited
    text: We do not sell your personal information to third parties.
  subprocessors:
    text: null
    url: null
  transfers:
  - mechanism: other
    text: We take appropriate safeguards to ensure your information remains protected in accordance with this Privacy Policy.
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: TinyFish
provenance_date: '2026-11-10'
provider_name: TinyFish
provider_slug: tinyfish
slug: tinyfish-privacy-policy
source_date: '2026-11-10'
source_filename: tinyfish-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://www.tinyfish.ai/privacy-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: TinyFish\naid: tinyfish\nurl: https://www.tinyfish.ai/privacy-policy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: identifying\n  text: Name, email address, company name, and account credentials when you create an account.\n- category: device\n  text: Device type, operating system, browser type, IP address, and unique device identifiers.\n- category: behavioral\n  text: Information about how you interact with our Services, including pages visited, features used, and time spent\n    on our platform.\n- category: financial\n  text: Billing address and payment\
  \ card details when you subscribe to our paid services.\npurposes:\n- purpose: Provide services\n  text: Operate, maintain, and improve our Services, including processing your requests and providing customer support.\n- purpose: Marketing communications\n  text: Send you technical notices, updates, security alerts, and promotional messages (you may opt out at any time).\n- purpose: Fraud prevention\n  text: Detect, prevent, and address technical issues, security incidents, and fraudulent activity.\n- purpose: Legal compliance\n  text: Comply with applicable laws, regulations, and legal processes, or respond to lawful requests from public\n    authorities.\nretention:\n- scope: Personal information\n  period: null\n  text: We retain your personal information for as long as necessary to fulfill the purposes outlined in this Privacy\n    Policy, unless a longer retention period is required or permitted by law.\nresidency: []\ntransfers:\n- mechanism: other\n  text: We take appropriate safeguards\
  \ to ensure your information remains protected in accordance with this Privacy\n    Policy.\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: Contact us\n  text: When we no longer need your information, we will securely delete or anonymize it.\nrights:\n- right: Access, correct, delete, restrict processing\n  text: Under GDPR, you have the right to access, correct, delete, or restrict processing of your personal data.\n- right: Data portability and objection\n  text: You may also request data portability and object to certain processing activities.\n- right: Know, deletion, opt out of sale\n  text: Under CCPA, you have the right to know what personal information we collect, request deletion, and opt out\n    of the sale of your information (though we do not sell personal information).\nsale_or_sharing:\n  stance: prohibited\n  text: We do not sell your personal information to third parties.\n"
source_yaml_url: https://artifacts.apis.io/tinyfish/privacy/tinyfish-privacy-policy.yml
stated_fields:
- data_categories
- purposes
- retention
- transfers
- deletion
- rights
- sale_or_sharing
summary_line: 15 quoted statements, read from TinyFish's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Browser Automation
- Web Scraping
- Search
- MCP
- Data Extraction
---
