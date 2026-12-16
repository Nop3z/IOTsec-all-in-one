---
title: "SCADA and PLC Vulnerabilities in Correctional Facilities：监狱门禁 PLC 可被远程打开（28C3）"
source: "28C3"
url: https://media.ccc.de/v/28c3-4661-en-scade_and_plc_vulnerabilities_in_correctional_facilities
published: 2011-12-27
fetched: 2026-12-16T02:01:32.393Z
category: "工业控制"
score: 0
keywords: []
sha256: 00924aeb43492a7e2f3c30d2bcfe8d8eb3f8f26f21ad0386f3912f8e7df5aa0e
bytes: 543
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-16T10:01:32.872575+08:00
---

# SCADA and PLC Vulnerabilities in Correctional Facilities：监狱门禁 PLC 可被远程打开（28C3）

> 来源：28C3 · 2011-12-27 · [原文](https://media.ccc.de/v/28c3-4661-en-scade_and_plc_vulnerabilities_in_correctional_facilities)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝物理安防与工控的交叉：门禁 PLC 往往按“可靠性”设计，缺少认证与网络隔离。
- **价值**：最直观的“工控漏洞 → 物理越狱风险”案例，说明 OT 安全后果可以是人身安全。
- **难度**：中高 —— 需要 PLC 与工控网络知识。

许多监狱与看守所使用 SCADA + PLC 来控制门锁开关。研究者结合公开利用与对电子/物理安防设计的评估，发现这类 PLC 存在重大缺陷，可以远程翻转开关。
