---
title: "An introduction to Firmware Analysis：拿得到、解得出、认得清（30C3）"
source: "30C3"
url: https://media.ccc.de/v/30C3_-_5477_-_en_-_saal_1_-_201312271245_-_an_introduction_to_firmware_analysis_-_stefan_widmann
published: 2013-12-27
fetched: 2026-12-25T02:03:18.920Z
category: "固件解密"
score: 0
keywords: []
sha256: 1232ad676e705e8dc8fb2cf9d9968c757b17660600c183e6d8f5c085617d9f80
bytes: 618
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-25T10:03:19.383138+08:00
---

# An introduction to Firmware Analysis：拿得到、解得出、认得清（30C3）

> 来源：30C3 · 2013-12-27 · [原文](https://media.ccc.de/v/30C3_-_5477_-_en_-_saal_1_-_201312271245_-_an_introduction_to_firmware_analysis_-_stefan_widmann)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面/方法＝从“拿到固件”开始：获取途径（下载/拆焊/OTA 嗅探）决定了能做什么样的分析。
- **价值**：2013 年最系统的固件分析入门，方法论至今适用；和仓库里的 Brushing Up、Binwalk 配套读。
- **难度**：低-中 —— 入门向，但需要基础工具。

固件分析入门：先讲怎么拿到二进制——从厂商下载、从可执行文件或存储芯片提取、甚至从升级过程或 CPU 内部内存里嗅探；然后介绍必要工具、如何判断处理器架构、以及定位关键代码的思路。
