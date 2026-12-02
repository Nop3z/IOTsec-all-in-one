---
title: "拆开单反：逆向 Canon EOS 5D Mark II 的图像传感器（gpn23）"
source: "GPN 2023"
url: https://media.ccc.de/v/gpn23-315--you-press-the-button-we-do-the-rest-exploring-the-material-basis-of-digital-photography-by-reverse-engineering-the-image-sensor-of-the-canon-eos-5d-mark-ii-camera
published: 2025-06-21
fetched: 2026-12-02T02:02:55.014Z
category: "摄像头"
score: 0
keywords: []
sha256: ca26222e0078b5bea8434064328d64a3f06558db2f54756a0b8287fcd2973036
bytes: 625
truncated: false
body_mode: notes
kind: practical
status: published
published_at: 2026-12-02T10:02:55.516498+08:00
---

# 拆开单反：逆向 Canon EOS 5D Mark II 的图像传感器（gpn23）

> 来源：GPN 2023 · 2025-06-21 · [原文](https://media.ccc.de/v/gpn23-315--you-press-the-button-we-do-the-rest-exploring-the-material-basis-of-digital-photography-by-reverse-engineering-the-image-sensor-of-the-canon-eos-5d-mark-ii-camera)
> 归档用于安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：图像传感器是带私有接口与寄存器的芯片：逆向它就能绕过厂商固件，直接控制曝光与读出。
- **价值**：把“相机 = 黑盒”变成可编程硬件，对做视觉硬件安全、传感器指纹与对抗样本研究的团队很有价值。
- **难度**：极高 —— 需要拆机、高速信号测量与接口逆向。

数字相机在使用中是黑盒（“你按快门，剩下的交给我们”）。这个媒介考古项目拆开一台市售单反做案例：取出图像传感器、逆向其接口，并在它周围搭建一套全新的相机装置。
