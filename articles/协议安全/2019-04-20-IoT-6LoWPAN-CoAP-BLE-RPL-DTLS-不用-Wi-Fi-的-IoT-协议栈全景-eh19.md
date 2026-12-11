---
title: "IoT – 6LoWPAN, CoAP, BLE, RPL, DTLS：不用 Wi-Fi 的 IoT 协议栈全景（eh19）"
source: "eh19"
url: https://media.ccc.de/v/eh19-163-iot-6lowpan-coap-ble-rpl-dtls
published: 2019-04-20
fetched: 2026-12-11T02:03:45.454Z
category: "协议安全"
score: 0
keywords: []
sha256: cf586a6e0862e81485ec2942cf96293be9ce39c6b11cb6186cf1a0159a938892
bytes: 856
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-11T10:03:45.967486+08:00
---

# IoT – 6LoWPAN, CoAP, BLE, RPL, DTLS：不用 Wi-Fi 的 IoT 协议栈全景（eh19）

> 来源：eh19 · 2019-04-20 · [原文](https://media.ccc.de/v/eh19-163-iot-6lowpan-coap-ble-rpl-dtls)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝低功耗协议栈的每一层：6LoWPAN 分片、CoAP 的 UDP 语义、RPL 路由与 DTLS 的密钥协商各有弱点。
- **价值**：理解 Thread/Matter 与工业传感网底层的基础；这些协议在嵌入式设备里无处不在，但很少被系统讲解。
- **难度**：中高 —— 需要网络协议基础。

很多人口中的 IoT 就等于 Wi-Fi，但 IETF 十余年来一直在推进一整套低功耗标准协议：6LoWPAN、CoAP、RPL、DTLS 等。演讲梳理这套“非 Wi-Fi”协议栈，以及它们各自的设计取舍。
