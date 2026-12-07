---
title: "Wifibroadcast：改造廉价网卡做远距离无人机图传（36C3）"
source: "36C3"
url: https://media.ccc.de/v/36c3-10630-wifibroadcast
published: 2019-12-29
fetched: 2026-12-07T02:03:28.589Z
category: "无人机"
score: 0
keywords: []
sha256: dc57dc9c726c5a78ec9d0a4e0cc7929f8c39225889cfe60f35c0a3009e3571df
bytes: 926
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-07T10:03:29.076582+08:00
---

# Wifibroadcast：改造廉价网卡做远距离无人机图传（36C3）

> 来源：36C3 · 2019-12-29 · [原文](https://media.ccc.de/v/36c3-10630-wifibroadcast)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝图传链路：把标准 Wi-Fi 改成单向广播后，既提高了距离与抗干扰，也改变了链路可监听性/可注入性的边界。
- **价值**：理解 FPV 图传原理是评估无人机链路安全（嗅探、注入、干扰）的基础，而这篇把底层改造讲得很透。
- **难度**：高 —— 需要网卡固件/驱动修改与射频知识。

演讲讲如何改造廉价 Wi-Fi 网卡实现真正的单向广播传输，把高清无人机视频在几十公里范围内、以可保证的时延传回；内容包括网卡固件与内核改动、前向纠错与软件分集合成，以及最典型的用途：超视距飞 FPV。
