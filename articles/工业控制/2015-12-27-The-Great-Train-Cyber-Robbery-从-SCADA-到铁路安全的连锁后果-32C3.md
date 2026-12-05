---
title: "The Great Train Cyber Robbery：从 SCADA 到铁路安全的连锁后果（32C3）"
source: "32C3"
url: https://media.ccc.de/v/32c3-7490-the_great_train_cyber_robbery
published: 2015-12-27
fetched: 2026-12-05T02:02:11.028Z
category: "工业控制"
score: 0
keywords: []
sha256: dd8cff58c0ee9e0165b401652024d2115abdf39dc8b182b47432dc25e99d70e0
bytes: 629
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-05T10:02:11.588287+08:00
---

# The Great Train Cyber Robbery：从 SCADA 到铁路安全的连锁后果（32C3）

> 来源：32C3 · 2015-12-27 · [原文](https://media.ccc.de/v/32c3-7490-the_great_train_cyber_robbery)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：OT 系统的“故障安全”假设建立在系统未被恶意操控之上：一旦攻击者能改控制逻辑，安全设计反而可能被用来制造危险。
- **价值**：把“工控漏洞”与“人身安全后果”讲得最清楚的案例之一，适合作为 OT 风险评估的入门材料。
- **难度**：中高 —— 需要工控系统与铁路信号基础知识。

SCADA StrangeLove 团队多年研究工控漏洞，这次以铁路为例展示信息安全与工业安全之间的直接联系：几分钟拿到的 root 权限，足以让多年积累的故障安全设计归零。
