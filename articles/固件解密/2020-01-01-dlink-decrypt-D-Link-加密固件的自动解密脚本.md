---
title: "dlink-decrypt：D-Link 加密固件的自动解密脚本"
source: "0xricksanchez (GitHub)"
url: https://github.com/0xricksanchez/dlink-decrypt
published: 2020-01-01
fetched: 2026-12-07T14:01:42.897605+08:00
category: "固件解密"
score: 0
keywords: []
sha256: e0a527218ffb3c2ea6bbd7d0d398ad8b910f1f5e5a549c42dc2779f70e8f0b4b
bytes: 740
truncated: false
body_mode: meta
kind: practical
status: published
published_at: 2026-12-07T14:04:49.392108+08:00
---

# dlink-decrypt：D-Link 加密固件的自动解密脚本

> 来源：0xricksanchez (GitHub) · 2020-01-01 · [原文](https://github.com/0xricksanchez/dlink-decrypt)
> 归档用于安全研究参考；版权归原作者所有。

> ⚠️ 本条为「元数据 + 摘要」归档（论文/PDF/前端渲染页面），完整内容请读原文。

## 收录理由

- **核心**：把 D-Link 固件常见的加密/加壳处理做成可复用脚本：识别加密头、复现厂商的解密算法，输出可直接交给 binwalk 的镜像。
- **价值**：把“一篇篇手工分析”固化成工具，是固件解密从研究走向流水线的典型。
- **难度**：低-中 —— 装上即用，理解原理需要读源码。


