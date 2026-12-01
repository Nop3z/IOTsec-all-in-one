---
title: "No PoC? No Fix!：蓝牙安全里的一段糟心事（DiVOC）"
source: "DiVOC 2020"
url: https://media.ccc.de/v/DiVOC-7-no_poc_no_fix_a_sad_story_about_bluetooth_security
published: 2020-04-11
fetched: 2026-12-01T02:02:39.410Z
category: "协议安全"
score: 0
keywords: []
sha256: 898917ce969eb4973738a84348d6dc194c642e9eee0163f364e1e43a29ed59d6
bytes: 656
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-01T10:02:39.843568+08:00
---

# No PoC? No Fix!：蓝牙安全里的一段糟心事（DiVOC）

> 来源：DiVOC 2020 · 2020-04-11 · [原文](https://media.ccc.de/v/DiVOC-7-no_poc_no_fix_a_sad_story_about_bluetooth_security)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：无线漏洞的难点常不在挖掘，而在跨厂商、跨芯片的修复责任：固件闭源、更新链长、用户无法自行打补丁。
- **价值**：理解“为什么很多蓝牙漏洞长期不修”的一手叙述，对评估设备安全生命周期很现实。
- **难度**：中 —— 叙事型，但需要蓝牙协议基础。

“不过是蓝牙栈里一个坏掉的 memcpy，真的需要修吗？”蓝牙是数十亿设备的核心技术，也是攻击者的重点目标；研究者花了大量精力逆向 Broadcom/Cypress 控制器（InternalBlue），却在漏洞修复与披露上遭遇现实阻力。
