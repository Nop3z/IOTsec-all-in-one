---
title: "NFCGate：用两台安卓手机做 NFC 中继、篡改与 UID 克隆（EH2017）"
source: "Easterhegg 2017"
url: https://media.ccc.de/v/EH2017-8502-nfcgate_-_nfc_security_analysis_with_smartphones
published: 2017-04-14
fetched: 2026-12-01T02:02:39.410Z
category: "RFID"
score: 0
keywords: []
sha256: f97934e4214d631dfca219f40531e3c4417ae3dcfbcdb781fe22efb557b948c2
bytes: 604
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-01T10:02:39.843568+08:00
---

# NFCGate：用两台安卓手机做 NFC 中继、篡改与 UID 克隆（EH2017）

> 来源：Easterhegg 2017 · 2017-04-14 · [原文](https://media.ccc.de/v/EH2017-8502-nfcgate_-_nfc_security_analysis_with_smartphones)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝NFC 的“唯一 UID”信任假设：UID 可被克隆，许多系统却把它当作身份凭据。
- **价值**：把 NFC 研究工具成本降到“两台手机”，而且是极其实用的门禁/票务测试方法。
- **难度**：低-中 —— 装上 App 即可实践，深入需懂 NFC 协议。

NFC 安全分析过去需要专用硬件才能中继和修改流量；研究团队做了一个 App，用两台安卓手机完成同样的事：中继、篡改 NFC 流量，还能克隆标签“唯一” UID——仅这一项就能骗过大量 NFC 系统。
