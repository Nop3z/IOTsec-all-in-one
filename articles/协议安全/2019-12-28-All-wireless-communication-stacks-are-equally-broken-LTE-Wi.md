---
title: "All wireless communication stacks are equally broken：LTE/Wi-Fi/蓝牙/NFC 的统一攻击视角（36C3）"
source: "36C3"
url: https://media.ccc.de/v/36c3-10531-all_wireless_communication_stacks_are_equally_broken
published: 2019-12-28
fetched: 2026-12-01T02:02:39.410Z
category: "协议安全"
score: 0
keywords: []
sha256: ae4e0e9525722c67fc949ad98ca1bc48d8c350260153f1bf36bedaaa3207fa77
bytes: 684
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-01T10:02:39.843568+08:00
---

# All wireless communication stacks are equally broken：LTE/Wi-Fi/蓝牙/NFC 的统一攻击视角（36C3）

> 来源：36C3 · 2019-12-28 · [原文](https://media.ccc.de/v/36c3-10531-all_wireless_communication_stacks_are_equally_broken)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝协议规范规模 + 实现自由度：同一类缺陷（状态机、解析、协商）在四种无线协议里反复出现。
- **价值**：少见的横向对比研究，能帮你在评估任何无线设备时快速定位“协议层通病”，而不是逐个协议从零学。
- **难度**：中高 —— 需要对多种无线协议有基本概念。

无线连接是现代设备的基本组成：LTE、Wi-Fi、蓝牙、NFC。射频范围内的攻击者可以发送任意信号，交给设备芯片与操作系统处理；而这些技术的规范动辄数千页，本身就构成巨大攻击面。演讲给出跨协议的统一视角。
