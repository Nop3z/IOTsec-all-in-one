---
title: "Hacking the Aeotec Smart Hub：加密 Flash、Secure Boot 与密钥恢复（why2025）"
source: "why2025"
url: https://media.ccc.de/v/why2025-101-hacking-the-aeotec-smart-hub-the-little-hub-that-could
published: 2025-08-11
fetched: 2026-12-08T02:03:27.080Z
category: "智能家居"
score: 0
keywords: []
sha256: dd430f60ce061d5cc551313ba8c085a26bca3f4b44b9fc7c7ff04bf28c0203ab
bytes: 983
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-08T10:03:27.715137+08:00
---

# Hacking the Aeotec Smart Hub：加密 Flash、Secure Boot 与密钥恢复（why2025）

> 来源：why2025 · 2025-08-11 · [原文](https://media.ccc.de/v/why2025-101-hacking-the-aeotec-smart-hub-the-little-hub-that-could)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：密钥恢复路线＝改板取加密 flash → 找 secure boot 校验缺陷 → 用它反推/绕过获取解密密钥。
- **价值**：2025 年最新的智能家居中枢攻破实录，把“加密固件怎么解”这条路走通了，和固件解密专题高度互补。
- **难度**：极高 —— 需要硬件改板、flash dump、secure boot 分析与密钥恢复。

Pwn2Own Ireland 的智能家居新目标 Aeotec Smart Hub：团队本以为很容易，结果拿固件远比预想困难——先要改板子 dump 加密 flash，再利用一个 secure boot 缺陷取得解密密钥；整个过程耗时太久，以至于没时间继续后面的利用。
