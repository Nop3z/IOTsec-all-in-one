---
title: "Practical RFID Attacks：用 OpenPCD/OpenPICC 读写、模拟与嗅探 13.56MHz 卡片（camp 2007）"
source: "Chaos Camp 2007"
url: https://media.ccc.de/v/cccamp07-en-1957-Practical_RFID_Attacks
published: 2007-08-10
fetched: 2026-12-04T02:01:04.547Z
category: "RFID"
score: 0
keywords: []
sha256: 1ee95ba9e754daf83da5220745c78334f5596e9315bbd4fd93aef45ce69f0fd0
bytes: 571
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-04T10:01:05.002645+08:00
---

# Practical RFID Attacks：用 OpenPCD/OpenPICC 读写、模拟与嗅探 13.56MHz 卡片（camp 2007）

> 来源：Chaos Camp 2007 · 2007-08-10 · [原文](https://media.ccc.de/v/cccamp07-en-1957-Practical_RFID_Attacks)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：开源自制 RFID 硬件让“读卡—模拟—嗅探”三件事不再依赖商用设备，交易嗅探是理解协议与密钥交换的关键。
- **价值**：RFID 开源自制硬件的起点文献之一，Proxmark/Chameleon 的思路都能追溯到这里。
- **难度**：高 —— 需要自制硬件与射频调试。

演讲演示如何用开源硬件 RFID 读写器 OpenPCD 访问 13.56MHz 卡上的信息，让 OpenPICC 模拟器的使用者能添加自己的模拟配置，并展示如何用 OpenPICC 实际嗅探 RFID 交易。
