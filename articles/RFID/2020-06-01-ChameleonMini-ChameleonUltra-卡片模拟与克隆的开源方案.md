---
title: "ChameleonMini / ChameleonUltra：卡片模拟与克隆的开源方案"
source: "RFID Research Group"
url: https://github.com/RfidResearchGroup/ChameleonMini
published: 2020-06-01
fetched: 2026-12-04T02:01:04.547Z
category: "RFID"
score: 0
keywords: []
sha256: 6ec2240c37e16290deae9c40a451cf5502a408eff316d652436e3198125aed02
bytes: 609
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-04T10:01:05.002645+08:00
---

# ChameleonMini / ChameleonUltra：卡片模拟与克隆的开源方案

> 来源：RFID Research Group · 2020-06-01 · [原文](https://github.com/RfidResearchGroup/ChameleonMini)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝门禁系统对“卡 UID + 扇区内容”的信任：只要能把镜像完整模拟出来，读写器就认为你是合法卡。
- **价值**：比 Proxmark3 更适合“日常携带与快速切换”，是门禁/票务测试的实用补充。
- **难度**：中 —— 镜像制作需要 Proxmark3 等工具配合。

ChameleonMini 是可编程 NFC/RFID 卡模拟器：能同时保存多张卡的镜像并在现场切换，支持 MIFARE Classic/DESFire、ISO14443A/B、ISO15693 等；后继产品 ChameleonUltra 增加了对更多卡型与蓝牙配置的支持。
