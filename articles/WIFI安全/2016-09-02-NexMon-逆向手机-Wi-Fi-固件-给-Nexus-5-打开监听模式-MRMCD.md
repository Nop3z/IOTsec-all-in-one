---
title: "NexMon：逆向手机 Wi-Fi 固件，给 Nexus 5 打开监听模式（MRMCD）"
source: "MRMCD 2016"
url: https://media.ccc.de/v/MRMCD16-7748-nexmon_-_make_wi-fi_hacking_on_smartphones_great_again
published: 2016-09-02
fetched: 2026-12-01T02:02:39.410Z
category: "WIFI安全"
score: 0
keywords: []
sha256: e70e1944ecfbc95e209c1d5bab0a33c0896a1a2da5772d614c09ef36b67b3e81
bytes: 586
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-01T10:02:39.843568+08:00
---

# NexMon：逆向手机 Wi-Fi 固件，给 Nexus 5 打开监听模式（MRMCD）

> 来源：MRMCD 2016 · 2016-09-02 · [原文](https://media.ccc.de/v/MRMCD16-7748-nexmon_-_make_wi-fi_hacking_on_smartphones_great_again)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：Wi-Fi 芯片固件（Broadcom/Cypress）可被补丁改写，从而获得监听、注入等主机侧不支持的能力。
- **价值**：NexMon 是移动 Wi-Fi 研究的基础设施，后续大量 802.11 研究都基于它；对理解“无线芯片固件是攻击面也是工具”很有帮助。
- **难度**：高 —— 需要 ARM 固件逆向与射频知识。

研究团队逆向 Google Nexus 5 所用 Wi-Fi 芯片的固件，修改其功能，并据此在 Nexus 5 上启用了监听模式——让手机本身成为可编程的无线研究平台。
