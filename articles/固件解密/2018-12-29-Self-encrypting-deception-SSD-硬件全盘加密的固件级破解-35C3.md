---
title: "Self-encrypting deception：SSD 硬件全盘加密的固件级破解（35C3）"
source: "35C3"
url: https://media.ccc.de/v/35c3-9671-self-encrypting_deception
published: 2018-12-29
fetched: 2026-12-07T06:04:48.885Z
category: "固件解密"
score: 0
keywords: []
sha256: fbb78aa44a1aa8dd0e002f354d6aa926c49fcdf143d3be43d0fb356278a65b06
bytes: 1005
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-07T14:04:49.392108+08:00
---

# Self-encrypting deception：SSD 硬件全盘加密的固件级破解（35C3）

> 来源：35C3 · 2018-12-29 · [原文](https://media.ccc.de/v/35c3-9671-self-encrypting_deception)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝SED 固件里的密钥管理与认证逻辑：厂商把“加密”做成可通过调试接口/固件漏洞绕过的黑盒，密钥实际可得。
- **价值**：“硬盘自加密”是企业与笔记本默认依赖的防护；这篇用固件逆向证明它常常只是“看起来加密”，是密钥恢复领域的经典。
- **难度**：极高 —— 需要 SATA/NVMe 协议、固件提取与逆向。

研究团队逆向三星与 Crucial（Micron）多款自加密硬盘（SED）的固件，分析其硬件全盘加密实现；两家合计覆盖了当今 SED 市场的大部分份额。理论上硬件加密的安全性应与软件实现相当，但实测发现大量实现问题，使加密形同虚设。
