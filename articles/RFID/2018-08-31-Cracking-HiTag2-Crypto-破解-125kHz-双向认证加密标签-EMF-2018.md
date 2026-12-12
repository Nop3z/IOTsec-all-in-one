---
title: "Cracking HiTag2 Crypto：破解 125kHz 双向认证加密标签（EMF 2018）"
source: "EMF 2018"
url: https://media.ccc.de/v/emf2018-73-cracking-hitag2-crypto
published: 2018-08-31
fetched: 2026-12-12T02:02:32.702Z
category: "RFID"
score: 0
keywords: []
sha256: e1c8875f51fef2fcc962f3ab935e152876e5bceabca334a43a663caf91beb165
bytes: 894
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-12T10:02:33.134355+08:00
---

# Cracking HiTag2 Crypto：破解 125kHz 双向认证加密标签（EMF 2018）

> 来源：EMF 2018 · 2018-08-31 · [原文](https://media.ccc.de/v/emf2018-73-cracking-hitag2-crypto)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝HiTag2 的认证与加密算法：一旦密钥可恢复，克隆车钥匙/门禁卡的门槛就大幅降低。
- **价值**：125kHz 低频卡在门禁与汽车钥匙里用得极多；这是 Proxmark 生态里最实用的攻击之一。
- **难度**：高 —— 需要 RFID 嗅探、密码分析与 Proxmark 脚本。

HiTag2 是工作在 125kHz 的 RFID 技术，与同类产品的差异在于它用双向通信做认证、并加密传输数据——而多数 125kHz 产品根本不做认证或加密。因此它被广泛用于楼宇门禁等“安全”场景。演讲讲如何破解它的加密。
