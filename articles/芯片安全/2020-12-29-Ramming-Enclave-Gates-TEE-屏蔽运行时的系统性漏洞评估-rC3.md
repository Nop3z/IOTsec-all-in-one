---
title: "Ramming Enclave Gates：TEE 屏蔽运行时的系统性漏洞评估（rC3）"
source: "rC3 2020"
url: https://media.ccc.de/v/rc3-11366-ramming_enclave_gates_a_systematic_vulnerability_assessment_of_tee_shielding_runtimes
published: 2020-12-29
fetched: 2026-11-29T02:01:29.393Z
category: "芯片安全"
score: 0
keywords: []
sha256: c3656d5bdc7d69f9732e08860efc14a7e81399577de3b383ba7fffb42f5767b8
bytes: 628
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-11-29T10:01:29.817672+08:00
---

# Ramming Enclave Gates：TEE 屏蔽运行时的系统性漏洞评估（rC3）

> 来源：rC3 2020 · 2020-12-29 · [原文](https://media.ccc.de/v/rc3-11366-ramming_enclave_gates_a_systematic_vulnerability_assessment_of_tee_shielding_runtimes)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：大多数 SGX 漏洞不在硬件，而在“屏蔽运行时”对不可信输入的假设：边界检查、指针校验、错误处理都可能失守。
- **价值**：把“TEE 应用怎么写才安全”变成可检查的分类法，对写 enclave/TA 的开发者极其实用。
- **难度**：高 —— 需要 SGX 编程模型与安全代码审计经验。

对 TEE 屏蔽运行时（shielding runtime）做两年多的系统性安全分析，最终在企业级 Intel SGX enclave SDK 中拿到 7 个 CVE；首次提出按 ABI/API 两个层级、11 个类别来推理 enclave 的屏蔽责任。
