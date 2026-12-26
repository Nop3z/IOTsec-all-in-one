---
title: "Hardware-Trojaner in Security-Chips：安全芯片里的硬件木马（32C3）"
source: "32C3"
url: https://media.ccc.de/v/32c3-7146-hardware-trojaner_in_security-chips
published: 2015-12-27
fetched: 2026-12-26T02:01:10.748Z
category: "芯片安全"
score: 0
keywords: []
sha256: a350e6ba50fe3e0c1faf83cbe7f624285059d11c3fb3debacc4557f5b89e9b34
bytes: 551
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-26T10:01:11.203011+08:00
---

# Hardware-Trojaner in Security-Chips：安全芯片里的硬件木马（32C3）

> 来源：32C3 · 2015-12-27 · [原文](https://media.ccc.de/v/32c3-7146-hardware-trojaner_in_security-chips)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝安全芯片的设计与制造：在掩膜/网表里加一个触发器或旁路，让攻击者在之后拿到密钥或后门。
- **价值**：硬件信任根最根本的威胁模型（供应链投毒）；与《Security of the IC Backside》互为补充。
- **难度**：极高 —— 需要 IC 设计/制造流程与安全芯片知识。

Dr. Peter Laackmann 与 Marcus Janke 深入硬件木马的世界：展示“机构”可能通过哪些路径，在安全硬件芯片里植入隐蔽的访问通道。
