---
title: "SweynTooth：BLE SoC 协议栈的 16 个漏洞与 PoC（2020）"
source: "SweynTooth (GitHub)"
url: https://github.com/Matheus-Garbelini/sweyntooth_bluetooth_low_energy_attacks
published: 2020-02-01
fetched: 2026-12-23T10:01:55.539293+08:00
category: "协议安全"
score: 0
keywords: []
sha256: dc6104622daffd62a9951f032f706afc4932bb38db07e923bd1e50f056dbfe2d
bytes: 1002
truncated: false
body_mode: meta
kind: practical
status: published
published_at: 2026-12-23T10:03:28.471928+08:00
---

# SweynTooth：BLE SoC 协议栈的 16 个漏洞与 PoC（2020）

> 来源：SweynTooth (GitHub) · 2020-02-01 · [原文](https://github.com/Matheus-Garbelini/sweyntooth_bluetooth_low_energy_attacks)
> 归档用于安全研究参考；版权归原作者所有。

> ⚠️ 本条为「元数据 + 摘要」归档（论文/PDF/前端渲染页面），完整内容请读原文。

## 收录理由

- **核心**：面向 BLE SoC（TI、Nordic、Cypress 等多家厂商）的 Link Layer 漏洞集合：畸形 L2CAP 包可让设备崩溃或进入死锁，部分可实现越界读写；仓库公开了 PoC。
- **价值**：BLE 协议栈由芯片厂商 SDK 提供，一个栈的问题会波及所有采用它的设备；这是“芯片级 BLE”漏洞的代表作。
- **难度**：高 —— 需要 BLE Link Layer 与射频实验环境。

SweynTooth 论文与 PoC 合集：针对多厂商 BLE SoC 的 16 个漏洞（Link Layer 崩溃/越界等），附复现脚本与受影响设备清单。
