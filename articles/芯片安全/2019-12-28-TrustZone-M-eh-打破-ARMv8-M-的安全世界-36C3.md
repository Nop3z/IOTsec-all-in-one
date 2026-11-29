---
title: "TrustZone-M(eh)：打破 ARMv8-M 的安全世界（36C3）"
source: "36C3"
url: https://media.ccc.de/v/36c3-10859-trustzone-m_eh_breaking_armv8-m_s_security
published: 2019-12-28
fetched: 2026-11-29T02:01:29.393Z
category: "芯片安全"
score: 0
keywords: []
sha256: a6864ef52a4b8d6b08191b5b5bf7841d554e723f6248b63292d88afafaad48e3
bytes: 708
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-11-29T10:01:29.817672+08:00
---

# TrustZone-M(eh)：打破 ARMv8-M 的安全世界（36C3）

> 来源：36C3 · 2019-12-28 · [原文](https://media.ccc.de/v/36c3-10859-trustzone-m_eh_breaking_armv8-m_s_security)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：MCU 上的 TrustZone-M 把安全/非安全世界隔离，但配置错误（SAU/MPU 设置、调试口、启动流程）就能让隔离失效。
- **价值**：直接针对 Cortex-M 的 TrustZone，是 IoT 芯片安全评估最贴近的一课——很多厂商以为“有 TrustZone 就安全”。
- **难度**：高 —— 需要 Cortex-M 架构、调试接口与故障注入手段。

现代嵌入式设备里有大量需要保护的东西（加密密钥、Wi-Fi 密码、车机 ECU 代码完整性），厂商常依赖最新处理器的安全特性：读保护、加密存储、安全启动，以及 ARMv8-M 的 TrustZone-M。演讲展示这些防护如何被逐层打破。
