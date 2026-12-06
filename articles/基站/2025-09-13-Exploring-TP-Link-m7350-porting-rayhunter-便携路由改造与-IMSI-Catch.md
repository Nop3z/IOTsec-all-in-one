---
title: "Exploring TP-Link m7350 & porting rayhunter：便携路由改造与 IMSI Catcher 检测"
source: "2025-09-13"
url: https://media.ccc.de/v/2025-537-exploring-tp-link-m7350-porting-rayhunter
published: 2025-09-13
fetched: 2026-12-06T02:08:24.985Z
category: "基站"
score: 0
keywords: []
sha256: a436c7d6b6b42ab8fac0223e8d99063ac005865164bd5d1c2adaec9933a0c19c
bytes: 579
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-06T10:08:25.432910+08:00
---

# Exploring TP-Link m7350 & porting rayhunter：便携路由改造与 IMSI Catcher 检测

> 来源：2025-09-13 · 2025-09-13 · [原文](https://media.ccc.de/v/2025-537-exploring-tp-link-m7350-porting-rayhunter)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：蜂窝类设备的“自带 modem + 可刷固件”特性，让普通用户也能做基站侧异常检测；移植的关键在于拿到 modem 接口与固件权限。
- **价值**：把“反监听工具”落到几十美元的消费设备上，是蜂窝安全平民化的好例子。
- **难度**：高 —— 需要固件移植、modem 接口与蜂窝协议知识。

团队研究 TP-Link m7350 便携 4G 路由，随后把 EFF 的 rayhunter（用启发式方法检测 IMSI Catcher 并抓取自身 modem 流量的工具）移植到该设备上。
