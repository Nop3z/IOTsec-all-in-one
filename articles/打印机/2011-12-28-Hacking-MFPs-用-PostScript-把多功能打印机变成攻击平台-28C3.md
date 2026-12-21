---
title: "Hacking MFPs：用 PostScript 把多功能打印机变成攻击平台（28C3）"
source: "28C3"
url: https://media.ccc.de/v/28c3-4871-en-hacking_mfps
published: 2011-12-28
fetched: 2026-12-21T06:34:48.821Z
category: "打印机"
score: 0
keywords: []
sha256: d96605897c6bee27c18765fe613bc24a5489442ab4055adbd2928dea53126489
bytes: 622
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-21T14:34:49.406294+08:00
---

# Hacking MFPs：用 PostScript 把多功能打印机变成攻击平台（28C3）

> 来源：28C3 · 2011-12-28 · [原文](https://media.ccc.de/v/28c3-4871-en-hacking_mfps)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：PostScript 是图灵完备的：能读写文件、发起网络连接、执行任意计算——在打印机里就是一台可编程主机。
- **价值**：MFPs（打印/复印/扫描一体机）在企业内网里权限高、监控少；这篇是 PostScript 攻击面的权威展开。
- **难度**：高 —— 需要 PostScript 与固件知识。

研究团队延续对 PostScript 世界的研究：这是一种古老却非常强大、图灵完备的编程语言（多数解释器归 Adobe 所有，也正因如此漏洞众多）。演讲展示 PostScript 能做的远不止打印文档。
