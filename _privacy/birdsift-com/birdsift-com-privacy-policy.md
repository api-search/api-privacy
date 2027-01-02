---
api_specs:
- filename: birdsift-com-auth-api-openapi.yml
  format: yaml
  label: BirdSift Auth API
  slug: birdsift-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birdsift-com/openapi/birdsift-com-auth-api-openapi.yml
- filename: birdsift-com-credits-api-openapi.yml
  format: yaml
  label: BirdSift Credits API
  slug: birdsift-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birdsift-com/openapi/birdsift-com-credits-api-openapi.yml
- filename: birdsift-com-docs-api-openapi.yml
  format: yaml
  label: BirdSift Docs API
  slug: birdsift-com-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birdsift-com/openapi/birdsift-com-docs-api-openapi.yml
- filename: birdsift-com-leads-api-openapi.yml
  format: yaml
  label: BirdSift Leads API
  slug: birdsift-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birdsift-com/openapi/birdsift-com-leads-api-openapi.yml
- filename: birdsift-com-mcp-api-openapi.yml
  format: yaml
  label: BirdSift MCP API
  slug: birdsift-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birdsift-com/openapi/birdsift-com-mcp-api-openapi.yml
- filename: birdsift-com-searches-api-openapi.yml
  format: yaml
  label: BirdSift Searches API
  slug: birdsift-com-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birdsift-com/openapi/birdsift-com-searches-api-openapi.yml
claim_count: 8
description: ''
doc:
  data_categories:
  - category: identifying
    text: we process account information (such as your email address) and workspace data needed to run searches, save leads, and bill credits
  - category: behavioral
    text: birdsift.com may use standard web analytics to understand traffic and improve the site
  - category: location
    text: optional map coordinates for category-only searches
  deletion:
    route: null
    text: null
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: run searches and save leads
    text: workspace data needed to run searches, save leads, and bill credits
  - purpose: find and verify business listings
    text: Search queries you submit are processed to find and verify business listings via third-party services such as Google Places.
  - purpose: improve website
    text: to understand traffic and improve the site
  retention:
  - period: until you delete it or close your account
    scope: workspace data
    text: We retain data you explicitly save in your workspace until you delete it or close your account.
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: prohibited
    text: We do not sell personal information.
  subprocessors:
    text: null
    url: null
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: BirdSift
provenance_date: '2026-11-09'
provider_name: BirdSift
provider_slug: birdsift-com
slug: birdsift-com-privacy-policy
source_date: '2026-11-09'
source_filename: birdsift-com-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://www.birdsift.com/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: BirdSift\naid: birdsift-com\nurl: https://www.birdsift.com/privacy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: identifying\n  text: we process account information (such as your email address) and workspace data needed to run searches, save\n    leads, and bill credits\n- category: behavioral\n  text: birdsift.com may use standard web analytics to understand traffic and improve the site\n- category: location\n  text: optional map coordinates for category-only searches\npurposes:\n- purpose: run searches and save leads\n  text: workspace data needed to run\
  \ searches, save leads, and bill credits\n- purpose: find and verify business listings\n  text: Search queries you submit are processed to find and verify business listings via third-party services such\n    as Google Places.\n- purpose: improve website\n  text: to understand traffic and improve the site\nretention:\n- scope: workspace data\n  period: until you delete it or close your account\n  text: We retain data you explicitly save in your workspace until you delete it or close your account.\nresidency: []\ntransfers: []\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: null\n  text: null\nrights: []\nsale_or_sharing:\n  stance: prohibited\n  text: We do not sell personal information.\n"
source_yaml_url: https://artifacts.apis.io/birdsift-com/privacy/birdsift-com-privacy-policy.yml
stated_fields:
- data_categories
- purposes
- retention
- sale_or_sharing
summary_line: 8 quoted statements, read from BirdSift's own page on 2026-11-09.
synthetic: false
tags:
- Lead Generation
- Web Design
- Software-as-a-Service
- Marketing
---
