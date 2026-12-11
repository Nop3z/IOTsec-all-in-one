---
title: "MQTT：IoT 最主流的通信协议长什么样（FrOSCon 2018）"
source: "FrOSCon 2018"
url: https://media.ccc.de/v/froscon2018-2206-mqtt
published: 2018-08-26
fetched: 2026-12-11T02:03:45.454Z
category: "协议安全"
score: 0
keywords: []
sha256: 38d6c8a5ec14c2700c2b5f78d9c2ddc20f8871532dd2b2d58867aab6ed2afba4
bytes: 760
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-11T10:03:45.967486+08:00
---

# MQTT：IoT 最主流的通信协议长什么样（FrOSCon 2018）

> 来源：FrOSCon 2018 · 2018-08-26 · [原文](https://media.ccc.de/v/froscon2018-2206-mqtt)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝Broker 的认证与主题权限：默认配置常允许匿名连接与通配符订阅，等于全量数据泄露。
- **价值**：做 IoT 安全绕不开 MQTT；先理解正常行为，才能识别匿名访问、越权订阅这类经典问题。
- **难度**：低 —— 装上 mosquitto 即可实验。

MQTT 已成为 IoT 最重要的通信协议之一。演讲给出全面概览：MQTT 是什么、如何工作、有哪些实现，并用示例场景引导听众自己动手实验。
