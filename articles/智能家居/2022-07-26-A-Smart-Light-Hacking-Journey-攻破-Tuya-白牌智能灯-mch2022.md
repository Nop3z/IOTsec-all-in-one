---
title: "A Smart Light Hacking Journey：攻破 Tuya 白牌智能灯（mch2022）"
source: "mch2022"
url: https://media.ccc.de/v/mch2022-191-a-smart-light-hacking-journey
published: 2022-07-26
fetched: 2026-12-08T02:03:27.080Z
category: "智能家居"
score: 0
keywords: []
sha256: 564a10fb1e0653eb80197fc5edc0f58ba2ebb00168f6667ee430d7d2500df269
bytes: 886
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-08T10:03:27.715137+08:00
---

# A Smart Light Hacking Journey：攻破 Tuya 白牌智能灯（mch2022）

> 来源：mch2022 · 2022-07-26 · [原文](https://media.ccc.de/v/mch2022-191-a-smart-light-hacking-journey)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：白牌方案＝同一固件/云被无数品牌复用：打穿一个方案等于覆盖大量设备，而 Tuya 的本地协议是突破口。
- **价值**：“白牌智能灯”是出货量极大的品类，本文给出从云端依赖到本地控制的完整改造路径。
- **难度**：中高 —— 需要固件分析、Tuya 协议与本地网关搭建。

智能灯已经进入大量家庭，但很多设计完全依赖厂商服务器与互联网连接。作者选择廉价且流行的 Tuya 白牌智能灯（同一方案以众多品牌出售）作为目标，尝试把设备控制权拿回本地。
