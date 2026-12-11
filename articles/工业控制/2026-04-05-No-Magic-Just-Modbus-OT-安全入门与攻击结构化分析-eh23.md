---
title: "No Magic, Just Modbus：OT 安全入门与攻击结构化分析（eh23）"
source: "eh23"
url: https://media.ccc.de/v/eh23-no-magic-just-modbus-einfuehrung-in-die-ot-sicherheit
published: 2026-04-05
fetched: 2026-12-11T02:03:45.454Z
category: "工业控制"
score: 0
keywords: []
sha256: a567b97918c45efaeda0da4f5a05e5834b91ab933da5f17efea62b81152090f3
bytes: 855
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-11T10:03:45.967486+08:00
---

# No Magic, Just Modbus：OT 安全入门与攻击结构化分析（eh23）

> 来源：eh23 · 2026-04-05 · [原文](https://media.ccc.de/v/eh23-no-magic-just-modbus-einfuehrung-in-die-ot-sicherheit)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝Modbus 这类无认证、无加密的工业协议：拿到网络访问就能直接读写寄存器与线圈。
- **价值**：把 Modbus/OT 的攻击方法系统化，且门槛极低（可用开源工具与仿真 PLC 实践），很适合入门。
- **难度**：低-中 —— 有 Modbus 仿真器即可练手。

OT 不是“线更粗的 IT”。演讲介绍工业控制系统安全：如何用框架结构化地分析与归类攻击，并顺带解释为什么电影里的电厂爆炸比现实快得多。面向入门，不需要特殊硬件。
