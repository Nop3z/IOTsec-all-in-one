---
title: "Hacker's Guide to Meshtastic：低成本离网加密 LoRa 组网（38C3）"
source: "38C3"
url: https://media.ccc.de/v/38c3-hacker-s-guide-to-meshtastic-off-grid-encrypted-lora-meshnets-for-cheap
published: 2024-12-29
fetched: 2026-12-11T02:03:45.454Z
category: "协议安全"
score: 0
keywords: []
sha256: 0678c3d498b0d1dcfb417912da2a78aab3c7ea1bc8aebbeff060f33e461c1f26
bytes: 855
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-11T10:03:45.967486+08:00
---

# Hacker's Guide to Meshtastic：低成本离网加密 LoRa 组网（38C3）

> 来源：38C3 · 2024-12-29 · [原文](https://media.ccc.de/v/38c3-hacker-s-guide-to-meshtastic-off-grid-encrypted-lora-meshnets-for-cheap)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝LoRa mesh 的共享密钥与路由：Meshtastic 默认用预共享密钥，节点加入与转发规则是主要突破口。
- **价值**：LoRa mesh 正在快速普及到应急、农业与社区网络，而它的安全模型很少被审视。
- **难度**：中 —— 需要 LoRa 硬件与协议基础。

现在初学者也能用很低的成本搭建离网、加密的 mesh 网络，用于应急通信与传感器监测；这类网络已经在世界各地城市中出现。演讲覆盖运行或自建节点所需的一切。
