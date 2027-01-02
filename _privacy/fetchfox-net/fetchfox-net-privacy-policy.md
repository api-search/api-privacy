---
api_specs:
- filename: fetchfox-net-account-api-openapi.yml
  format: yaml
  label: fetchfox-net Account API
  slug: fetchfox-net-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-account-api-openapi.yml
- filename: fetchfox-net-bulk-api-openapi.yml
  format: yaml
  label: fetchfox-net Bulk API
  slug: fetchfox-net-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-bulk-api-openapi.yml
- filename: fetchfox-net-facebook-api-openapi.yml
  format: yaml
  label: fetchfox-net Facebook API
  slug: fetchfox-net-facebook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-facebook-api-openapi.yml
- filename: fetchfox-net-instagram-api-openapi.yml
  format: yaml
  label: fetchfox-net Instagram API
  slug: fetchfox-net-instagram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-instagram-api-openapi.yml
- filename: fetchfox-net-status-api-openapi.yml
  format: yaml
  label: fetchfox-net Status API
  slug: fetchfox-net-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-status-api-openapi.yml
- filename: fetchfox-net-tiktok-api-openapi.yml
  format: yaml
  label: fetchfox-net Tiktok API
  slug: fetchfox-net-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-tiktok-api-openapi.yml
- filename: fetchfox-net-youtube-api-openapi.yml
  format: yaml
  label: fetchfox-net YouTube API
  slug: fetchfox-net-youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchfox-net/openapi/fetchfox-net-youtube-api-openapi.yml
claim_count: 20
description: ''
doc:
  data_categories:
  - category: identifying
    text: We store your email, profile name, project settings, authentication records and credit history to operate your account.
  - category: contact
    text: If you send an inquiry, your name, email, optional company, estimated usage and message reach our contact inbox so we can reply.
  - category: financial
    text: For purchases processed by Dodo Payments, we retain billing identifiers, subscription status and transaction details needed to manage service access.
  - category: device
    text: our Crisp support widget uses cookies to maintain a chat session and processes messages, contact details you provide, and browser and connection information.
  deletion:
    route: contact support
    text: Deletion revokes access, waits for in-flight work and removes identifying account data and request history, subject to necessary record retention.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: account, delivery, metering and legal obligations
    text: We use this information to authenticate you, deliver requested operations, meter credits, maintain reliability, prevent abuse, answer inquiries and meet applicable accounting or legal obligations.
  - purpose: waitlist launch updates
    text: If you join the paid-plan waitlist, we store your email, the offers and currency you selected, your signup source and consent date to send launch updates.
  - purpose: optional analytics measurement
    text: With your permission, Google Analytics measures public page visits, verified new signups, first successful requests and checkout outcomes.
  - purpose: optional advertising measurement
    text: A separate, optional Google Ads measurement choice allows advertising cookies, click identifiers and conversion data to associate outcomes with an ad.
  residency:
  - region: outside your country
    text: Provider processing may take place outside your country.
  retention:
  - period: 180 days
    scope: waitlist entries
    text: Waitlist entries expire 180 days after your latest signup unless you ask for removal sooner.
  - period: 90 days
    scope: request logs
    text: Request logs are normally removed after 90 days.
  - period: 30 days
    scope: campaign labels in browser
    text: Analytics consent also allows a limited set of our campaign labels to be retained in your browser for up to 30 days.
  - period: 180 days
    scope: consent preferences
    text: Consent preferences last up to 180 days.
  - period: until deletion
    scope: account information
    text: Account information remains until deletion is requested and processed.
  rights:
  - right: access, correction, suspension or deletion
    text: Contact support to request access, correction, suspension or deletion.
  - right: restrict or object to processing
    text: Depending on applicable law, you may also have rights to restrict or object to processing, withdraw consent or complain to a privacy regulator.
  - right: withdraw consent
    text: Ask support to remove your email or withdraw consent at any time.
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: prohibited
    text: We do not sell your account information.
  subprocessors:
    text: Our infrastructure includes AWS, MongoDB, Upstash and Resend.
    url: null
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: fetchfox-net
provenance_date: '2026-11-09'
provider_name: fetchfox-net
provider_slug: fetchfox-net
slug: fetchfox-net-privacy-policy
source_date: '2026-11-09'
source_filename: fetchfox-net-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://snipbob.com/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: fetchfox-net\naid: fetchfox-net\nurl: https://snipbob.com/privacy\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: identifying\n  text: We store your email, profile name, project settings, authentication records and credit history to operate\n    your account.\n- category: contact\n  text: If you send an inquiry, your name, email, optional company, estimated usage and message reach our contact\n    inbox so we can reply.\n- category: financial\n  text: For purchases processed by Dodo Payments, we retain billing identifiers, subscription status and transaction\n\
  \    details needed to manage service access.\n- category: device\n  text: our Crisp support widget uses cookies to maintain a chat session and processes messages, contact details\n    you provide, and browser and connection information.\npurposes:\n- purpose: account, delivery, metering and legal obligations\n  text: We use this information to authenticate you, deliver requested operations, meter credits, maintain reliability,\n    prevent abuse, answer inquiries and meet applicable accounting or legal obligations.\n- purpose: waitlist launch updates\n  text: If you join the paid-plan waitlist, we store your email, the offers and currency you selected, your signup\n    source and consent date to send launch updates.\n- purpose: optional analytics measurement\n  text: With your permission, Google Analytics measures public page visits, verified new signups, first successful\n    requests and checkout outcomes.\n- purpose: optional advertising measurement\n  text: A separate, optional Google\
  \ Ads measurement choice allows advertising cookies, click identifiers and conversion\n    data to associate outcomes with an ad.\nretention:\n- scope: waitlist entries\n  period: 180 days\n  text: Waitlist entries expire 180 days after your latest signup unless you ask for removal sooner.\n- scope: request logs\n  period: 90 days\n  text: Request logs are normally removed after 90 days.\n- scope: campaign labels in browser\n  period: 30 days\n  text: Analytics consent also allows a limited set of our campaign labels to be retained in your browser for up\n    to 30 days.\n- scope: consent preferences\n  period: 180 days\n  text: Consent preferences last up to 180 days.\n- scope: account information\n  period: until deletion\n  text: Account information remains until deletion is requested and processed.\nresidency:\n- region: outside your country\n  text: Provider processing may take place outside your country.\ntransfers: []\nsubprocessors:\n  url: null\n  text: Our infrastructure includes\
  \ AWS, MongoDB, Upstash and Resend.\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: contact support\n  text: Deletion revokes access, waits for in-flight work and removes identifying account data and request history,\n    subject to necessary record retention.\nrights:\n- right: access, correction, suspension or deletion\n  text: Contact support to request access, correction, suspension or deletion.\n- right: restrict or object to processing\n  text: Depending on applicable law, you may also have rights to restrict or object to processing, withdraw consent\n    or complain to a privacy regulator.\n- right: withdraw consent\n  text: Ask support to remove your email or withdraw consent at any time.\nsale_or_sharing:\n  stance: prohibited\n  text: We do not sell your account information.\n"
source_yaml_url: https://artifacts.apis.io/fetchfox-net/privacy/fetchfox-net-privacy-policy.yml
stated_fields:
- data_categories
- purposes
- retention
- residency
- subprocessors
- deletion
- rights
- sale_or_sharing
summary_line: 20 quoted statements, read from fetchfox-net's own page on 2026-11-09.
synthetic: false
tags:
- Social Data
- Media
- YouTube
- Instagram
- TikTok
---
