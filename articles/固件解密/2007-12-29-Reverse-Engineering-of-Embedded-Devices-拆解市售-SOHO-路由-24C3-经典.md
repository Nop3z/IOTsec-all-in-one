---
title: "Reverse Engineering of Embedded Devices：拆解市售 SOHO 路由（24C3 经典）"
source: "24C3"
url: https://media.ccc.de/v/24c3-2166-en-embedded_devices_reverse_engineering
published: 2007-12-29
fetched: 2026-12-06T02:08:24.985Z
category: "固件解密"
score: 0
keywords: []
sha256: 5db6948c174bec89dfe8741b777e398144c0345d2ec2573d1fab4bf5440bd64c
bytes: 521
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-06T10:08:25.432910+08:00
---

# Reverse Engineering of Embedded Devices：拆解市售 SOHO 路由（24C3 经典）

> 来源：24C3 · 2007-12-29 · [原文](https://media.ccc.de/v/24c3-2166-en-embedded_devices_reverse_engineering)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：基本流程至今未变：找调试口（UART/JTAG）→ 读 Flash → 解包文件系统 → 定位 Web 服务与升级逻辑。
- **价值**：固件逆向的“原始教材”，现在的工具换了，但步骤与判断依据仍适用。
- **难度**：中 —— 需要焊接、串口与基础逆向。

针对在本地电器卖场就能买到的 SOHO 路由器做逆向：从外壳、串口、Flash 到固件解包与分析，是嵌入式设备逆向方法论的早期系统总结。
