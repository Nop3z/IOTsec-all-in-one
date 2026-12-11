---
title: "ICS stands for Insecure Control Systems：Pwn2Own Miami 五个 ICS 0day（mch2022）"
source: "mch2022"
url: https://media.ccc.de/v/mch2022-294-ics-stands-for-insecure-control-systems
published: 2022-07-23
fetched: 2026-12-11T02:03:45.454Z
category: "工业控制"
score: 0
keywords: []
sha256: b6b5682fb20b536135bf479fcd20c12ed99aa8b3b9ad3cb574e674c610095a3c
bytes: 830
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-11T10:03:45.967486+08:00
---

# ICS stands for Insecure Control Systems：Pwn2Own Miami 五个 ICS 0day（mch2022）

> 来源：mch2022 · 2022-07-23 · [原文](https://media.ccc.de/v/mch2022-294-ics-stands-for-insecure-control-systems)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝SCADA/HMI 软件：它们运行在 Windows/工控机上，却掌握工艺流程，是 OT 里最“IT 化”的薄弱层。
- **价值**：少见的 ICS 漏洞竞赛完整复盘，含 0day 细节，对工控软件安全评估极具参考价值。
- **难度**：高 —— 需要工控软件逆向与漏洞利用能力。

团队在 Pwn2Own Miami 上演示了针对 ICS 常用软件的五个 0day 攻击并夺冠；目标覆盖从 SCADA 到 HMI 的系统。演讲分享比赛细节与这些漏洞的技术内幕。
