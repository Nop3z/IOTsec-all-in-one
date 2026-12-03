---
title: "OWASP IoTGoat：故意留洞的 IoT 固件靶场"
source: "OWASP"
url: https://github.com/OWASP/IoTGoat
published: 2018-10-01
fetched: 2026-12-03T02:02:24.210Z
category: "虚拟机镜像"
score: 0
keywords: []
sha256: cd98e44c175f38fc676081fb23305eb84c46c1ef2d89ea6aa2c0e2944c00aa67
bytes: 582
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-03T10:02:24.641583+08:00
---

# OWASP IoTGoat：故意留洞的 IoT 固件靶场

> 来源：OWASP · 2018-10-01 · [原文](https://github.com/OWASP/IoTGoat)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：把“有靶可打”变成标准化：受控的固件镜像 + 已知漏洞清单，适合做教学与工具链验证。
- **价值**：自己找固件、自己搭环境成本很高；IoTGoat 提供合法且可复现的练习目标。
- **难度**：低-中 —— 装上就能打，适合入门与自动化工具测试。

IoTGoat 是 OWASP 维护的“故意不安全”的 IoT 固件项目：基于 OpenWrt 构建，内置弱口令、命令注入、信息泄露等典型漏洞，可用于练习固件提取、仿真与漏洞利用的完整流程。
