---
title: "eMMC hacking：从一颗坏掉的 Galaxy S3 到芯片内代码执行（34C3）"
source: "34C3"
url: https://media.ccc.de/v/34c3-8784-emmc_hacking_or_how_i_fixed_long-dead_galaxy_s3_phones
published: 2017-12-27
fetched: 2026-12-05T02:02:11.028Z
category: "芯片安全"
score: 0
keywords: []
sha256: 900138585ffae7fb9e85ebce1ef90b59e7df30d6aae438f3e3a9b784cac152cc
bytes: 638
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-05T10:02:11.588287+08:00
---

# eMMC hacking：从一颗坏掉的 Galaxy S3 到芯片内代码执行（34C3）

> 来源：34C3 · 2017-12-27 · [原文](https://media.ccc.de/v/34c3-8784-emmc_hacking_or_how_i_fixed_long-dead_galaxy_s3_phones)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：eMMC 不是“哑存储”：内部有带固件的控制器，且它直接读写你的数据；控制它等于控制设备的数据通路。
- **价值**：存储控制器长期被当作黑盒，这篇完整的逆向与利用过程极少见；对手机、车机、IoT 的存储安全都有直接意义。
- **难度**：极高 —— 需要芯片级调试、固件提取与专有架构逆向。

从三星 Galaxy S3 因 eMMC 固件 bug 大批变砖说起，演讲者一步步确认芯片内部有固件、把它提取出来，最终在 eMMC 控制器上实现代码执行——影响面覆盖海量设备。
