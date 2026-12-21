---
title: "PANDA：架构无关的动态分析平台（record/replay 与重宿主）"
source: "panda-re (GitHub)"
url: https://github.com/panda-re/panda
published: 2019-01-01
fetched: 2026-12-21T06:34:48.821Z
category: "虚拟机镜像"
score: 0
keywords: []
sha256: 4ee96533155353e600b934c66eab161888872ab302fc69e933f3826770bb986e
bytes: 592
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-21T14:34:49.406294+08:00
---

# PANDA：架构无关的动态分析平台（record/replay 与重宿主）

> 来源：panda-re (GitHub) · 2019-01-01 · [原文](https://github.com/panda-re/panda)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面/研究面＝可重复的固件动态分析：record/replay 让一次执行可反复回放，便于分析非确定性漏洞。
- **价值**：做固件/嵌入式动态分析的重要基础设施，与 avatar² 互补；对 fuzzing 与漏洞根因分析都有用。
- **难度**：高 —— 需要 QEMU 与动态分析基础。

PANDA 是建立在 QEMU 上的开源平台，用于架构无关的动态分析：记录与重放执行（record/replay）、插件化插桩，并提供重宿主（rehosting）能力用于固件与嵌入式系统的分析。
