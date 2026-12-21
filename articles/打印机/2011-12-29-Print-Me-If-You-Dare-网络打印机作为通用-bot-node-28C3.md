---
title: "Print Me If You Dare：网络打印机作为通用 bot-node（28C3）"
source: "28C3"
url: https://media.ccc.de/v/28c3-4780-en-print_me_if_you_dare
published: 2011-12-29
fetched: 2026-12-21T06:34:48.821Z
category: "打印机"
score: 0
keywords: []
sha256: 56c870fed6e3e980780dc1f2fd8fc0dd86bc4c3a8fe0d7dfabf5c1857f5353f8
bytes: 648
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-21T14:34:49.406294+08:00
---

# Print Me If You Dare：网络打印机作为通用 bot-node（28C3）

> 来源：28C3 · 2011-12-29 · [原文](https://media.ccc.de/v/28c3-4780-en-print_me_if_you_dare)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：攻击面＝打印机自带的“编程环境”与网络服务：固件可执行、可存文件、可发起网络请求。
- **价值**：把打印机从“外设”重新定义为“有网络能力的通用节点”的开创性演讲，直接影响后续十年打印机安全研究。
- **难度**：中高 —— 需要理解打印机语言与固件。

网络打印机是现代 IT 基础设施里无处不在的固定设备：待在敏感网段里却普遍缺乏安全防护，是价值极高的目标——不仅可用于操纵和窃取凭据、敏感文档，还能当作功能完整的通用 bot-node 使用。
