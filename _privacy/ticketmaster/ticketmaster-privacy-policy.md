---
api_specs:
- filename: ticketmaster-availability-api-openapi.yml
  format: yaml
  label: Ticketmaster Availability API
  slug: ticketmaster-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-availability-api-openapi.yml
- filename: ticketmaster-offerings-api-openapi.yml
  format: yaml
  label: Ticketmaster Offerings API
  slug: ticketmaster-offerings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-offerings-api-openapi.yml
- filename: ticketmaster-attractions-api-openapi.yml
  format: yaml
  label: Ticketmaster Attractions API
  slug: ticketmaster-attractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-attractions-api-openapi.yml
- filename: ticketmaster-classifications-api-openapi.yml
  format: yaml
  label: Ticketmaster Classifications API
  slug: ticketmaster-classifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-classifications-api-openapi.yml
- filename: ticketmaster-events-api-openapi.yml
  format: yaml
  label: Ticketmaster Events API
  slug: ticketmaster-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-events-api-openapi.yml
- filename: ticketmaster-suggestions-api-openapi.yml
  format: yaml
  label: Ticketmaster Suggestions API
  slug: ticketmaster-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-suggestions-api-openapi.yml
- filename: ticketmaster-venues-api-openapi.yml
  format: yaml
  label: Ticketmaster Venues API
  slug: ticketmaster-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-venues-api-openapi.yml
- filename: live-nation-entertainment-attractions-api-openapi.yml
  format: yaml
  label: Ticketmaster Discovery Attractions API
  slug: live-nation-entertainment-attractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/live-nation-entertainment-attractions-api-openapi.yml
- filename: live-nation-entertainment-classifications-api-openapi.yml
  format: yaml
  label: Ticketmaster Discovery Classifications API
  slug: live-nation-entertainment-classifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/live-nation-entertainment-classifications-api-openapi.yml
- filename: live-nation-entertainment-events-api-openapi.yml
  format: yaml
  label: Ticketmaster Discovery Events API
  slug: live-nation-entertainment-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/live-nation-entertainment-events-api-openapi.yml
- filename: live-nation-entertainment-venues-api-openapi.yml
  format: yaml
  label: Ticketmaster Discovery Venues API
  slug: live-nation-entertainment-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/live-nation-entertainment-venues-api-openapi.yml
claim_count: 21
description: ''
doc:
  data_categories:
  - category: contact
    text: such as your name, street address, zip or postcode, email, phone number and credit card
  - category: behavioral
    text: what you did and didn't use our site/app for, or the site you visit when you leave us
  - category: location
    text: we use tracking tools like browser cookies and web beacons and technology like GPS and WiFi to collect information about you
  - category: biometric
    text: we may collect and use sensitive personal information, including biometric information, where it is necessary to provide you with the services you request
  - category: health
    text: Where required, we will collect information from ticket purchasers and attendees for compliance purposes related to infectious disease
  - category: device
    text: the browser and device you're using, your IP address, your location
  deletion:
    route: Request deletion via webform or contact us
    text: To exercise any of the above rights please contact us using our Webform
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: Marketing
    text: To contact you with information or offers regarding upcoming events, products or services via email, push and web notifications, SMS, messaging services or social media platforms.
  - purpose: Fraud prevention
    text: To prevent or detect unlawful behavior, to protect or enforce our legal rights or as otherwise permitted by law.
  - purpose: Personalization
    text: To make sure our messages and website are relevant to you (depending on your market).
  retention:
  - period: 90 days
    scope: Account information after deletion request or inactivity
    text: your account and associated information will be deleted within a maximum of 90 days depending on the timeframes required by your local laws
  - period: null
    scope: Purchase information for accounting and tax
    text: we retain certain purchase information for accounting and tax purposes even after you have deleted your account
  rights:
  - right: Erasure
    text: The right to request that your information be deleted, otherwise known as erasure or restricted from further use.
  - right: Access
    text: The right to request a copy of the information we hold about you, also known as right of access.
  - right: Correction
    text: The right to correct, amend or update information you have given us
  - right: Contest automated decision
    text: The right to contest any automated decision we make about you.
  - right: Opt out of sale
    text: You have the right to opt-out of the sale of your personal information.
  - right: Marketing opt-out
    text: You can change your marketing preferences at any time
  role:
    text: The data controller that processes your information depends on which market you have an account or subscription with. The Ticketmaster family of companies also provides support services on behalf of one another and therefore acts as processors on behalf of the data controller
    value: both
  sale_or_sharing:
    stance: unstated
    text: null
  subprocessors:
    text: we have listed our main global providers below
    url: null
  transfers:
  - mechanism: SCC
    text: We will use contractual clauses, such as the Standard Contractual Clauses approved by the European Commission and other Regulatory Bodies where applicable.
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Ticketmaster
provenance_date: '2026-11-10'
provider_name: Ticketmaster
provider_slug: ticketmaster
slug: ticketmaster-privacy-policy
source_date: '2026-11-10'
source_filename: ticketmaster-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://privacy.ticketmaster.com/privacy-policy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Ticketmaster\naid: ticketmaster\nurl: https://privacy.ticketmaster.com/privacy-policy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: both\n  text: The data controller that processes your information depends on which market you have an account or subscription\n    with. The Ticketmaster family of companies also provides support services on behalf of one another and therefore\n    acts as processors on behalf of the data controller\ndata_categories:\n- category: contact\n  text: such as your name, street address, zip or postcode, email, phone number and credit card\n- category: behavioral\n  text: what you did\
  \ and didn't use our site/app for, or the site you visit when you leave us\n- category: location\n  text: we use tracking tools like browser cookies and web beacons and technology like GPS and WiFi to collect information\n    about you\n- category: biometric\n  text: we may collect and use sensitive personal information, including biometric information, where it is necessary\n    to provide you with the services you request\n- category: health\n  text: Where required, we will collect information from ticket purchasers and attendees for compliance purposes\n    related to infectious disease\n- category: device\n  text: the browser and device you're using, your IP address, your location\npurposes:\n- purpose: Marketing\n  text: To contact you with information or offers regarding upcoming events, products or services via email, push\n    and web notifications, SMS, messaging services or social media platforms.\n- purpose: Fraud prevention\n  text: To prevent or detect unlawful behavior, to\
  \ protect or enforce our legal rights or as otherwise permitted\n    by law.\n- purpose: Personalization\n  text: To make sure our messages and website are relevant to you (depending on your market).\nretention:\n- scope: Account information after deletion request or inactivity\n  period: 90 days\n  text: your account and associated information will be deleted within a maximum of 90 days depending on the timeframes\n    required by your local laws\n- scope: Purchase information for accounting and tax\n  period: null\n  text: we retain certain purchase information for accounting and tax purposes even after you have deleted your\n    account\nresidency: []\ntransfers:\n- mechanism: SCC\n  text: We will use contractual clauses, such as the Standard Contractual Clauses approved by the European Commission\n    and other Regulatory Bodies where applicable.\nsubprocessors:\n  url: null\n  text: we have listed our main global providers below\ndpa:\n  available: null\n  url: null\n  text: null\n\
  deletion:\n  route: Request deletion via webform or contact us\n  text: To exercise any of the above rights please contact us using our Webform\nrights:\n- right: Erasure\n  text: The right to request that your information be deleted, otherwise known as erasure or restricted from further\n    use.\n- right: Access\n  text: The right to request a copy of the information we hold about you, also known as right of access.\n- right: Correction\n  text: The right to correct, amend or update information you have given us\n- right: Contest automated decision\n  text: The right to contest any automated decision we make about you.\n- right: Opt out of sale\n  text: You have the right to opt-out of the sale of your personal information.\n- right: Marketing opt-out\n  text: You can change your marketing preferences at any time\nsale_or_sharing:\n  stance: unstated\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/ticketmaster/privacy/ticketmaster-privacy-policy.yml
stated_fields:
- role
- data_categories
- purposes
- retention
- transfers
- subprocessors
- deletion
- rights
summary_line: 21 quoted statements, read from Ticketmaster's own page on 2026-11-10.
synthetic: false
tags:
- Commerce
- Concerts
- Entertainment
- Event
- Sports
- Ticketing
- Venues
---
