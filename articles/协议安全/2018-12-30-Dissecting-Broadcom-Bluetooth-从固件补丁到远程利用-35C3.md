---
title: "Dissecting Broadcom Bluetooth：从固件补丁到远程利用（35C3）"
source: "35C3"
url: https://media.ccc.de/v/35c3-9498-dissecting_broadcom_bluetooth
published: 2018-12-30
fetched: 2026-12-01T02:02:39.410Z
category: "协议安全"
score: 0
keywords: []
sha256: d9f7b65b9d42d7198b02dcd731d011d8c90f1da5b198018fc04fa8daae99d8de
bytes: 679
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-01T10:02:39.843568+08:00
---

# Dissecting Broadcom Bluetooth：从固件补丁到远程利用（35C3）

> 来源：35C3 · 2018-12-30 · [原文](https://media.ccc.de/v/35c3-9498-dissecting_broadcom_bluetooth)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：蓝牙控制器固件与主机操作系统是两套系统：固件更新机制可写，就等于拿到了链路层以下的可编程权限。
- **价值**：蓝牙安全研究的标志性工作（InternalBlue 生态），把“改固件”与“远程利用”连成一条线，对做无线设备评估很有参考价值。
- **难度**：极高 —— 需要固件逆向、蓝牙链路层协议与利用开发。

Nexus 5/6P、树莓派 3/3+ 等设备上的 Broadcom 蓝牙固件共享同一套更新机制，因此可以本地修改固件。研究者在 InternalBlue 框架基础上更进一步，演示了针对 Broadcom 固件的远程利用。
