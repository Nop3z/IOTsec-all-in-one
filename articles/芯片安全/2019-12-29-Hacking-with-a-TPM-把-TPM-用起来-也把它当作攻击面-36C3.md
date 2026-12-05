---
title: "Hacking (with) a TPM：把 TPM 用起来（也把它当作攻击面）（36C3）"
source: "36C3"
url: https://media.ccc.de/v/36c3-10564-hacking_with_a_tpm
published: 2019-12-29
fetched: 2026-12-05T02:02:11.028Z
category: "芯片安全"
score: 0
keywords: []
sha256: 8252f9912e529333b921419486d5dba2fd32116ce1038fbfc60ffde850d56f0f
bytes: 613
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-05T10:02:11.588287+08:00
---

# Hacking (with) a TPM：把 TPM 用起来（也把它当作攻击面）（36C3）

> 来源：36C3 · 2019-12-29 · [原文](https://media.ccc.de/v/36c3-10564-hacking_with_a_tpm)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：TPM 的价值在“密钥不出芯片 + 启动度量”，但它的接口、授权与 PCR 策略配置错误会直接削弱整条信任链。
- **价值**：做设备信任根评估必须懂 TPM 的用法与误用；这篇是少见的“既教你怎么用、也提醒你怎么被坑”的材料。
- **难度**：中高 —— 需要 TPM 2.0 概念与 Linux 集成知识。

TPM 如今几乎在所有消费级设备里，但日常真正用起来的人很少。演讲介绍 OpenSUSE 生态里如何用 TPM 做密钥与启动度量，同时讨论 TPM 本身作为攻击面的问题。
