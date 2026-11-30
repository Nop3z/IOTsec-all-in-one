---
title: "BlinkenCity：用长波无线电遥控路灯与发电厂（38C3）"
source: "38C3"
url: https://media.ccc.de/v/38c3-blinkencity-radio-controlling-street-lamps-and-power-plants
published: 2024-12-28
fetched: 2026-11-30T02:01:31.971Z
category: "工业控制"
score: 0
keywords: []
sha256: b5dec637f836e17a76fa076fdf80bab1f270599300617e686e552325fb0b3847
bytes: 699
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-11-30T10:01:32.400441+08:00
---

# BlinkenCity：用长波无线电遥控路灯与发电厂（38C3）

> 来源：38C3 · 2024-12-28 · [原文](https://media.ccc.de/v/38c3-blinkencity-radio-controlling-street-lamps-and-power-plants)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝广播式的单向控制信道：无需入侵任何系统，只要能在同一频段发射正确编码，就能批量操作负荷。
- **价值**：把 OT 安全从“网络入侵”扩展到“物理广播控制”，是电网/公用事业威胁模型里极少被讨论的一环。
- **难度**：高 —— 需要无线电发射能力与电力调度知识。

欧洲相当比例的可再生能源产能可通过长波无线电远程控制。这套“无线电纹波控制”本意是稳定电网，却也可能被滥用：远程切换用电负荷与发电机组，从而反过来破坏电网稳定。演讲分析该技术、所用协议与风险边界。
