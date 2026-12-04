---
title: "Attacking NFC mobile phones：早期 NFC 手机服务的安全评估（25C3）"
source: "25C3"
url: https://media.ccc.de/v/25c3-2639-en-attacking_nfc_mobile_phones
published: 2008-12-29
fetched: 2026-12-04T02:01:04.547Z
category: "RFID"
score: 0
keywords: []
sha256: 816b00184f2a11e24f55d0bc74599e849065af47b89b491e6cd3df2fd2cc8e6b
bytes: 557
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-04T10:01:05.002645+08:00
---

# Attacking NFC mobile phones：早期 NFC 手机服务的安全评估（25C3）

> 来源：25C3 · 2008-12-29 · [原文](https://media.ccc.de/v/25c3-2639-en-attacking_nfc_mobile_phones)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝手机上的 NFC 栈 + 外部标签：恶意标签可触发手机解析器，手机模拟卡则可能被读卡器滥用。
- **价值**：今天手机钱包/门禁模拟普及，这篇早期评估的很多问题仍然成立，适合作为移动 NFC 安全的背景阅读。
- **难度**：中 —— 需要 NFC 基础与移动系统知识。

NFC 服务与 NFC 手机刚开始普及时，演讲者系统检查这些服务与手机本身的安全性：包括标签读写、应用选择与手机侧实现的风险。
