---
title: "In Soviet Russia Smart Card Hacks You：智能卡驱动把攻击者送进系统（35C3）"
source: "35C3"
url: https://media.ccc.de/v/35c3-9346-in_soviet_russia_smart_card_hacks_you
published: 2018-12-29
fetched: 2026-12-12T02:02:32.702Z
category: "RFID"
score: 0
keywords: []
sha256: 25d6f9a3d9557b1ad1b7ae677bddbc1f5ee53073d41d74f9f052b553a97de0cb
bytes: 924
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-12T10:02:33.134355+08:00
---

# In Soviet Russia Smart Card Hacks You：智能卡驱动把攻击者送进系统（35C3）

> 来源：35C3 · 2018-12-29 · [原文](https://media.ccc.de/v/35c3-9346-in_soviet_russia_smart_card_hacks_you)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝主机侧智能卡驱动：它信任卡返回的数据，恶意卡可以驱动越界写入/代码执行。
- **价值**：把 RFID 攻击从“读卡/克隆”升级到“打主机”，是很少被讨论的一层；对门禁终端、POS、USB 读卡器都适用。
- **难度**：极高 —— 需要驱动逆向、恶意卡固件与内核利用。

间谍电影里“插入一张神奇智能卡，屏幕就解锁了”——我们以为这是笑话，但它确实可能。智能卡开发者默认“卡是安全可信的”，演讲展示当这个假设被打破时，攻击者如何借驱动进入系统。
