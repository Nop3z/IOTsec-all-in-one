---
title: "Rowhammer.js：只靠 JavaScript 在浏览器里翻转 DRAM 位（2015）"
source: "IAIK (GitHub)"
url: https://github.com/IAIK/rowhammerjs
published: 2015-07-01
fetched: 2026-12-24T10:02:31.858912+08:00
category: "芯片安全"
score: 0
keywords: []
sha256: 681e9d3b39616b43995c11662b9e5abc546056e78c649611ec310005e0c660a5
bytes: 940
truncated: false
body_mode: meta
kind: practical
status: published
published_at: 2026-12-24T10:03:40.485795+08:00
---

# Rowhammer.js：只靠 JavaScript 在浏览器里翻转 DRAM 位（2015）

> 来源：IAIK (GitHub) · 2015-07-01 · [原文](https://github.com/IAIK/rowhammerjs)
> 归档用于安全研究参考；版权归原作者所有。

> ⚠️ 本条为「元数据 + 摘要」归档（论文/PDF/前端渲染页面），完整内容请读原文。

## 收录理由

- **核心**：首个纯软件、无需特殊权限的 Rowhammer 攻击：用 JavaScript 高速访问内存，在普通浏览器里触发 DRAM 行间干扰导致的比特翻转。
- **价值**：Rowhammer 从“实验室物理攻击”变成“网页可触发的软件攻击”，说明 DRAM 微架构是信任根之外不可忽视的硬件漏洞面。
- **难度**：高 —— 需要 DRAM 地址映射、缓存与微架构知识。

Rowhammer.js 项目：首次展示用纯 JavaScript 在浏览器环境触发 DRAM Rowhammer 比特翻转，代码与论文链接。
