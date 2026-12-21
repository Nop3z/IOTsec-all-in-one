---
title: "Implementing OCPP 1.6 CentralSystem for Fun and Profit：自建充电桩后台（GLT 2026）"
source: "GLT 2026"
url: https://media.ccc.de/v/glt26-693-implementing-ocpp-1-6-centralsystem-for-fun-and-profit
published: 2026-04-11
fetched: 2026-12-21T06:34:48.821Z
category: "充电桩"
score: 0
keywords: []
sha256: 5d0890a2a2b77ee580625d2defacbdf812d9b588d97a19c5a68cb97e826a6b14
bytes: 667
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-21T14:34:49.406294+08:00
---

# Implementing OCPP 1.6 CentralSystem for Fun and Profit：自建充电桩后台（GLT 2026）

> 来源：GLT 2026 · 2026-04-11 · [原文](https://media.ccc.de/v/glt26-693-implementing-ocpp-1-6-centralsystem-for-fun-and-profit)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝OCPP 协议本身：充电桩与后台之间的认证、配置下发与事务控制，若实现不严即可被伪造或降级。
- **价值**：要测 OCPP 设备，最好先自己当一次 CentralSystem；这是少见的从实现者角度讲解 OCPP 1.6 的材料。
- **难度**：中高 —— 需要理解 OCPP 1.6 消息流与充电桩测试。

从 2026 年起，演讲者拿到了一台符合 OCPP 1.6 的电动车 WallBox，于是决定用 Rust 实现一个 OCPP 1.6 CentralSystem。目前系统已能处理 OCPP 1.6 中由充电点发起的全部消息，并能在启动时下发最大充电电流等配置参数。
