---
title: "Trezor: Bitcoin hardware wallet：把私钥关进硬件里的最早尝试（30C3）"
source: "30C3"
url: https://media.ccc.de/v/30C3_-_5545_-_en_-_saal_1_-_201312292200_-_trezor_bitcoin_hardware_wallet_-_pavol_stick_rusnak
published: 2013-12-29
fetched: 2026-12-26T02:01:10.748Z
category: "硬件钱包"
score: 0
keywords: []
sha256: d4043cb63a623e8ec0415e39e9e86a9816ddd6cc04b7c0f3d8b6376fc5770f0b
bytes: 612
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-26T10:01:11.203011+08:00
---

# Trezor: Bitcoin hardware wallet：把私钥关进硬件里的最早尝试（30C3）

> 来源：30C3 · 2013-12-29 · [原文](https://media.ccc.de/v/30C3_-_5545_-_en_-_saal_1_-_201312292200_-_trezor_bitcoin_hardware_wallet_-_pavol_stick_rusnak)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝硬件钱包的威胁模型：主机不可信，设备负责密钥保管与交易签名；但供应链、固件验证与物理访问仍是软肋。
- **价值**：硬件钱包研究的起点文献（2013）；要理解今天 Ledger/Trezor 的攻防，先看最初的安全模型。
- **难度**：中 —— 需要 Bitcoin 交易与基础硬件知识。

TREZOR 是一款 Bitcoin 硬件钱包。团队认为终端用户的电脑安全是阻碍比特币普及的主要问题之一，于是把私钥隔离到专用硬件中，并通过屏幕与按键完成签名确认。
