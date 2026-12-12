---
title: "RFID/NFC-Grundlagen：从渗透测试者视角看 RFID/NFC 选型（gpn18）"
source: "GPN 2018"
url: https://media.ccc.de/v/gpn18-79-rfid-nfc-grundlagen-a-pentesters-perspective
published: 2018-05-10
fetched: 2026-12-12T02:02:32.702Z
category: "RFID"
score: 0
keywords: []
sha256: 62264c555df725fa7051e5b8875a5c9147594ce4bc8ac14240efa3d6701ba31a
bytes: 806
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-12T10:02:33.134355+08:00
---

# RFID/NFC-Grundlagen：从渗透测试者视角看 RFID/NFC 选型（gpn18）

> 来源：GPN 2018 · 2018-05-10 · [原文](https://media.ccc.de/v/gpn18-79-rfid-nfc-grundlagen-a-pentesters-perspective)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面选择＝先分清频段与卡型：低频（125kHz）多无认证，高频（13.56MHz）分 Classic/DESFire/CPU 卡，安全性差异巨大。
- **价值**：做门禁评估前的“选型指南”，能避免在错误的目标上浪费时间。
- **难度**：低-中 —— 概览型，适合入门。

从渗透测试者视角介绍典型 RFID/NFC 技术：不纠结理论，而是对比各类卡/读卡器的实际优缺点，尤其聚焦安全性——哪种适合攻、哪种防护更好。
