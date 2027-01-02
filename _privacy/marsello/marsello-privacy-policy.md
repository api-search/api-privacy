---
api_specs:
- filename: marsello-account-api-openapi.yml
  format: yaml
  label: Marsello Account API
  slug: marsello-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-account-api-openapi.yml
- filename: marsello-activities-api-openapi.yml
  format: yaml
  label: Marsello Activities API
  slug: marsello-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-activities-api-openapi.yml
- filename: marsello-apps-api-openapi.yml
  format: yaml
  label: Marsello Apps API
  slug: marsello-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-apps-api-openapi.yml
- filename: marsello-checkins-api-openapi.yml
  format: yaml
  label: Marsello Check Ins API
  slug: marsello-checkins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-checkins-api-openapi.yml
- filename: marsello-customerdisplayactivecustomer-api-openapi.yml
  format: yaml
  label: Marsello Customer Display Active Customer API
  slug: marsello-customerdisplayactivecustomer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-customerdisplayactivecustomer-api-openapi.yml
- filename: marsello-customerdisplaysettings-api-openapi.yml
  format: yaml
  label: Marsello Customer Display Settings API
  slug: marsello-customerdisplaysettings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-customerdisplaysettings-api-openapi.yml
- filename: marsello-customers-api-openapi.yml
  format: yaml
  label: Marsello Customers API
  slug: marsello-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-customers-api-openapi.yml
- filename: marsello-devices-api-openapi.yml
  format: yaml
  label: Marsello Devices API
  slug: marsello-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-devices-api-openapi.yml
- filename: marsello-orderdumps-api-openapi.yml
  format: yaml
  label: Marsello Order Dumps API
  slug: marsello-orderdumps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-orderdumps-api-openapi.yml
- filename: marsello-orders-api-openapi.yml
  format: yaml
  label: Marsello Orders API
  slug: marsello-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-orders-api-openapi.yml
- filename: marsello-rewards-api-openapi.yml
  format: yaml
  label: Marsello Rewards API
  slug: marsello-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-rewards-api-openapi.yml
- filename: marsello-stores-api-openapi.yml
  format: yaml
  label: Marsello Stores API
  slug: marsello-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marsello/openapi/marsello-stores-api-openapi.yml
claim_count: 17
description: ''
doc:
  data_categories:
  - category: identifying
    text: your name, email address, date of birth, gender, address, phone number, IP address, and Point-of-Sale (PoS) transactional information
  - category: location
    text: location; the products and/or services purchased by you
  - category: behavioral
    text: the products and/or services purchased by you; the value of your purchase; time and date of purchase; rewards or discounts applied/redeemed
  - category: device
    text: technical information including browser software, device, IP address, referral links (UTM), language, and operating system
  - category: demographic
    text: your name, email address, age and gender
  deletion:
    route: close account or contact merchant
    text: You can ask us to delete information we hold about you and stop collecting and using your personal information by closing your account with us.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: provide Services to merchants
    text: provide you with Services
  - purpose: inform merchants about consumer service usage
    text: to inform the merchant about the types of services that you, and other consumers like you, are likely to use
  - purpose: improve services and business processes
    text: to enhance and further develop our service offering
  - purpose: website referral tracking
    text: Optimize marketing efforts by tracking website referrals.
  residency:
  - region: United States
    text: Personal information is held within the AWS Server Cloud, in the United States
  retention:
  - period: up to 30 days
    scope: merchant data after account closure
    text: we will only hold your personal information for up to 30 days after your account is closed
  - period: null
    scope: consumer data
    text: it is up to your merchant to determine how long we will retain your personal information on our systems
  rights:
  - right: access and correction (merchants)
    text: You have the right under the Privacy Act 2020 to understand what personal information we hold about you and to access and/or request the correction of your personal information held by us.
  - right: access and correction (consumers via merchant)
    text: If you would like to access and/or correct your personal information then please contact your merchant directly.
  - right: opt out of marketing
    text: You can ask us not to use your personal information for communications, marketing and promotional purposes at any time
  role:
    text: Marsello is a provider of rewards and recognition services to merchants. We provide merchants with the ability to collect personal information about consumers
    value: both
  sale_or_sharing:
    stance: unstated
    text: null
  subprocessors:
    text: null
    url: null
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Marsello
provenance_date: '2026-11-10'
provider_name: Marsello
provider_slug: marsello
slug: marsello-privacy-policy
source_date: '2026-11-10'
source_filename: marsello-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://www.marsello.com/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Marsello\naid: marsello\nurl: https://www.marsello.com/privacy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: both\n  text: Marsello is a provider of rewards and recognition services to merchants. We provide merchants with the ability\n    to collect personal information about consumers\ndata_categories:\n- category: identifying\n  text: your name, email address, date of birth, gender, address, phone number, IP address, and Point-of-Sale (PoS)\n    transactional information\n- category: location\n  text: location; the products and/or services purchased by you\n- category: behavioral\n  text: the products and/or\
  \ services purchased by you; the value of your purchase; time and date of purchase; rewards\n    or discounts applied/redeemed\n- category: device\n  text: technical information including browser software, device, IP address, referral links (UTM), language, and\n    operating system\n- category: demographic\n  text: your name, email address, age and gender\npurposes:\n- purpose: provide Services to merchants\n  text: provide you with Services\n- purpose: inform merchants about consumer service usage\n  text: to inform the merchant about the types of services that you, and other consumers like you, are likely to\n    use\n- purpose: improve services and business processes\n  text: to enhance and further develop our service offering\n- purpose: website referral tracking\n  text: Optimize marketing efforts by tracking website referrals.\nretention:\n- scope: merchant data after account closure\n  period: up to 30 days\n  text: we will only hold your personal information for up to 30 days\
  \ after your account is closed\n- scope: consumer data\n  period: null\n  text: it is up to your merchant to determine how long we will retain your personal information on our systems\nresidency:\n- region: United States\n  text: Personal information is held within the AWS Server Cloud, in the United States\ntransfers: []\nsubprocessors:\n  url: null\n  text: null\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: close account or contact merchant\n  text: You can ask us to delete information we hold about you and stop collecting and using your personal information\n    by closing your account with us.\nrights:\n- right: access and correction (merchants)\n  text: You have the right under the Privacy Act 2020 to understand what personal information we hold about you\n    and to access and/or request the correction of your personal information held by us.\n- right: access and correction (consumers via merchant)\n  text: If you would like to access and/or correct your\
  \ personal information then please contact your merchant directly.\n- right: opt out of marketing\n  text: You can ask us not to use your personal information for communications, marketing and promotional purposes\n    at any time\nsale_or_sharing:\n  stance: unstated\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/marsello/privacy/marsello-privacy-policy.yml
stated_fields:
- role
- data_categories
- purposes
- retention
- residency
- deletion
- rights
summary_line: 17 quoted statements, read from Marsello's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Loyalty
- Marketing
- Retail
- Hospitality
---
