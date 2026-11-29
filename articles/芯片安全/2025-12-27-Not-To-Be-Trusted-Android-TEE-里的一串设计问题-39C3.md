---
title: "Not To Be Trusted：Android TEE 里的一串设计问题（39C3）"
source: "39C3"
url: https://media.ccc.de/v/39c3-not-to-be-trusted-a-fiasco-in-android-tees
published: 2025-12-27
fetched: 2026-11-29T02:01:29.393Z
category: "芯片安全"
score: 0
keywords: []
sha256: 4ee0cf74594960bfa9a5c8f64224c5acd914c57a39841e449f9ddd593740e79a
bytes: 718
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-11-29T10:01:29.817672+08:00
---

# Not To Be Trusted：Android TEE 里的一串设计问题（39C3）

> 来源：39C3 · 2025-12-27 · [原文](https://media.ccc.de/v/39c3-not-to-be-trusted-a-fiasco-in-android-tees)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝用户完全无法审计的厂商代码 + 跨世界接口：TEE 与普通世界的 SMC 调用边界是唯一可观测面。
- **价值**：Android TEE 长期被视为黑盒，公开的体系化分析很少；对评估手机/车机/支付终端的安全承诺很关键。
- **难度**：极高 —— 需要 TrustZone 架构、TA 逆向与跨世界接口分析。

基于 ARM TrustZone 的 TEE 是 Android 安全架构的支柱，但“受信任”的含义是：设备主人也无权在其中执行代码——即便解锁 bootloader、用 Magisk root，TEE 也只接受厂商签名代码。演讲系统分析这一不受用户控制的执行环境里存在的设计问题。
