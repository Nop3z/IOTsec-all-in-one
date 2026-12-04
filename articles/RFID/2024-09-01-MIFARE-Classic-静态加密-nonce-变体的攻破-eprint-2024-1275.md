---
title: "MIFARE Classic 静态加密 nonce 变体的攻破（eprint 2024/1275）"
source: "IACR ePrint 2024/1275"
url: https://eprint.iacr.org/2024/1275
published: 2024-09-01
fetched: 2026-12-04T02:01:04.547Z
category: "RFID"
score: 0
keywords: []
sha256: 05cc09a0967096de25eb2d893a2d865602f3c301178eed7e0c28e69f05f8d8f7
bytes: 596
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-04T10:01:05.002645+08:00
---

# MIFARE Classic 静态加密 nonce 变体的攻破（eprint 2024/1275）

> 来源：IACR ePrint 2024/1275 · 2024-09-01 · [原文](https://eprint.iacr.org/2024/1275)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：协议安全性依赖 nonce 新鲜度：一旦 nonce 可预测/复用，原本需要在线交互的认证就可被离线分析。
- **价值**：很多人以为 MIFARE Classic 的变体已经修好；这篇证明“改一点实现”不等于修好设计缺陷。
- **难度**：高 —— 需要理解 Crypto-1 认证流程与密码分析。

MIFARE Classic 的部分变体使用“静态加密 nonce”，破坏了原协议中 nonce 随机性带来的保护；论文给出针对该变体的密钥恢复方法，说明所谓“加固版”MIFARE 仍可被攻破。
