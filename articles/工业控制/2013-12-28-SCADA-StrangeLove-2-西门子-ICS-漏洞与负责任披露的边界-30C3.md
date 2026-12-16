---
title: "SCADA StrangeLove 2：西门子 ICS 漏洞与负责任披露的边界（30C3）"
source: "30C3"
url: https://media.ccc.de/v/30C3_-_5582_-_en_-_saal_2_-_201312282300_-_scada_strangelove_2_-_repdet_-_sgordey
published: 2013-12-28
fetched: 2026-12-16T02:01:32.393Z
category: "工业控制"
score: 0
keywords: []
sha256: c9948cc14df2820297c5e42c23a42ad744e5d87e169fbda0dc2012a087b0e5c7
bytes: 539
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-16T10:01:32.872575+08:00
---

# SCADA StrangeLove 2：西门子 ICS 漏洞与负责任披露的边界（30C3）

> 来源：30C3 · 2013-12-28 · [原文](https://media.ccc.de/v/30C3_-_5582_-_en_-_saal_2_-_201312282300_-_scada_strangelove_2_-_repdet_-_sgordey)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝ICS 厂商产品线：S7/ WinCC 等组件的默认配置、协议实现与访问控制缺陷。
- **价值**：工控安全的经典系列，记录了早期 ICS 漏洞披露与厂商博弈的真实过程。
- **难度**：中高 —— 需要工控协议与系统基础。

SCADA StrangeLove 团队第二次在 CCC 汇报 ICS 研究：上一年他们披露了西门子 ICS 解决方案中的大量漏洞，其中最重要的部分因负责任披露而未公开。这次他们带来新的进展。
