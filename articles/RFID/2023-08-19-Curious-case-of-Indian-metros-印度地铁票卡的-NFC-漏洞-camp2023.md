---
title: "Curious case of Indian metros：印度地铁票卡的 NFC 漏洞（camp2023）"
source: "camp2023"
url: https://media.ccc.de/v/camp2023-57308-curious_case_of_indian_metros
published: 2023-08-19
fetched: 2026-12-12T02:02:32.702Z
category: "RFID"
score: 0
keywords: []
sha256: 2802db3ff989d5a77b91fa5eb57852ebd8b51782c8b6dc6920d7853413d797db
bytes: 919
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-12T10:02:33.134355+08:00
---

# Curious case of Indian metros：印度地铁票卡的 NFC 漏洞（camp2023）

> 来源：camp2023 · 2023-08-19 · [原文](https://media.ccc.de/v/camp2023-57308-curious_case_of_indian_metros)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝票卡与闸机之间的离线信任：余额、有效期与闸机校验逻辑都在卡/读卡器侧，缺少服务端一致性校验。
- **价值**：公共交通票务是 RFID 最大的落地场景之一，这类“系统级缺陷”比单卡破解更有价值。
- **难度**：高 —— 需要 DESFire/Classic 协议与票务流程分析。

印度主要城市的轨道交通系统长期使用 NFC 票卡（以 MIFARE DESFire EV1 与 Classic 为主）。演讲分析现有票务系统的缺陷，并讨论如何“免费乘车”——重点在 NFC 卡与闸机交互的设计问题，而不是 NFC 入门。
