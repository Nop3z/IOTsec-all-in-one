---
title: "Do as I Say not as I Do：用引脚控制攻击篡改 PLC 的 I/O（33C3）"
source: "33C3"
url: https://media.ccc.de/v/33c3-7853-do_as_i_say_not_as_i_do_stealth_modification_of_programmable_logic_controllers_i_o_by_pin_control_attack
published: 2016-12-29
fetched: 2026-12-24T10:02:31.858912+08:00
category: "工业控制"
score: 0
keywords: []
sha256: ce414cccc4577717d8cc0beaf48ab74283524f17d974b48f3189853eb2d09790
bytes: 1262
truncated: false
body_mode: meta
kind: practical
status: published
published_at: 2026-12-24T10:03:40.485795+08:00
---

# Do as I Say not as I Do：用引脚控制攻击篡改 PLC 的 I/O（33C3）

> 来源：33C3 · 2016-12-29 · [原文](https://media.ccc.de/v/33c3-7853-do_as_i_say_not_as_i_do_stealth_modification_of_programmable_logic_controllers_i_o_by_pin_control_attack)
> 归档用于安全研究参考；版权归原作者所有。

> ⚠️ 本条为「元数据 + 摘要」归档（论文/PDF/前端渲染页面），完整内容请读原文。

## 收录理由

- **核心**：嵌入式系统的 I/O 由引脚（GPIO）控制，安全关键系统里 I/O 必须既可靠又安全。演讲分析引脚控制的安全含义：攻击者利用某些 pin 控制操作、以及这些操作缺少硬件中断通知的特点，篡改嵌入式系统（PLC）I/O 的完整性与可用性。
- **价值**：不是打网络协议，而是打工业控制器的**引脚/外设层**：即使网络与逻辑都被认为安全，I/O 层仍可被悄悄改变。
- **难度**：高 —— 需要 MCU GPIO/外设与 PLC 硬件知识。

33C3 演讲：研究嵌入式系统 pin control（引脚控制）的安全影响——攻击者如何利用特定 pin 控制操作以及缺少关联硬件中断的缺陷，悄悄篡改 PLC 等嵌入式系统的 I/O 完整性与可用性。
