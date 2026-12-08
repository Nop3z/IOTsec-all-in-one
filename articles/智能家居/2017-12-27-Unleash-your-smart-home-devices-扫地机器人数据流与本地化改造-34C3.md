---
title: "Unleash your smart-home devices：扫地机器人数据流与本地化改造（34C3）"
source: "34C3"
url: https://media.ccc.de/v/34c3-9147-unleash_your_smart-home_devices_vacuum_cleaning_robot_hacking
published: 2017-12-27
fetched: 2026-12-08T02:03:27.080Z
category: "智能家居"
score: 0
keywords: []
sha256: 9d1bfb682431b274c4ebf695f4f97460be9a15655c6805c976a4f4d651041030
bytes: 1020
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-08T10:03:27.715137+08:00
---

# Unleash your smart-home devices：扫地机器人数据流与本地化改造（34C3）

> 来源：34C3 · 2017-12-27 · [原文](https://media.ccc.de/v/34c3-9147-unleash_your_smart-home_devices_vacuum_cleaning_robot_hacking)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝设备与厂商云之间的单向信任：数据全部加密上传，用户既看不到也无法替换，只能在设备侧夺取控制权。
- **价值**：扫地机器人研究的早期代表作，也是“本地化/自建云”思路的源头，对今天做智能家居脱云改造仍有参考价值。
- **难度**：高 —— 需要固件提取、流量分析与 ARM 逆向。

你想在自己的 IoT 设备上跑自己的云吗？想知道扫地机器人到底把哪些数据传给了厂商吗？为什么扫地机器人需要 tcpdump？演讲讨论现代 IoT 设备传感器多、算力强却全部直连厂商云并加密上传的问题，并给出拿回控制权的路径。
