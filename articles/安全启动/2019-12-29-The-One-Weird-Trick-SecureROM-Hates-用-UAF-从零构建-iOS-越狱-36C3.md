---
title: "The One Weird Trick SecureROM Hates：用 UAF 从零构建 iOS 越狱（36C3）"
source: "36C3"
url: https://media.ccc.de/v/36c3-11238-the_one_weird_trick_securerom_hates
published: 2019-12-29
fetched: 2026-12-07T06:04:48.885Z
category: "安全启动"
score: 0
keywords: []
sha256: ca1d884da06fed59bdaa215e6073da93b24ec311d2fa18f5b080fcb57609e354
bytes: 987
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-07T14:04:49.392108+08:00
---

# The One Weird Trick SecureROM Hates：用 UAF 从零构建 iOS 越狱（36C3）

> 来源：36C3 · 2019-12-29 · [原文](https://media.ccc.de/v/36c3-11238-the_one_weird_trick_securerom_hates)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：SecureROM 是启动链最前端、烧死在芯片里的代码：一旦它可被利用，任何上层安全机制（签名、加密、升级校验）都失去意义。
- **价值**：“不可修复的启动链漏洞”的标志性案例，也是理解硬件信任根（尤其 eFuse/BootROM）的必修课。
- **难度**：极高 —— 需要 ARM64 逆向、USB DFU 协议与利用开发。

checkm8 是存在于数亿台 iPhone 的 SecureROM 中的不可修复漏洞——它是 Apple 安全启动模型的关键组件，可让研究者和越狱者完全控制应用处理器的执行。演讲详细讲解如何利用 SecureROM 里的 use-after-free，从最底层一步步构建 iOS 越狱。
