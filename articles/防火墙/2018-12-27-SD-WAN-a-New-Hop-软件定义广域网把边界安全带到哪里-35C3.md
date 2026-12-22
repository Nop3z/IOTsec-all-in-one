---
title: "SD-WAN a New Hop：软件定义广域网把边界安全带到哪里（35C3）"
source: "35C3"
url: https://media.ccc.de/v/35c3-9446-sd-wan_a_new_hop
published: 2018-12-27
fetched: 2026-12-22T02:04:10.426Z
category: "防火墙"
score: 0
keywords: []
sha256: 4b94cd5b00f742d2e8fe24deecc33f3bd3c47cd4bfd74cd368c627650e58f17d
bytes: 657
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-22T10:04:10.842104+08:00
---

# SD-WAN a New Hop：软件定义广域网把边界安全带到哪里（35C3）

> 来源：35C3 · 2018-12-27 · [原文](https://media.ccc.de/v/35c3-9446-sd-wan_a_new_hop)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝分支 SD-WAN 边缘设备：集路由、防火墙、VPN 于一体，直接暴露在互联网且管理面复杂。
- **价值**：企业网络正在从传统路由器迁到 SD-WAN；这类新型边界设备的攻击面与配置风险值得提前了解。
- **难度**：高 —— 需要网络设备固件与 VPN/路由协议知识。

SD-WAN 把 SDN 方法用到企业分支互联；按 Gartner 预测，到 2020 年超过 50% 的路由器将被 SD-WAN 方案取代。SD-WAN 设备上往往自带防火墙等边界安全功能——演讲审视这种“把边界塞进分支盒子”的设计与其安全含义。
