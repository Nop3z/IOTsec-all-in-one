---
title: "Ladeinfrastruktur für Elektroautos：充电基础设施扩张与安全缺失（34C3）"
source: "34C3"
url: https://media.ccc.de/v/34c3-9092-ladeinfrastruktur_fur_elektroautos_ausbau_statt_sicherheit
published: 2017-12-27
fetched: 2026-12-21T06:34:48.821Z
category: "充电桩"
score: 0
keywords: []
sha256: 412f6ee4fe20eeeff009fa76133d1b0c47343f5783bbaf3fafbb247b360de76f
bytes: 610
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-21T14:34:49.406294+08:00
---

# Ladeinfrastruktur für Elektroautos：充电基础设施扩张与安全缺失（34C3）

> 来源：34C3 · 2017-12-27 · [原文](https://media.ccc.de/v/34c3-9092-ladeinfrastruktur_fur_elektroautos_ausbau_statt_sicherheit)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝充电桩物理篡改 + 支付协议 + 可复制的 RFID 卡：三套体系各自都不安全。
- **价值**：充电桩安全问题的早期系统性拆解，覆盖面广（设备/支付/认证），适合作为威胁建模起点。
- **难度**：中 —— 需要支付/认证与设备基础。

我们正在用电动车拯救气候，并大规模扩建充电基础设施；但这也暴露出各个层面的弱点：从充电桩缺乏防篡改保护，到支付协议天生不安全、支付卡可被复制。充电桩厂商与运营方把客户晾在了雨里。
