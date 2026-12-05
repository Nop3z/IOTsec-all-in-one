---
title: "From Silicon to Darude Sand-storm：逆向知名合成器的自定义 DSP 芯片（39C3）"
source: "39C3"
url: https://media.ccc.de/v/39c3-from-silicon-to-darude-sand-storm-breaking-famous-synthesizer-dsps
published: 2025-12-27
fetched: 2026-12-05T02:02:11.028Z
category: "芯片安全"
score: 0
keywords: []
sha256: 633c754cb73e115cb9721b603d0fd7d87bcbdbc59a323e0a061456790bb4dc3d
bytes: 624
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-05T10:02:11.588287+08:00
---

# From Silicon to Darude Sand-storm：逆向知名合成器的自定义 DSP 芯片（39C3）

> 来源：39C3 · 2025-12-27 · [原文](https://media.ccc.de/v/39c3-from-silicon-to-darude-sand-storm-breaking-famous-synthesizer-dsps)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝老旧 DSP 与定制 ASIC：文档缺失、工具链停产，只能靠固件提取 + 指令集逆向 + 行为比对来还原。
- **价值**：少见的“非安全领域芯片”逆向案例；方法论（固件提取 → ISA 逆向 → 仿真比对）对任何闭源 DSP/ASIC 都适用。
- **难度**：极高 —— 需要 DSP 架构、固件提取与仿真器开发。

团队做著名音乐硬件（合成器、效果器）的开源仿真：先完成 Motorola 563xx DSP 上设备的仿真，又进一步逆向定制硅片，分析这些芯片里跑的算法与实现细节。
