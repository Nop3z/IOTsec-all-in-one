---
title: "Hacking CCTV：从无线频率到摄像头弱点（22C3 经典）"
source: "22C3"
url: https://media.ccc.de/v/22C3-605-de-hacking_cctv
published: 2005-12-27
fetched: 2026-12-02T02:02:55.014Z
category: "摄像头"
score: 0
keywords: []
sha256: a68ea049cf1ecbfd9d9d07e12d07c12588c5908c75c9b7e9b52537830f46fce1
bytes: 676
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-02T10:02:55.516498+08:00
---

# Hacking CCTV：从无线频率到摄像头弱点（22C3 经典）

> 来源：22C3 · 2005-12-27 · [原文](https://media.ccc.de/v/22C3-605-de-hacking_cctv)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：早期模拟/无线 CCTV 的视频链路大多未经加密，用现成接收设备即可截获画面；不同摄像头类型的弱点集中在传输与供电。
- **价值**：视频监控攻击的起点文献——理解今天的 IP 摄像头问题，需要先知道它的模拟/无线前身。
- **难度**：低-中 —— 需要基本无线电接收知识，不需要拆机。

CCTV 本意是提升公共安全，却带来更多不安全。演讲从无线电频率与接收设备入手，演示“监视者能看到的我们也能看到”，并讨论现成天线（如 WLAN 天线）为何适用、常见摄像头类型及各自的弱点。
