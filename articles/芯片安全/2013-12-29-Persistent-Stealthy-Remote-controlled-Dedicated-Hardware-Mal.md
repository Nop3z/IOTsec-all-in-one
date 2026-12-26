---
title: "Persistent, Stealthy, Remote-controlled Dedicated Hardware Malware：跨重启的硬件级后门（30C3）"
source: "30C3"
url: https://media.ccc.de/v/30C3_-_5380_-_en_-_saal_2_-_201312291830_-_persistent_stealthy_remote-controlled_dedicated_hardware_malware_-_patrick_stewin
published: 2013-12-29
fetched: 2026-12-26T02:01:10.748Z
category: "芯片安全"
score: 0
keywords: []
sha256: ffc9ba46f1dcaae56eec8839b33a5cc023b93e45529f4e31dd1ff3adc86a0eee
bytes: 616
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-26T10:01:11.203011+08:00
---

# Persistent, Stealthy, Remote-controlled Dedicated Hardware Malware：跨重启的硬件级后门（30C3）

> 来源：30C3 · 2013-12-29 · [原文](https://media.ccc.de/v/30C3_-_5380_-_en_-_saal_2_-_201312291830_-_persistent_stealthy_remote-controlled_dedicated_hardware_malware_-_patrick_stewin)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝DMA 与硬件外设：设备能在 CPU 之外直接读写内存，操作系统无法察觉，也跨重启存活。
- **价值**：“固件/硬件层持久化”的标志性研究，比后来的 Thunderbolt/PCILeech DMA 攻击早了多年。
- **难度**：极高 —— 需要 DMA、IOMMU 与内核知识。

演讲展示一种隐蔽的恶意软件：它利用目标系统上的专用硬件（如 DMA 引擎）驻留，能跨越启动周期保持持久；感染的硬件可任意访问主内存，因此能修改内核数据结构、提权并窃取密码等敏感信息。
