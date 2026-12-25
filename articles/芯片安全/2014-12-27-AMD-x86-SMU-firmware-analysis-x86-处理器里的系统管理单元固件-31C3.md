---
title: "AMD x86 SMU firmware analysis：x86 处理器里的系统管理单元固件（31C3）"
source: "31C3"
url: https://media.ccc.de/v/31c3_-_6103_-_en_-_saal_2_-_201412272145_-_amd_x86_smu_firmware_analysis_-_rudolf_marek
published: 2014-12-27
fetched: 2026-12-25T02:03:18.920Z
category: "芯片安全"
score: 0
keywords: []
sha256: 313fafefeb76b015ad6e1c072727c181952564933caa8218d711214083d25d84
bytes: 587
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-25T10:03:19.383138+08:00
---

# AMD x86 SMU firmware analysis：x86 处理器里的系统管理单元固件（31C3）

> 来源：31C3 · 2014-12-27 · [原文](https://media.ccc.de/v/31c3_-_6103_-_en_-_saal_2_-_201412272145_-_amd_x86_smu_firmware_analysis_-_rudolf_marek)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝CPU 内的管理固件：SMU 控制供电/时钟/温度，其固件是硬件信任根的一部分，可被审计并可能被利用。
- **价值**：在 Intel ME/AMD PSP 之外，SMU 是被低估的芯片内固件攻击面；2014 年就能公开分析很超前。
- **难度**：极高 —— 需要 x86 固件逆向与芯片架构知识。

“你绝对应该关心。”演讲介绍现代 AMD x86 处理器中 System Management Unit（SMU）固件的安全、架构与漏洞——一块运行在 CPU 内部、用户完全看不到的固件。
