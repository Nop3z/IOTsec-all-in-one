---
title: "From WAN to NAS：Pwn2Own 的 SOHO 攻击面之旅（QNAP 路由 → TrueNAS）"
source: "why2025"
url: https://media.ccc.de/v/why2025-99-from-wan-to-nas-a-pwn2own-journey-through-the-soho-attack-surface
published: 2025-08-09
fetched: 2026-12-06T02:08:24.985Z
category: "Openwrt"
score: 0
keywords: []
sha256: b92ff3d27d58f4bcd5a1211baf3a5512e47d2c3ab79110b63a6a9c5b6395b7d7
bytes: 660
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-06T10:08:25.432910+08:00
---

# From WAN to NAS：Pwn2Own 的 SOHO 攻击面之旅（QNAP 路由 → TrueNAS）

> 来源：why2025 · 2025-08-09 · [原文](https://media.ccc.de/v/why2025-99-from-wan-to-nas-a-pwn2own-journey-through-the-soho-attack-surface)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：典型“边缘设备作为跳板”的攻击模型：WAN 侧入口（管理面/服务漏洞）→ 路由 root → 内网横向 → NAS 数据。
- **价值**：2025 年最新的完整 0day 利用链，涵盖固件逆向、漏洞组合与横向移动，是当前家用/小型办公网络威胁模型的最佳样本。
- **难度**：极高 —— 需要固件逆向、漏洞挖掘与内网横向。

SOHO Smashup 是 Pwn2Own IoT 专场的招牌赛制：从 WAN 侧打穿一台路由器，再用它横向打内网第二台设备。演讲复盘了他们针对 QNAP 路由器的 0day 链，并借它跳到 TrueNAS 的完整过程。
