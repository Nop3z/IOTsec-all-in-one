---
title: "Laser Beams & Light Streams：自制低成本光攻击硬件（39C3）"
source: "39C3"
url: https://media.ccc.de/v/39c3-laser-beams-light-streams-letting-hackers-go-pew-pew-building-affordable-light-based-hardware-security-tooling
published: 2025-12-27
fetched: 2026-12-05T02:02:11.028Z
category: "故障注入"
score: 0
keywords: []
sha256: 034e6e1bbb3b3f47237ae5cb872ee2e2c7cbf0be6d26ba2b00a55ad8e90f09c2
bytes: 699
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-05T10:02:11.588287+08:00
---

# Laser Beams & Light Streams：自制低成本光攻击硬件（39C3）

> 来源：39C3 · 2025-12-27 · [原文](https://media.ccc.de/v/39c3-laser-beams-light-streams-letting-hackers-go-pew-pew-building-affordable-light-based-hardware-security-tooling)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：光注入的门槛主要是光学与精密定位成本；用商用激光模块 + 廉价光学件 + 自制控制电路可以大幅压缩预算。
- **价值**：光攻击（激光 FI）此前在仓库里都是“25 万美元实验室”级别，这篇给出的是可自制的路线，对预算有限的团队意义很大。
- **难度**：高 —— 需要光学对准、触发时序与芯片去封/背面照射。

演讲介绍如何用“负担得起”的元件搭建光攻击（激光/光注入）硬件工具：从光源、光学聚焦到触发与时序控制，目标是让原本只有大实验室才有的光故障注入能力下沉到爱好者与研究团队。
