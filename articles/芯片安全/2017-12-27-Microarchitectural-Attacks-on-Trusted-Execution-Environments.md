---
title: "Microarchitectural Attacks on Trusted Execution Environments（34C3）"
source: "34C3"
url: https://media.ccc.de/v/34c3-8950-microarchitectural_attacks_on_trusted_execution_environments
published: 2017-12-27
fetched: 2026-11-29T02:01:29.393Z
category: "芯片安全"
score: 0
keywords: []
sha256: 2790015ad46b3d2f72494c8cfb5ce0c83cef010976bf1383436ca13de2d2f8ae
bytes: 601
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-11-29T10:01:29.817672+08:00
---

# Microarchitectural Attacks on Trusted Execution Environments（34C3）

> 来源：34C3 · 2017-12-27 · [原文](https://media.ccc.de/v/34c3-8950-microarchitectural_attacks_on_trusted_execution_environments)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：隔离只发生在架构层，缓存、分支预测、TLB 等微架构状态仍然共享，侧信道因此穿透 TEE 边界。
- **价值**：理解“TEE 不是物理隔离”的必读材料；也是后来 Meltdown/Spectre 时代 TEE 攻击的思路源头。
- **难度**：中高 —— 概念清晰，但实现需要微架构知识。

TEE（ARM TrustZone、Intel SGX）想提供“操作系统够不着”的执行环境，但当可信与非可信代码共享硬件时，多年来针对 CPU 的微架构攻击同样适用。演讲综述这些攻击思路与实例。
