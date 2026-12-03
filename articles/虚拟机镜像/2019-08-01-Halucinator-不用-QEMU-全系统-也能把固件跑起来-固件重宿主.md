---
title: "Halucinator：不用 QEMU 全系统，也能把固件跑起来（固件重宿主）"
source: "Halucinator (Vanderbilt)"
url: https://github.com/halucinator/halucinator
published: 2019-08-01
fetched: 2026-12-03T02:02:24.210Z
category: "虚拟机镜像"
score: 0
keywords: []
sha256: 7dfbeb44602152d64b5387f84b35aaa4e28c67765a56a81129a324e9b8a4a6d3
bytes: 608
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-03T10:02:24.641583+08:00
---

# Halucinator：不用 QEMU 全系统，也能把固件跑起来（固件重宿主）

> 来源：Halucinator (Vanderbilt) · 2019-08-01 · [原文](https://github.com/halucinator/halucinator)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：核心是 HAL 拦截：把固件对寄存器/外设的访问抽象成函数调用，用模拟实现替换，既快又可插桩。
- **价值**：对 Cortex-M 类设备（无 MMU、无完整 Linux）全系统仿真很难，rehosting 是更实际的路子，也便于做 fuzz。
- **难度**：高 —— 需要分析固件的 HAL 调用并编写外设模型。

Halucinator 用“重宿主（rehosting）”思路仿真固件：不模拟整块板卡，而是拦截固件的 HAL 调用并用 Python 实现外设行为，从而在普通主机上跑 MCU 固件并做动态分析。
