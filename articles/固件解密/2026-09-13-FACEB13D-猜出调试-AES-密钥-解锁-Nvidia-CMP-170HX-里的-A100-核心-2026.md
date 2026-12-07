---
title: "FACEB13D：猜出调试 AES 密钥，解锁 Nvidia CMP 170HX 里的 A100 核心（2026）"
source: "2026"
url: https://media.ccc.de/v/2026-757-faceb13d-exploit-liberating-the-a100-beast-inside-nvidia-s-cmp-170hx-e-waste
published: 2026-09-13
fetched: 2026-12-07T06:04:48.885Z
category: "固件解密"
score: 0
keywords: []
sha256: eb35f6a2b5ca99cca6beab2bd592e3c9ab4e73bf7b0e19ab2cc2d5864edeeb99
bytes: 1061
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-07T14:04:49.392108+08:00
---

# FACEB13D：猜出调试 AES 密钥，解锁 Nvidia CMP 170HX 里的 A100 核心（2026）

> 来源：2026 · 2026-09-13 · [原文](https://media.ccc.de/v/2026-757-faceb13d-exploit-liberating-the-a100-beast-inside-nvidia-s-cmp-170hx-e-waste)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：密钥恢复路线＝从固件/启动器里找调试密钥的生成规律（弱密钥/可猜），解密启动器 μcode 后再找漏洞做 ROP。
- **价值**：把“猜密钥 → 解固件 → 反汇编 → 找洞 → 解锁功能”的完整链条做通的稀有案例，是密钥恢复与固件解密的教科书级样本。
- **难度**：极高 —— 需要 GPU 固件架构（Falcon μcode）、AES 密钥推测与 ROP 利用。

研究者解锁了 CMP 170HX（A100 的阉割挖矿版）被限制的全部 200 TFLOPS 算力与 64GB HBM2e 显存。攻击基于**猜测调试用 AES 密钥**，并利用被解密、反汇编出的 booter_load（带溢出漏洞的 Falcon μcode 模块）构造 ROP 链与载荷。
