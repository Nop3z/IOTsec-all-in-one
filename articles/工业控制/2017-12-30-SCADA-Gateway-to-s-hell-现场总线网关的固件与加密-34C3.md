---
title: "SCADA - Gateway to (s)hell：现场总线网关的固件与加密（34C3）"
source: "34C3"
url: https://media.ccc.de/v/34c3-8956-scada_-_gateway_to_s_hell
published: 2017-12-30
fetched: 2026-11-30T02:01:31.971Z
category: "工业控制"
score: 0
keywords: []
sha256: 28f6bdd284fc6cea644bcf942d1a239d97a5eb201b23bca8944c10ad8d4070f6
bytes: 595
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-11-30T10:01:32.400441+08:00
---

# SCADA - Gateway to (s)hell：现场总线网关的固件与加密（34C3）

> 来源：34C3 · 2017-12-30 · [原文](https://media.ccc.de/v/34c3-8956-scada_-_gateway_to_s_hell)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：协议转换网关是 OT 与 IT 的接缝：它既理解工业协议、又暴露在网络里，固件升级加密还常被硬编码密钥破坏。
- **价值**：工控网关是最现实的入侵入口；这篇把“从 Web 漏洞到固件解密再到控制总线”的完整路径走了一遍。
- **难度**：高 —— 需要固件逆向与工业协议基础。

小型网关把各种现场总线接入 IP 系统。演讲从其常见漏洞讲起，深入固件逆向，并破解固件升级的加密；最后在便携 SCADA 系统上现场演示这些漏洞。
