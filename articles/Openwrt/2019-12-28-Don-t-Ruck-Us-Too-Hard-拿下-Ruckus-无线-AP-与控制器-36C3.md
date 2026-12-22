---
title: "Don't Ruck Us Too Hard：拿下 Ruckus 无线 AP 与控制器（36C3）"
source: "36C3"
url: https://media.ccc.de/v/36c3-10816-don_t_ruck_us_too_hard_-_owning_ruckus_ap_devices
published: 2019-12-28
fetched: 2026-12-22T02:04:10.426Z
category: "Openwrt"
score: 0
keywords: []
sha256: e795fafa3abbd8f9eade6ac35a58a8dc3e97b79fd781b38ab46404dfd9a01e37
bytes: 626
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-22T10:04:10.842104+08:00
---

# Don't Ruck Us Too Hard：拿下 Ruckus 无线 AP 与控制器（36C3）

> 来源：36C3 · 2019-12-28 · [原文](https://media.ccc.de/v/36c3-10816-don_t_ruck_us_too_hard_-_owning_ruckus_ap_devices)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝AP 与无线控制器的管理面：从信息泄露起步串成 pre-auth RCE，证据是 3 条独立利用链。
- **价值**：企业级 AP/控制器是校园与办公网的核心；这类“从信息泄露到未认证 RCE”的完整链路研究很少公开。
- **难度**：极高 —— 需要嵌入式 Web 逆向、协议与利用链开发。

Ruckus Networks 销售有线/无线网络设备与软件。演讲介绍对对 Ruckus 接入点与 WiFi 控制器的漏洞研究，成果是 3 个不同的**未认证远程代码执行**；利用链用到信息泄露等多种缺陷。
