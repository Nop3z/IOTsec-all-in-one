---
title: "Too Many Cooks：万物互联时代的 TR-069 大规模攻陷（31C3）"
source: "31C3"
url: https://media.ccc.de/v/31c3_-_6166_-_en_-_saal_6_-_201412282145_-_too_many_cooks_-_exploiting_the_internet-of-tr-069_things_-_lior_oppenheim_-_shahar_tal
published: 2014-12-28
fetched: 2026-12-22T02:04:10.426Z
category: "Openwrt"
score: 0
keywords: []
sha256: 192cd9cab24e16bed100c96939fb707762fb271279fadab6a29974dc89355be0
bytes: 638
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-22T10:04:10.842104+08:00
---

# Too Many Cooks：万物互联时代的 TR-069 大规模攻陷（31C3）

> 来源：31C3 · 2014-12-28 · [原文](https://media.ccc.de/v/31c3_-_6166_-_en_-_saal_6_-_201412282145_-_too_many_cooks_-_exploiting_the_internet-of-tr-069_things_-_lior_oppenheim_-_shahar_tal)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝TR-069/CWMP：ISP 管理通道没有强认证或实现有缺陷，攻击者可批量下发配置命令到家用 CPE。
- **价值**：家用路由“被运营商远程管理”的协议基础，是理解 ISP 侧供应链风险与批量攻击的关键文献。
- **难度**：高 —— 需要 SOAP/ACS 协议与 CPE 固件分析。

TR-069（CPE WAN 管理协议）长期被视为“巫毒”般神秘：运营商用它远程配置千家万户的路由器。研究者揭开了它的面纱，演示如何通过服务端攻击实现大规模控制，并继续分析 TR-069 客户端侧的漏洞。
