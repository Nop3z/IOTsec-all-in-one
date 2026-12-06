---
title: "Smart Home - Smart Hack：一家平台的漏洞如何波及数百万设备（35C3）"
source: "35C3"
url: https://media.ccc.de/v/35c3-9723-smart_home_-_smart_hack
published: 2018-12-28
fetched: 2026-12-06T02:08:24.985Z
category: "智能家居"
score: 0
keywords: []
sha256: 42b2451da93f520a1beef4cd98f415cfd205f950b23cfdf07591ddb9a7ad28de
bytes: 640
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-06T10:08:25.432910+08:00
---

# Smart Home - Smart Hack：一家平台的漏洞如何波及数百万设备（35C3）

> 来源：35C3 · 2018-12-28 · [原文](https://media.ccc.de/v/35c3-9723-smart_home_-_smart_hack)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝白牌供应链的“共用底座”：一家平台的架构缺陷会被所有贴牌产品继承，且难以逐个修复。
- **价值**：智能家居最现实的系统性风险——你买的品牌不同，底层可能是同一套东西；对做供应链评估与采购决策很有说服力。
- **难度**：中高 —— 需要云/App/模组三层分析。

全球超过 1 万家设备厂商共用同一家公司的智能家居基础平台（Wi-Fi 模块 + 云 + App）。分析发现该平台存在大量安全缺陷，其中不少是概念性/架构性的，影响数百万台智能设备。
