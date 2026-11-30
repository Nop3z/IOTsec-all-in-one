---
title: "PLC-Blaster：只活在 PLC 里的蠕虫（32C3）"
source: "32C3"
url: https://media.ccc.de/v/32c3-7229-plc-blaster
published: 2015-12-27
fetched: 2026-11-30T02:01:31.971Z
category: "工业控制"
score: 0
keywords: []
sha256: 70c1fd279aa90dec0e408ead4e5d6da60e9783d7a9da4e38f4cfce3c282be1d5
bytes: 577
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-11-30T10:01:32.400441+08:00
---

# PLC-Blaster：只活在 PLC 里的蠕虫（32C3）

> 来源：32C3 · 2015-12-27 · [原文](https://media.ccc.de/v/32c3-7229-plc-blaster)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：PLC 的运行时本身可以承载恶意逻辑：一旦进入，就能利用 PLC 的程序下载接口横向传播。
- **价值**：工业控制领域最具冲击力的概念验证之一——恶意代码可以完全生活在控制器里，绕过所有主机侧检测。
- **难度**：高 —— 需要 S7 协议与 PLC 编程模型知识。

演示一个“PLC-only”蠕虫：它能在网络中自主发现 Siemens Simatic S7-1200（v1–v3）设备并感染它们，全程不需要 PC 或服务器参与——蠕虫只运行在 PLC 内部。
