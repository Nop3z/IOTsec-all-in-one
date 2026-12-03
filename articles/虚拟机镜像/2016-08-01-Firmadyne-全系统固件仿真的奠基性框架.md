---
title: "Firmadyne：全系统固件仿真的奠基性框架"
source: "Firmadyne"
url: https://github.com/firmadyne/firmadyne
published: 2016-08-01
fetched: 2026-12-03T02:02:24.210Z
category: "虚拟机镜像"
score: 0
keywords: []
sha256: 984ea52a67f9de2db69452f50dfe6abed799144368de005b68ab9332ac891283
bytes: 650
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-03T10:02:24.641583+08:00
---

# Firmadyne：全系统固件仿真的奠基性框架

> 来源：Firmadyne · 2016-08-01 · [原文](https://github.com/firmadyne/firmadyne)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：思路是“尽可能恢复到能启动”：提取内核与 rootfs → 修补 init/网络配置 → 在 QEMU 中跑起用户态服务。
- **价值**：后续绝大多数 IoT 动态分析工具（FAT、FirmAE 等）都建立在它的思路上，理解它是这一领域的必修课。
- **难度**：高 —— 老旧依赖多，建议在 Docker 中运行。

Firmadyne 是最早把 Linux 固件自动解包、打补丁并在 QEMU 中全系统仿真的框架之一：自动识别内核/文件系统、注入 NVRAM 与启动脚本补丁，让 Web 管理面可以在仿真环境中跑起来，从而支持动态测试。
