---
title: "Building a safe NFC ticketing system：NFC 票务的安全设计与常见错误实现（30C3）"
source: "30C3"
url: https://media.ccc.de/v/30C3_-_5479_-_en_-_saal_6_-_201312291215_-_building_a_safe_nfc_ticketing_system_-_bughardy_-_eagle1753
published: 2013-12-29
fetched: 2026-12-04T02:01:04.547Z
category: "RFID"
score: 0
keywords: []
sha256: efe3d52dec5ac7460dd9aaed191b2e3f81756183391484428959f4528b3d2c63
bytes: 589
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-04T10:01:05.002645+08:00
---

# Building a safe NFC ticketing system：NFC 票务的安全设计与常见错误实现（30C3）

> 来源：30C3 · 2013-12-29 · [原文](https://media.ccc.de/v/30C3_-_5479_-_en_-_saal_6_-_201312291215_-_building_a_safe_nfc_ticketing_system_-_bughardy_-_eagle1753)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：票务的核心矛盾是“离线可用 + 防复制”：只用 UID 或静态扇区数据必然可克隆，必须引入动态认证与后端校验。
- **价值**：少见地从设计者角度讲 NFC 票务该怎么做，与攻击案例对照阅读能快速看出哪些系统天生可破。
- **难度**：中高 —— 需要 NFC 协议与密码学基础。

NFC 在票务场景应用广泛，但多数公司采用了糟糕的实现方式。演讲给出一个完整的 NFC 票务安全方案，逐一分析安全挑战并说明最佳实践与实现取舍。
