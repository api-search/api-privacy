---
api_specs:
- filename: toutiao-openapi-generated.yml
  format: yaml
  label: Toutiao API
  slug: toutiao-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toutiao/openapi/_ae-authored/toutiao-openapi-generated.yml
claim_count: 19
description: ''
doc:
  data_categories:
  - category: identifying
    text: 我们可能收集你的真实身份信息（真实姓名、证件号码、证件照片、电话号码、人脸信息及其他必要身份信息）以完成实名验证。
  - category: contact
    text: 手机号码是履行国家法律法规关于网络实名制要求的必要信息
  - category: location
    text: 地理位置信息：GPS传感器、WLAN接入点、蓝牙(Bluetooth)和基站等传感器信息获取到的精确地理位置信息、以及通过网络位置信息（例如基站、IP及WLAN）获取的大致地理位置信息。
  - category: behavioral
    text: 你操作、使用的行为信息：点击、关注、收藏、搜索、查询、浏览、下载、分享、交易
  - category: device
    text: 我们会收集你的设备的硬件型号、操作系统版本号、设备标识符
  - category: biometric
    text: 我们将通过人脸识别的方式验证你的身份。
  - category: communication
    text: 我们可能会保存你与我们的通信/通话记录及相关内容
  - category: demographic
    text: 你注册、登录账号后可以填写个人资料（个人简介、背景图、性别、生日、地区、学校、入学年份、职业）
  deletion:
    route: account cancellation in app, or request to provider
    text: 你可以向我们提出删除个人信息的请求
  dpa:
    available: null
    text: null
    url: null
  purposes:
  - purpose: content recommendation
    text: 今日头条可能会向你推荐更感兴趣的信息，为实现这一功能，我们可能会收集必要的日志信息。
  - purpose: operations and security
    text: 为了维护我们服务的正常运行并保护你或其他用户或公众的合法利益免受损失，我们会收集用于维护产品或服务安全稳定运行的必要信息。
  - purpose: advertising and promotion
    text: 为实现广告与推广以及相关分析服务，并优化与提升广告与推广的有效触达率
  residency:
  - region: 中华人民共和国境内
    text: 我们依照法律法规的规定，将在境内运营过程中收集和产生的你的个人信息存储于中华人民共和国境内。
  retention:
  - period: null
    scope: phone number
    text: 当你使用手机号码注册登录时，我们需要持续保留你的手机号码
  - period: null
    scope: posted content and related data
    text: 在你未撤回、删除或未注销账号期间，我们会保留相关信息用于向你提供持续的业务功能。
  rights:
  - right: access, copy, correct, delete, withdraw consent, cancel account, complain
    text: 我们非常重视你对个人信息的管理，并尽全力保护对你个人信息的查阅、复制、更正、补充、删除、撤回同意授权、注销账号、投诉举报的相关权利
  - right: export copy
    text: 你可以通过 “我的” -“设置”- “隐私设置”- “个人信息下载”，导出并下载今日头条收集的你的个人信息副本。
  - right: withdraw permission
    text: 你可以在设备本身的操作系统中，关闭GPS传感器、摄像头（相机）、麦克风、相册（存储）、日历、物理活动识别、通讯录权限，改变同意范围或撤回你的授权。
  role:
    text: null
    value: unstated
  sale_or_sharing:
    stance: unstated
    text: null
  subprocessors:
    text: 第三方信息共享清单
    url: null
layer: privacy_policy
layer_version: 0.1.0
layout: privacy
method: harvested
model: claude-haiku-5-5
name: Toutiao
provenance_date: '2026-11-10'
provider_name: Toutiao
provider_slug: toutiao
slug: toutiao-privacy-policy
source_date: '2026-11-10'
source_filename: toutiao-privacy-policy.yml
source_heading: Privacy Policy
source_page: https://www.toutiao.com/privacy_protection/?wid=1794304634803
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nprivacy_policy: 0.1.0\nprovider: Toutiao\naid: toutiao\nurl: https://www.toutiao.com/privacy_protection/?wid=1794304634803\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\nrole:\n  value: unstated\n  text: null\ndata_categories:\n- category: identifying\n  text: 我们可能收集你的真实身份信息（真实姓名、证件号码、证件照片、电话号码、人脸信息及其他必要身份信息）以完成实名验证。\n- category: contact\n  text: 手机号码是履行国家法律法规关于网络实名制要求的必要信息\n- category: location\n  text: 地理位置信息：GPS传感器、WLAN接入点、蓝牙(Bluetooth)和基站等传感器信息获取到的精确地理位置信息、以及通过网络位置信息（例如基站、IP及WLAN）获取的大致地理位置信息。\n- category: behavioral\n  text: 你操作、使用的行为信息：点击、关注、收藏、搜索、查询、浏览、下载、分享、交易\n- category: device\n  text: 我们会收集你的设备的硬件型号、操作系统版本号、设备标识符\n- category: biometric\n  text: 我们将通过人脸识别的方式验证你的身份。\n\
  - category: communication\n  text: 我们可能会保存你与我们的通信/通话记录及相关内容\n- category: demographic\n  text: 你注册、登录账号后可以填写个人资料（个人简介、背景图、性别、生日、地区、学校、入学年份、职业）\npurposes:\n- purpose: content recommendation\n  text: 今日头条可能会向你推荐更感兴趣的信息，为实现这一功能，我们可能会收集必要的日志信息。\n- purpose: operations and security\n  text: 为了维护我们服务的正常运行并保护你或其他用户或公众的合法利益免受损失，我们会收集用于维护产品或服务安全稳定运行的必要信息。\n- purpose: advertising and promotion\n  text: 为实现广告与推广以及相关分析服务，并优化与提升广告与推广的有效触达率\nretention:\n- scope: phone number\n  period: null\n  text: 当你使用手机号码注册登录时，我们需要持续保留你的手机号码\n- scope: posted content and related data\n  period: null\n  text: 在你未撤回、删除或未注销账号期间，我们会保留相关信息用于向你提供持续的业务功能。\nresidency:\n- region: 中华人民共和国境内\n  text: 我们依照法律法规的规定，将在境内运营过程中收集和产生的你的个人信息存储于中华人民共和国境内。\ntransfers: []\nsubprocessors:\n  url: null\n  text: 第三方信息共享清单\ndpa:\n  available: null\n  url: null\n  text: null\ndeletion:\n  route: account cancellation in app, or request to provider\n  text: 你可以向我们提出删除个人信息的请求\nrights:\n- right: access, copy, correct, delete, withdraw consent, cancel\
  \ account, complain\n  text: 我们非常重视你对个人信息的管理，并尽全力保护对你个人信息的查阅、复制、更正、补充、删除、撤回同意授权、注销账号、投诉举报的相关权利\n- right: export copy\n  text: 你可以通过 “我的” -“设置”- “隐私设置”- “个人信息下载”，导出并下载今日头条收集的你的个人信息副本。\n- right: withdraw permission\n  text: 你可以在设备本身的操作系统中，关闭GPS传感器、摄像头（相机）、麦克风、相册（存储）、日历、物理活动识别、通讯录权限，改变同意范围或撤回你的授权。\nsale_or_sharing:\n  stance: unstated\n  text: null\n"
source_yaml_url: https://artifacts.apis.io/toutiao/privacy/toutiao-privacy-policy.yml
stated_fields:
- data_categories
- purposes
- retention
- residency
- subprocessors
- deletion
- rights
summary_line: 19 quoted statements, read from Toutiao's own page on 2026-11-10.
synthetic: false
tags:
- Company
- News
- Content
- Media
- Social
- Recommendations
- Publishing
- ByteDance
- China
- OAuth
- Authentication
---
