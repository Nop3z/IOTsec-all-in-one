---
title: "Decoding the LoRa PHY：用 SDR 嗅探与注入 LoRa 帧（33C3）"
source: "33C3"
url: https://media.ccc.de/v/33c3-7945-decoding_the_lora_phy
published: 2016-12-29
fetched: 2026-12-11T02:03:45.454Z
category: "协议安全"
score: 0
keywords: []
sha256: d99cf6f82cb5792f592d609c7d47f99aefc22b2d0b22bcb61efdfe5cd00247ba
bytes: 823
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-11T10:03:45.967486+08:00
---

# Decoding the LoRa PHY：用 SDR 嗅探与注入 LoRa 帧（33C3）

> 来源：33C3 · 2016-12-29 · [原文](https://media.ccc.de/v/33c3-7945-decoding_the_lora_phy)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝物理层：LoRa 的调制可被通用 SDR 解出，意味着报文可被嗅探、伪造与注入。
- **价值**：LoRa 安全研究的奠基性工作，把“能听能发”这件事用开源工具做成了可复现流程。
- **难度**：高 —— 需要 SDR 与数字信号处理知识。

LoRa 是新兴的低功耗广域网技术，目标是把路灯到智能捕鼠器的一切都连起来。演讲讨论 LPWAN 的设计与安全影响，深入 LoRa 物理层，并用基于通用 SDR 工具的开源 LoRa 收发器演示嗅探与注入。
