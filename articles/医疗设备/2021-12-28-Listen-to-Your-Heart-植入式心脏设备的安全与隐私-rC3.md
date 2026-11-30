---
title: "Listen to Your Heart：植入式心脏设备的安全与隐私（rC3）"
source: "rC3 2021"
url: https://media.ccc.de/v/rc3-2021-cwtv-272-listen-to-your-heart-s
published: 2021-12-28
fetched: 2026-11-30T02:01:31.971Z
category: "医疗设备"
score: 0
keywords: []
sha256: 50bfd574f25623290d8c94ecf965b691a094c0e4827dc077a232318dfefc959b
bytes: 629
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-11-30T10:01:32.400441+08:00
---

# Listen to Your Heart：植入式心脏设备的安全与隐私（rC3）

> 来源：rC3 2021 · 2021-12-28 · [原文](https://media.ccc.de/v/rc3-2021-cwtv-272-listen-to-your-heart-s)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝器械的近场射频链路 + 家用网关 + 厂商后端；数据链路两头都可能成为隐私与完整性风险的入口。
- **价值**：同时覆盖技术（RF）与制度（GDPR 数据获取），是医疗设备研究中少见的“双轨”复盘。
- **难度**：高 —— 需要射频分析能力与医学器械背景。

研究团队分析了心脏起搏器、植入式除颤器（ICD）与心脏监测器周边环境的安全性；现代植入式心脏设备通过射频与附近网关和后端通信，团队还以 GDPR 问询的方式向厂商与医院索取数据。
