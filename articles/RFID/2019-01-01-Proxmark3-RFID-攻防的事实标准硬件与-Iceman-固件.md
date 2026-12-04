---
title: "Proxmark3：RFID 攻防的事实标准硬件与 Iceman 固件"
source: "RFID Research Group"
url: https://github.com/RfidResearchGroup/proxmark3
published: 2019-01-01
fetched: 2026-12-04T02:01:04.547Z
category: "RFID"
score: 0
keywords: []
sha256: 8614a311a4612eecbe1221666c3522e94a1329db91d25ed26b26e539c190f7a6
bytes: 691
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-04T10:01:05.002645+08:00
---

# Proxmark3：RFID 攻防的事实标准硬件与 Iceman 固件

> 来源：RFID Research Group · 2019-01-01 · [原文](https://github.com/RfidResearchGroup/proxmark3)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：把 RFID 研究需要的“读卡、写卡、模拟、嗅探、破密钥”集中到一台设备：支持 ISO14443A/B、ISO15693、iClass 等常见协议。
- **价值**：几乎所有门禁/公交卡/校园卡研究都从 Proxmark3 开始；Iceman 固件让 MIFARE 系列攻击变成几条命令。
- **难度**：中 —— 上手命令简单，深入需要理解卡片协议与密钥交换。

Proxmark3 是开源 RFID 研究硬件（衍生自 Proxmark3 原版），配合社区维护的 Iceman 固件，支持 125kHz/13.56MHz 低频高频卡的读取、克隆、模拟、嗅探与密钥恢复（MIFARE Classic 的 darkside/nested/hardnested 攻击等）。
