---
title: "Beyond BLE：拆开低成本 RF 单片机的黑盒（38C3）"
source: "38C3"
url: https://media.ccc.de/v/38c3-beyond-ble-cracking-open-the-black-box-of-rf-microcontrollers
published: 2024-12-29
fetched: 2026-12-01T02:02:39.410Z
category: "协议安全"
score: 0
keywords: []
sha256: 9b6ef694800e7a2f908673dfa4962db214a36d6e8e044a09549634d4aa522859
bytes: 687
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-01T10:02:39.843568+08:00
---

# Beyond BLE：拆开低成本 RF 单片机的黑盒（38C3）

> 来源：38C3 · 2024-12-29 · [原文](https://media.ccc.de/v/38c3-beyond-ble-cracking-open-the-black-box-of-rf-microcontrollers)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：厂商文档只覆盖“支持什么协议”，不覆盖“如何实现”：逆向 RF 子系统才能发现越权、旁路与非标准行为。
- **价值**：低成本 RF MCU（ESP32/nRF/各类国产芯片）是 IoT 设备的主力，把它们从黑盒变成可研究对象，价值很大。
- **难度**：极高 —— 需要固件提取、RF 测试与芯片内部结构分析。

低成本 RF 单片机大量涌现，但厂商只提供“够用”的 API 文档，对 RF 硬件的内部工作机制几乎不给任何说明。演讲展示如何突破这层黑盒，研究 BLE 之外这些芯片还能做什么、以及它们内部到底怎么实现。
