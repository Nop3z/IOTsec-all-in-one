---
title: "Low Energy to High Energy：通过蓝牙攻破附近的电动车充电桩（why2025）"
source: "why2025"
url: https://media.ccc.de/v/why2025-100-low-energy-to-high-energy-hacking-nearby-ev-chargers-over-bluetooth
published: 2025-08-10
fetched: 2026-12-21T06:34:48.821Z
category: "充电桩"
score: 0
keywords: []
sha256: e3b886bd19c6b1c855c639ac15b38d33fb9cf864dc1b4b9c59346be90d369405
bytes: 601
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-21T14:34:49.406294+08:00
---

# Low Energy to High Energy：通过蓝牙攻破附近的电动车充电桩（why2025）

> 来源：why2025 · 2025-08-10 · [原文](https://media.ccc.de/v/why2025-100-low-energy-to-high-energy-hacking-nearby-ev-chargers-over-bluetooth)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝充电桩的 BLE 接口：手机 App 用于配网/启动充电，协议缺乏认证，近场攻击者可直接控制充电行为。
- **价值**：目前最完整的充电桩蓝牙攻击总结；对评估家用/商用充电桩的真实攻击面非常直接。
- **难度**：高 —— 需要蓝牙协议分析与固件逆向。

在 2024 年 1 月东京首届 Pwn2Own Automotive 上，Computest Sector 7 成功演示了三款不同电动车充电桩的漏洞利用：唯一前提是离得够近、能连上蓝牙，即可在充电桩上执行任意代码。
