---
title: "Hardening hardware and choosing a #goodBIOS：一台抗 evil maid 的笔记本（30C3）"
source: "30C3"
url: https://media.ccc.de/v/30C3_-_5529_-_en_-_saal_2_-_201312271830_-_hardening_hardware_and_choosing_a_goodbios_-_peter_stuge
published: 2013-12-27
fetched: 2026-12-26T02:01:10.748Z
category: "安全启动"
score: 0
keywords: []
sha256: 0740aaa37979fd23d016b1abdef685768e47fb163a6685866735286077b02c20
bytes: 642
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-26T10:01:11.203011+08:00
---

# Hardening hardware and choosing a #goodBIOS：一台抗 evil maid 的笔记本（30C3）

> 来源：30C3 · 2013-12-27 · [原文](https://media.ccc.de/v/30C3_-_5529_-_en_-_saal_2_-_201312271830_-_hardening_hardware_and_choosing_a_goodbios_-_peter_stuge)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝BIOS/Flash 的写保护与物理访问：evil maid 可直接刷固件；缓解靠 goodBIOS、写保护跳线与可验证启动。
- **价值**：从威胁模型出发做“整机硬化”的完整案例（含具体硬件/BIOS 选择），对理解设备信任链的防护边界很实用。
- **难度**：中高 —— 需要 BIOS/固件与硬件知识。

演讲分析一台普通商用笔记本暴露的攻击面，然后在硬件与固件两个层面加固，防止恶意软件做永久修改、也防 evil maid 式的快速物理攻击，确保机器每次都能启动到已知的良好状态。
