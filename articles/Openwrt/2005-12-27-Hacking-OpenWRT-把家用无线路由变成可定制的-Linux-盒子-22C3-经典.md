---
title: "Hacking OpenWRT：把家用无线路由变成可定制的 Linux 盒子（22C3 经典）"
source: "22C3"
url: https://media.ccc.de/v/22C3-1099-en-hacking_openwrt
published: 2005-12-27
fetched: 2026-12-06T02:08:24.985Z
category: "Openwrt"
score: 0
keywords: []
sha256: 1fdaf339dd15031abf7786fc05537823f612230f43183db640030832589da94f
bytes: 662
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-06T10:08:25.432910+08:00
---

# Hacking OpenWRT：把家用无线路由变成可定制的 Linux 盒子（22C3 经典）

> 来源：22C3 · 2005-12-27 · [原文](https://media.ccc.de/v/22C3-1099-en-hacking_openwrt)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：把厂商固件替换成通用 Linux，就获得了完整包管理、可编程网络栈与调试能力；攻击面也随之从“厂商 Web 界面”扩展到整机。
- **价值**：OpenWrt 生态的源头文献；理解它才能明白为什么大量 IoT 路由器漏洞都出在 LuCI/uci/固件升级链上。
- **难度**：低-中 —— 刷机与基本 Linux 操作。

OpenWrt 是面向嵌入式无线路由的 Linux 发行版。这场 2005 年的演讲介绍 OpenWrt 是什么、为什么值得刷，以及如何用它改造自己的路由器项目——正是“路由器 = 小型 Linux 服务器”这一思路的起点。
