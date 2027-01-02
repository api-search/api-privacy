---
api_specs:
- filename: star365-site-openapi-generated.yml
  format: yaml
  label: star365-site API
  slug: star365-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/star365-site/openapi/_ae-authored/star365-site-openapi-generated.yml
claim_count: 16
description: ''
doc:
  data_categories:
  - category: identifying
    text: 이메일 필수 회원 식별, 로그인, 결과 통지
  - category: contact
    text: 이름·전화번호 선택 주문·예약 등 이용자가 입력한 경우에만
  - category: communication
    text: 문의 내용
  - category: financial
    text: 주문·예약 내역, 포인트 내역
  - category: professional
    text: 이력서(이름·연락처·경력)
  deletion:
    route: logged-in deletion request or email to admin@starium.site; executed 7 days after request
    text: 요청 후 7일 이 지나면 실행합니다.
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: 회원 식별, 로그인, 결과 통지
    text: 이메일 필수 회원 식별, 로그인, 결과 통지
  - purpose: marketing (with consent)
    text: 선택 동의한 경우에만 발송
  - purpose: AI processing of requested outputs
    text: 이용자가 요청한 결과(첨삭·요약·번역·판정 등)를 만들기 위해 입력 내용을 외부 AI 제공자에게 보내 처리합니다
  retention:
  - period: null
    scope: login credentials
    text: 로그인 자격(이메일·비밀번호)은 익명화하여 남은 기록이 누구의 것인지 알 수 없게 만듭니다.
  - period: 5년
    scope: payment and points ledger
    text: 전자상거래법 §6 및 시행령 §6 — 대금결제·재화공급 기록 5년
  rights:
  - right: access and correction
    text: 열람·정정 요청도 같은 창구로 받습니다.
  - right: deletion request
    text: 로그인 후 파기 요청 안내 를 따르시거나, admin@starium.site 로 가입에 쓰신 이메일과 함께 보내 주십시오.
  - right: refuse overseas transfer
    text: 국외 이전을 원하지 않으시면 위 AI 기능을 쓰지 않으시면 되며, 이미 보낸 요청에 대한 문의나 거부 의사는 admin@starium.site 로 알려 주십시오.
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: unstated
    text: null
  subprocessors:
    text: OpenRouter AI 응답 생성 요청을 받아 모델별 추론 호스트에 전달·처리
    url: null
  transfers:
  - mechanism: other
    text: 제28조의8 제1항 제3호에 따라 이 방침에 공개함으로써 계약 이행에 필요한 국외 이전을 합니다
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: star365-site
provenance_date: '2026-11-10'
provider_name: star365-site
provider_slug: star365-site
slug: star365-site-privacy-policy
source_date: '2026-11-10'
source_filename: star365-site-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://star365.site/privacy
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: star365-site\naid: star365-site\nurl: https://star365.site/privacy\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: identifying\n  text: 이메일 필수 회원 식별, 로그인, 결과 통지\n- category: contact\n  text: 이름·전화번호 선택 주문·예약 등 이용자가 입력한 경우에만\n- category: communication\n  text: 문의 내용\n- category: financial\n  text: 주문·예약 내역, 포인트 내역\n- category: professional\n  text: 이력서(이름·연락처·경력)\npurposes:\n- purpose: 회원 식별, 로그인, 결과 통지\n  text: 이메일 필수 회원 식별, 로그인, 결과 통지\n- purpose: marketing (with consent)\n  text: 선택 동의한 경우에만 발송\n- purpose: AI processing of requested outputs\n  text: 이용자가 요청한\
  \ 결과(첨삭·요약·번역·판정 등)를 만들기 위해 입력 내용을 외부 AI 제공자에게 보내 처리합니다\nretention:\n- scope: login credentials\n  period: null\n  text: 로그인 자격(이메일·비밀번호)은 익명화하여 남은 기록이 누구의 것인지 알 수 없게 만듭니다.\n- scope: payment and points ledger\n  period: 5년\n  text: 전자상거래법 §6 및 시행령 §6 — 대금결제·재화공급 기록 5년\nresidency: []\ntransfers:\n- mechanism: other\n  text: 제28조의8 제1항 제3호에 따라 이 방침에 공개함으로써 계약 이행에 필요한 국외 이전을 합니다\nsubprocessors:\n  url: null\n  text: OpenRouter AI 응답 생성 요청을 받아 모델별 추론 호스트에 전달·처리\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: logged-in deletion request or email to admin@starium.site; executed 7 days after request\n  text: 요청 후 7일 이 지나면 실행합니다.\nrights:\n- right: access and correction\n  text: 열람·정정 요청도 같은 창구로 받습니다.\n- right: deletion request\n  text: 로그인 후 파기 요청 안내 를 따르시거나, admin@starium.site 로 가입에 쓰신 이메일과 함께 보내 주십시오.\n- right: refuse overseas transfer\n  text: 국외 이전을 원하지 않으시면 위 AI 기능을 쓰지 않으시면 되며, 이미 보낸 요청에 대한 문의나 거부 의사는 admin@starium.site 로 알려 주십시오.\nsale_or_sharing:\n  stance: unstated\n\
  \  text: null\n"
source_yaml_url: https://artifacts.apis.io/star365-site/privacy/star365-site-privacy-policy.yml
stated_fields:
- data_categories
- purposes
- retention
- transfers
- subprocessors
- deletion
- rights
summary_line: 16 quoted statements, read from star365-site's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Data
- Artificial Intelligence
- Finance
- Healthcare
---
