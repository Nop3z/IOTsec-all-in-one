---
title: "OwnStar：MITM 拦截 OnStar RemoteLink，定位/解锁/启动通用汽车（2015）"
source: "Samy Kamkar"
url: https://samy.pl/ownstar/
published: 2015-01-01
fetched: 2026-12-24T10:02:31.858912+08:00
category: "车机"
score: 0
keywords: []
sha256: 70527f97e695a847a4d3812e106583cce6d2fd24513560b2d7600f2ddccf4d20
bytes: 830
truncated: false
body_mode: meta
kind: practical
status: published
published_at: 2026-12-24T10:03:40.485795+08:00
---

# OwnStar：MITM 拦截 OnStar RemoteLink，定位/解锁/启动通用汽车（2015）

> 来源：Samy Kamkar · 2015-01-01 · [原文](https://samy.pl/ownstar/)
> 归档用于安全研究参考；版权归原作者所有。

> ⚠️ 本条为「元数据 + 摘要」归档（论文/PDF/前端渲染页面），完整内容请读原文。

## 收录理由

- **核心**：OwnStar 是个放在车顶的 Wi-Fi 钓鱼/中间人小装置：当车主用 OnStar RemoteLink 手机 App 操作车辆时，它截获登录凭据与会话，从而远程定位、解锁、启动通用汽车。
- **价值**：联网汽车最早一批远程控制 App 的真实攻击：T-Box/云 API 的认证与会话管理就是攻击面；厂商最终修复了它。
- **难度**：中高 —— 需要 Wi-Fi 中间人与移动 App/API 分析。


