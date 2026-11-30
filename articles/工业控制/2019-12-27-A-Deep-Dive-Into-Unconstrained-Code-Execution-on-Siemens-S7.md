---
title: "A Deep Dive Into Unconstrained Code Execution on Siemens S7 PLCs（36C3）"
source: "36C3"
url: https://media.ccc.de/v/36c3-10709-a_deep_dive_into_unconstrained_code_execution_on_siemens_s7_plcs
published: 2019-12-27
fetched: 2026-11-30T02:01:31.971Z
category: "工业控制"
score: 0
keywords: []
sha256: 07d55717d3f95c91733561155219b5ca9f8e7eb3f738f6322339a6c62891d497
bytes: 600
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-11-30T10:01:32.400441+08:00
---

# A Deep Dive Into Unconstrained Code Execution on Siemens S7 PLCs（36C3）

> 来源：36C3 · 2019-12-27 · [原文](https://media.ccc.de/v/36c3-10709-a_deep_dive_into_unconstrained_code_execution_on_siemens_s7_plcs)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝PLC 的启动链与运行时：绕过固件完整性校验后，可在实时控制环境中执行任意代码。
- **价值**：PLC 是工业控制的核心执行单元，这类底层深度分析公开极少；对评估工控设备的真实防护水平很关键。
- **难度**：极高 —— 需要专有 OS 逆向、启动链分析与硬件调试。

对西门子 S7 系列 PLC 的 bootloader 与 ADONIS 操作系统做深度分析：尽管西门子近年加入了固件完整性等多项安全措施，研究者仍实现了不受约束的代码执行。
