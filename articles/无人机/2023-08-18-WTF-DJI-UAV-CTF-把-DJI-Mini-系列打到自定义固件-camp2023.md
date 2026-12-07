---
title: "WTF DJI, UAV CTF?!：把 DJI Mini 系列打到自定义固件（camp2023）"
source: "camp2023"
url: https://media.ccc.de/v/camp2023-57063-wtf_dji_uav_ctf
published: 2023-08-18
fetched: 2026-12-07T02:03:28.589Z
category: "无人机"
score: 0
keywords: []
sha256: b7b3de779c9b04f14a50a29a38a1d32264e6033273fc2a12e8ca207fb44f7378
bytes: 922
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-07T10:03:29.076582+08:00
---

# WTF DJI, UAV CTF?!：把 DJI Mini 系列打到自定义固件（camp2023）

> 来源：camp2023 · 2023-08-18 · [原文](https://media.ccc.de/v/camp2023-57063-wtf_dji_uav_ctf)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝固件升级与调试链路：DJI 设备里的校验与签名实现存在多处可绕过的设计缺陷，最终可自定固件。
- **价值**：少见的“从硬件到自定义固件”的完整 DJI 攻破实录，且针对的是主流 Mini 系列，参考价值极高。
- **难度**：极高 —— 需要硬件接入、固件逆向与签名绕过。

演讲从安全角度拆解 DJI（商用与消费级无人机的主导者）的软件：以 DJI Mini 系列为对象，看硬件、讨论攻击角度，一路做到完全攻破并刷入自定义固件；作者形容这一路的漏洞数量与质量“像被困在 CTF 里”。
