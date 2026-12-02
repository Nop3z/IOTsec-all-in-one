---
title: "libobscura: Cameras are difficult：自己写一套摄像头软件栈（38C3）"
source: "38C3"
url: https://media.ccc.de/v/38c3-libobscura-cameras-are-difficult
published: 2024-12-27
fetched: 2026-12-02T02:02:55.014Z
category: "摄像头"
score: 0
keywords: []
sha256: 4e7af4d88e6b420de063ec504c901eb8a5b8ca48210f3c4e843554fe6c4c4436
bytes: 654
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-02T10:02:55.516498+08:00
---

# libobscura: Cameras are difficult：自己写一套摄像头软件栈（38C3）

> 来源：38C3 · 2024-12-27 · [原文](https://media.ccc.de/v/38c3-libobscura-cameras-are-difficult)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：摄像头安全与隐私的根源在软件栈：从 V4L2 到 ISP 的多层抽象，决定了谁能看到原始数据、谁能关掉摄像头。
- **价值**：理解摄像头软件栈是评估“摄像头是否真被关掉”“画面是否被预处理/上传”的基础，比单点漏洞更根本。
- **难度**：中高 —— 需要 Linux 摄像头子系统（V4L2/ISP）知识。

作者在 Librem 5 项目里写了约 70% 的摄像头软件栈，又觉得 libcamera 太难用，于是尝试自己实现一套面向 Video4Linux 的“傻瓜式”拍照 API（libobscura），探讨摄像头栈到底该长什么样。
