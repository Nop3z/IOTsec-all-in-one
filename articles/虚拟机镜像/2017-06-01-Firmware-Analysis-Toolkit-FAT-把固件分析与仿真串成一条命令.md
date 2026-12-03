---
title: "Firmware Analysis Toolkit (FAT)：把固件分析与仿真串成一条命令"
source: "Attify"
url: https://github.com/attify/firmware-analysis-toolkit
published: 2017-06-01
fetched: 2026-12-03T02:02:24.210Z
category: "虚拟机镜像"
score: 0
keywords: []
sha256: 7302a987f17c82099f7c962c635adc96832db240b8068f1545b1ca63ba157840
bytes: 591
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-03T10:02:24.641583+08:00
---

# Firmware Analysis Toolkit (FAT)：把固件分析与仿真串成一条命令

> 来源：Attify · 2017-06-01 · [原文](https://github.com/attify/firmware-analysis-toolkit)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：价值在流程编排：解包 → 架构识别 → 启动脚本补丁 → QEMU 运行，一条命令完成。
- **价值**：入门固件动态分析最快的方式；也是理解解包与仿真之间缺口的教学样本。
- **难度**：中 —— 装好依赖即可用，但遇到定制启动流程要手工介入。

FAT 把 binwalk 的解包能力与 Firmadyne 的仿真能力封装成简单脚本：给一个固件镜像，自动解包、识别架构并在 QEMU 中启动，适合快速判断“这个固件能不能跑、管理面是否可访问”。
