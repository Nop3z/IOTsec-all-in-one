---
title: "Digital Skeleton Keys：离线门禁系统的万能卡（EMF 2024）"
source: "EMF 2024"
url: https://media.ccc.de/v/emf2024-80-digital-skeleton-keys-we-ve-got-a-bone-to-pick
published: 2024-06-01
fetched: 2026-12-12T02:02:32.702Z
category: "RFID"
score: 0
keywords: []
sha256: adbb4ee6ff0fde9360d87890e176b8de49b4fd1384e695e3f42c9fd81f02063a
bytes: 949
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-12T10:02:33.134355+08:00
---

# Digital Skeleton Keys：离线门禁系统的万能卡（EMF 2024）

> 来源：EMF 2024 · 2024-06-01 · [原文](https://media.ccc.de/v/emf2024-80-digital-skeleton-keys-we-ve-got-a-bone-to-pick)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝离线门禁对“卡内数据”的信任：没有后端校验时，伪造/篡改卡片内容就等于伪造权限。
- **价值**：“万能卡”是最直观的 RFID 风险，且覆盖面极广（写字楼、公寓、储物柜）；这篇给出了从模式分析到实战复现的完整故事。
- **难度**：中高 —— 需要读卡设备与协议/数据格式分析。

离线 RFID 系统依赖卡片里存的数据来控制权限与配置。但如果卡会“撒谎”呢？如果能让系统相信这些谎言呢？演讲讲述一个奇怪重复的数据模式如何变成万能卡，几秒内打开一整类 RFID 门禁产品。
