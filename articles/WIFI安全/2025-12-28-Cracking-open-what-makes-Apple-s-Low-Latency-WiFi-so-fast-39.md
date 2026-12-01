---
title: "Cracking open what makes Apple's Low-Latency WiFi so fast（39C3）"
source: "39C3"
url: https://media.ccc.de/v/39c3-cracking-open-what-makes-apple-s-low-latency-wifi-so-fast
published: 2025-12-28
fetched: 2026-12-01T02:02:39.410Z
category: "WIFI安全"
score: 0
keywords: []
sha256: b927b26c25dd2fd3c71c36bc90bbe8357e699f3b7e86768f6aa8ff6732916a09
bytes: 644
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-01T10:02:39.843568+08:00
---

# Cracking open what makes Apple's Low-Latency WiFi so fast（39C3）

> 来源：39C3 · 2025-12-28 · [原文](https://media.ccc.de/v/39c3-cracking-open-what-makes-apple-s-low-latency-wifi-so-fast)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：厂商私有链路层扩展是“看不见的协议”：只能靠系统日志对齐来推断其时序与调度机制。
- **价值**：私有 Wi-Fi 扩展很少被公开分析；这套“日志聚合 + 时序对齐”的逆向方法可迁移到其它闭源无线协议。
- **难度**：高 —— 需要 802.11 底层知识、iOS 内部日志与逆向分析。

演讲剖析 Apple 的链路层协议 Low-Latency WiFi 如何实现 Sidecar 投屏、连续互通相机等实时能力：通过开放更多 iOS 内核日志，并构建日志聚合器，把 iOS 与 macOS 的系统级与网络级日志对齐分析。
