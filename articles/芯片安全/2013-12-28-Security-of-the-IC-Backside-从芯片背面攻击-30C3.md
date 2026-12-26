---
title: "Security of the IC Backside：从芯片背面攻击（30C3）"
source: "30C3"
url: https://media.ccc.de/v/30C3_-_5459_-__-_saal_1_-_201312282145_-_security_of_the_ic_backside_-_nedos
published: 2013-12-28
fetched: 2026-12-26T02:01:10.748Z
category: "芯片安全"
score: 0
keywords: []
sha256: ed888496a629aa7ccb7caf54f83a362f08d53298487526fc5160ac4a08435573
bytes: 672
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-26T10:01:11.203011+08:00
---

# Security of the IC Backside：从芯片背面攻击（30C3）

> 来源：30C3 · 2013-12-28 · [原文](https://media.ccc.de/v/30C3_-_5459_-__-_saal_1_-_201312282145_-_security_of_the_ic_backside_-_nedos)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝芯片背面（衬底）比正面更“好打”：通过背面开孔/激光/探针可绕过正面金属层的遮蔽读出密钥。
- **价值**：“信任根在芯片里”的极限在哪？这篇就是答案；与 Uncaging Microchips、开盖后分析一脉相承。
- **难度**：极高 —— 需要芯片开封、激光/探针台与光学设备。

在大多数安全方案的信任链里，总有一颗保存秘密的电子芯片：协议可以密码学安全，但最薄弱的环节是芯片本身。直接攻击芯片就能拿到未加密的秘密。演讲展示从 IC 背面（backside）做攻击的方法与结果。
