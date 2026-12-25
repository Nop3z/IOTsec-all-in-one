---
title: "Glitching For n00bs：电压毛刺入门实验（31C3）"
source: "31C3"
url: https://media.ccc.de/v/31c3_-_6499_-_en_-_saal_2_-_201412271715_-_glitching_for_n00bs_-_exide
published: 2014-12-27
fetched: 2026-12-25T02:03:18.920Z
category: "故障注入"
score: 0
keywords: []
sha256: 5d1609ffde032ed50287857bd5b0abaf51edf28bfe75e84c44c4033f4ef3eabb
bytes: 655
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-25T10:03:19.383138+08:00
---

# Glitching For n00bs：电压毛刺入门实验（31C3）

> 来源：31C3 · 2014-12-27 · [原文](https://media.ccc.de/v/31c3_-_6499_-_en_-_saal_2_-_201412271715_-_glitching_for_n00bs_-_exide)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝供电瞬态：在特定时刻拉低/扰动 VDD 使 CPU 跳过指令或绕过校验，无需读出固件内容。
- **价值**：故障注入的经典入门演讲，从“为什么会出错”讲到实验平台；理解毛刺选型与触发时机的好起点。
- **难度**：中高 —— 需要示波器/毛刺台与一点电路知识。

尽管有人声称电毛刺（electrical glitching）已经过时，它对不少 IC 仍是可行的攻击途径。演讲记录了作者学习“往芯片里注入哪种电瞬态、能引发哪些有利的电路故障”的历程：为实践搭建了多套硬件平台。
