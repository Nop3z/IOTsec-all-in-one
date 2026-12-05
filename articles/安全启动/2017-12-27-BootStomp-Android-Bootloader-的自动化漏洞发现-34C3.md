---
title: "BootStomp：Android Bootloader 的自动化漏洞发现（34C3）"
source: "34C3"
url: https://media.ccc.de/v/34c3-9205-bootstomp_on_the_security_of_bootloaders_in_mobile_devices
published: 2017-12-27
fetched: 2026-12-05T02:02:11.028Z
category: "安全启动"
score: 0
keywords: []
sha256: 86d8726dfb289cda8f69ae5d66c4c0c1cd725cdabac604353c3f51febaebfa91
bytes: 663
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-05T10:02:11.588287+08:00
---

# BootStomp：Android Bootloader 的自动化漏洞发现（34C3）

> 来源：34C3 · 2017-12-27 · [原文](https://media.ccc.de/v/34c3-9205-bootstomp_on_the_security_of_bootloaders_in_mobile_devices)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：bootloader 解析的是攻击者可控的镜像与命令：用符号执行/污点分析对固件做自动化审计，能在无源码情况下找出校验绕过。
- **价值**：启动链是安全启动的根；这篇是把“启动链漏洞挖掘”工程化的代表作，方法可迁移到路由器/车机 bootloader。
- **难度**：高 —— 需要二进制分析、符号执行与 ARM 启动流程知识。

BootStomp 是自动发现 Android bootloader 漏洞的工具：能识别内存破坏类问题以及“解锁类”漏洞。评估中在 4 个不同 bootloader 里发现 6 个此前未知的漏洞，工具已开源。
