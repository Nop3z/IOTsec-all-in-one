---
title: "FirmAE：给固件仿真打进“可执行”补丁的自动化框架（USENIX Sec 2020）"
source: "FirmAE / USENIX Security 2020"
url: https://github.com/pr0v3rbs/FirmAE
published: 2020-08-12
fetched: 2026-12-03T02:02:24.210Z
category: "虚拟机镜像"
score: 0
keywords: []
sha256: ca0c75b18efc8393e4bc5f46eee1addd995586f413a5ce805f8603e2c9ba790d
bytes: 777
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-03T10:02:24.641583+08:00
---

# FirmAE：给固件仿真打进“可执行”补丁的自动化框架（USENIX Sec 2020）

> 来源：FirmAE / USENIX Security 2020 · 2020-08-12 · [原文](https://github.com/pr0v3rbs/FirmAE)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：固件仿真的瓶颈不是 QEMU 本身，而是厂商对硬件与启动流程的私有假设：FirmAE 自动推断 NVRAM、检查点与启动参数，把人工调试变成流水线。
- **价值**：做 IoT 漏洞复现，第一道坎就是“固件跑不起来”；FirmAE 是目前成功率最高、社区仍在维护的自动化方案。
- **难度**：中高 —— 需要 Docker、QEMU 与基本网络配置；论文部分需理解其仲裁策略。

FirmAE 在 Firmadyne 基础上做了关键改进：通过仲裁（arbitration）、推断与修复三类自动化手段，把原本跑不起来的固件镜像“补”到可执行状态，并给出 1000+ 固件的实测成功率。配套论文获 USENIX Security 2020 杰出论文提名。
