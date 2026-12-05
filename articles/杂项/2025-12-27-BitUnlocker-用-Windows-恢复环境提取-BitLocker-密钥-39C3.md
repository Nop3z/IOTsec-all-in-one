---
title: "BitUnlocker：用 Windows 恢复环境提取 BitLocker 密钥（39C3）"
source: "39C3"
url: https://media.ccc.de/v/39c3-bitunlocker-leveraging-windows-recovery-to-extract-bitlocker-secrets
published: 2025-12-27
fetched: 2026-12-05T02:02:11.028Z
category: "杂项"
score: 0
keywords: []
sha256: d8cb2543acc262d14da7ba14f51412b20109b5578815fbba1e8ef23558d2281b
bytes: 604
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-05T10:02:11.588287+08:00
---

# BitUnlocker：用 Windows 恢复环境提取 BitLocker 密钥（39C3）

> 来源：39C3 · 2025-12-27 · [原文](https://media.ccc.de/v/39c3-bitunlocker-leveraging-windows-recovery-to-extract-bitlocker-secrets)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝恢复分区与 WinRE：它在系统之外、权限极高，却常被忽略更新；拿到它就能接触解密所需的密钥材料。
- **价值**：BitLocker 是大量企业与移动设备的默认加密方案；这条链说明“磁盘加密”在物理接触场景下的实际边界。
- **难度**：高 —— 需要 Windows 内部机制、恢复环境与 TPM 知识。

对 Windows 恢复环境（WinRE）的深度漏洞研究：演讲给出研究方法、新发现的 0day，以及完整利用链——绕过 BitLocker 并提取全部受保护数据。
