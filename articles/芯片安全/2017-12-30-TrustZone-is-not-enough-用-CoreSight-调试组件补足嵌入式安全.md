---
title: "TrustZone is not enough：用 CoreSight 调试组件补足嵌入式安全"
source: "34C3"
url: https://media.ccc.de/v/34c3-8831-trustzone_is_not_enough
published: 2017-12-30
fetched: 2026-11-29T02:01:29.393Z
category: "芯片安全"
score: 0
keywords: []
sha256: 2e9381a0c4088e8325c938e15cf8eab646c9baf78317b97055a005017bb67d87
bytes: 586
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-11-29T10:01:29.817672+08:00
---

# TrustZone is not enough：用 CoreSight 调试组件补足嵌入式安全

> 来源：34C3 · 2017-12-30 · [原文](https://media.ccc.de/v/34c3-8831-trustzone_is_not_enough)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：调试基础设施（ETM/CTI/DWT 等）既是防护手段也是攻击入口：谁能控制 CoreSight，谁就能观测甚至干预执行。
- **价值**：很少被讨论的“调试子系统”攻击面；对做设备加固与逆向的人都很有价值。
- **难度**：高 —— 需要 ARM 调试架构与硬件操作。

多数 ARM 处理器带有 CoreSight 调试组件；演讲指出仅靠 TrustZone 框架并不足以构建嵌入式安全，展示如何利用这些调试组件构建更有效的安全机制（也能反过来成为攻击面）。
