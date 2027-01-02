---
api_specs:
- filename: a-to-mind-com-discovery-api-openapi.yml
  format: yaml
  label: A-to-Mind Discovery API
  slug: a-to-mind-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-to-mind-com/openapi/a-to-mind-com-discovery-api-openapi.yml
- filename: a-to-mind-com-mcp-api-openapi.yml
  format: yaml
  label: A-to-Mind MCP API
  slug: a-to-mind-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-to-mind-com/openapi/a-to-mind-com-mcp-api-openapi.yml
- filename: a-to-mind-com-review-api-openapi.yml
  format: yaml
  label: A-to-Mind Review API
  slug: a-to-mind-com-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-to-mind-com/openapi/a-to-mind-com-review-api-openapi.yml
- filename: a-to-mind-com-sports-api-openapi.yml
  format: yaml
  label: A-to-Mind Sports API
  slug: a-to-mind-com-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-to-mind-com/openapi/a-to-mind-com-sports-api-openapi.yml
claim_count: 15
description: ''
doc:
  data_categories:
  - category: identifying
    text: We store the passkey's public key and a random account id.
  - category: contact
    text: It includes the buyer's email address and whatever else Gumroad puts in its sale notices.
  - category: location
    text: Coordinates are rounded to about 11 km and are not stored on our server.
  - category: communication
    text: If you report a problem through the support desk, we keep your report and our answer.
  - category: behavioral
    text: Opening a lab experiment adds one to that experiment's count for the day.
  - category: device
    text: Your IP address is used only to limit how fast requests can be made.
  deletion:
    route: account deletion in app, or email request
    text: 'Everything else (support reports, sale records, notes and watches kept after you leave, or an ask you typed): email [email protected] and we will delete what we can find for you.'
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: improve answers to unanswered asks
    text: so Verse can learn to answer it next time.
  - purpose: answer weather and similar questions
    text: For weather and similar answers, Verse uses a place you chose
  - purpose: sync stage across devices
    text: your stage and its look are stored with your account so they appear on your other devices.
  - purpose: record purchases
    text: Gumroad sends us a record of each sale, which we keep to know what you bought.
  retention:
  - period: 7 days
    scope: AI answers cache
    text: the ask and answer may be cached for 7 days
  - period: two minutes
    scope: IP address rate limiting
    text: It is hashed and held for at most two minutes, and never written to our database.
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: prohibited
    text: We do not sell your data and we do not share it for advertising.
  subprocessors:
    text: Verse sends data to Cloudflare hosts the site, its database and the AI models Verse uses.
    url: null
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: A-to-Mind
provenance_date: '2026-11-09'
provider_name: A-to-Mind
provider_slug: a-to-mind-com
slug: a-to-mind-com-privacy-policy
source_date: '2026-11-09'
source_filename: a-to-mind-com-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://a-to-mind.com/privacy/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: A-to-Mind\naid: a-to-mind-com\nurl: https://a-to-mind.com/privacy/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: identifying\n  text: We store the passkey's public key and a random account id.\n- category: contact\n  text: It includes the buyer's email address and whatever else Gumroad puts in its sale notices.\n- category: location\n  text: Coordinates are rounded to about 11 km and are not stored on our server.\n- category: communication\n  text: If you report a problem through the support desk, we keep your report and our answer.\n- category: behavioral\n\
  \  text: Opening a lab experiment adds one to that experiment's count for the day.\n- category: device\n  text: Your IP address is used only to limit how fast requests can be made.\npurposes:\n- purpose: improve answers to unanswered asks\n  text: so Verse can learn to answer it next time.\n- purpose: answer weather and similar questions\n  text: For weather and similar answers, Verse uses a place you chose\n- purpose: sync stage across devices\n  text: your stage and its look are stored with your account so they appear on your other devices.\n- purpose: record purchases\n  text: Gumroad sends us a record of each sale, which we keep to know what you bought.\nretention:\n- scope: AI answers cache\n  period: 7 days\n  text: the ask and answer may be cached for 7 days\n- scope: IP address rate limiting\n  period: two minutes\n  text: It is hashed and held for at most two minutes, and never written to our database.\nresidency: []\ntransfers: []\nsubprocessors:\n  url: null\n  text: Verse sends\
  \ data to Cloudflare hosts the site, its database and the AI models Verse uses.\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: account deletion in app, or email request\n  text: 'Everything else (support reports, sale records, notes and watches kept after you leave, or an ask you typed):\n    email [email protected] and we will delete what we can find for you.'\nrights: []\nsale_or_sharing:\n  stance: prohibited\n  text: We do not sell your data and we do not share it for advertising.\n"
source_yaml_url: https://artifacts.apis.io/a-to-mind-com/privacy/a-to-mind-com-privacy-policy.yml
stated_fields:
- data_categories
- purposes
- retention
- subprocessors
- deletion
- sale_or_sharing
summary_line: 15 quoted statements, read from A-to-Mind's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Productivity
- Personal Assistant
- Knowledge Base
- Automation
---
