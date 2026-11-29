---
title: "Build a Fake Phone, Find Real Bugs：用 libafl-qemu 仿真高通 GPU 做模糊测试"
source: "39C3"
url: https://media.ccc.de/v/39c3-build-a-fake-phone-find-real-bugs-qualcomm-gpu-emulation-and-fuzzing-with-libafl-qemu
published: 2025-12-29
fetched: 2026-11-29T02:01:29.393Z
category: "FUZZ"
score: 0
keywords: []
sha256: e5966773b4dda7411544cfc7186cdd53e6400f5812cff96f86cc0bca289a87e9
bytes: 673
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-11-29T10:01:29.817672+08:00
---

# Build a Fake Phone, Find Real Bugs：用 libafl-qemu 仿真高通 GPU 做模糊测试

> 来源：39C3 · 2025-12-29 · [原文](https://media.ccc.de/v/39c3-build-a-fake-phone-find-real-bugs-qualcomm-gpu-emulation-and-fuzzing-with-libafl-qemu)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：把闭源 GPU 固件放进 QEMU 仿真、接上真实内核驱动做 fuzz：既绕开硬件依赖，又保留真实攻击面。
- **价值**：移动 SoC 最难 fuzz 的组件（闭源 GPU 固件）被工程化解决，方法可迁移到其他外设/闭源固件。
- **难度**：极高 —— 需要 QEMU 设备建模、Android 内核与 fuzz 框架定制。

在 Android 上，GPU 驱动长期是提权进入内核的最后一环（也是间谍软件常见的利用点）。演讲展示如何搭建一个“假手机”环境：用 libafl-qemu 仿真高通 GPU 的固件与接口，对真实驱动做规模化 fuzz 并找出真实漏洞。
