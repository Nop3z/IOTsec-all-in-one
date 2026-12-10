---
title: "Automotive microcontrollers：安全 ≠ 功能安全（SHA2017）"
source: "SHA2017"
url: https://media.ccc.de/v/SHA2017-168-automotive_microcontrollers_safety_security
published: 2017-08-05
fetched: 2026-12-10T02:03:15.384Z
category: "车机"
score: 0
keywords: []
sha256: bef14ce6333559182d48a8dae72bdc9ec1bae89d1299ef6b570892ef251f9684
bytes: 993
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-10T10:03:15.947817+08:00
---

# Automotive microcontrollers：安全 ≠ 功能安全（SHA2017）

> 来源：SHA2017 · 2017-08-05 · [原文](https://media.ccc.de/v/SHA2017-168-automotive_microcontrollers_safety_security)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面下沉到 MCU：汽车 MCU 的调试接口、读保护与固件校验，往往按功能安全而非信息安全设计。
- **价值**：“Safety ≠ Security”是汽车安全最重要的认知转折之一；这篇把视角从车机/CAN 拉到芯片层。
- **难度**：高 —— 需要 MCU 架构、调试接口与固件分析。

从 Tesla Model S、Jeep Cherokee、三菱 Outlander、日产 Leaf 开始，被攻破的车型名单不断变长，安全已成为汽车行业的优先事项。但迄今多数研究集中在软件高层与 WiFi/蓝牙/USB/CAN 等接口；本演讲则尝试评估**最底层**的 MCU 安全，说明“功能安全”与“信息安全”并不是一回事。
