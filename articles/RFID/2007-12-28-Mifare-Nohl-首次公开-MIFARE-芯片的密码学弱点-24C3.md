---
title: "Mifare：Nohl 首次公开 MIFARE 芯片的密码学弱点（24C3）"
source: "24C3"
url: https://media.ccc.de/v/24c3-2378-en-mifare_security
published: 2007-12-28
fetched: 2026-12-12T02:02:32.702Z
category: "RFID"
score: 0
keywords: []
sha256: de273c3eddce2fbdb287795e8a16e8a80e52745b4f26cb7b9f2d31b89007c72c
bytes: 829
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-12T10:02:33.134355+08:00
---

# Mifare：Nohl 首次公开 MIFARE 芯片的密码学弱点（24C3）

> 来源：24C3 · 2007-12-28 · [原文](https://media.ccc.de/v/24c3-2378-en-mifare_security)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝“安全靠保密”的专有密码：硬件分析一旦成功，整个体系的安全性就崩塌。
- **价值**：RFID 安全史上最重要的一次演讲，直接导致 MIFARE Classic 全球性失效；与 USENIX 2008 论文互为补充。
- **难度**：极高 —— 需要芯片剥离与硬件分析。

MIFARE 是部署最广的安全 RFID 芯片品牌，但其安全性依赖专有且保密的密码学原语。研究者分析 MIFARE 标签的硬件，在密码的多个环节发现弱点——这是后来 Crypto-1 被完整攻破的起点。
