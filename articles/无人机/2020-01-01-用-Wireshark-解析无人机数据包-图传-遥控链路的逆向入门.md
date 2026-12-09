---
title: "用 Wireshark 解析无人机数据包：图传/遥控链路的逆向入门"
source: "HackerNoon"
url: https://hackernoon.com/lang/zh/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8%E6%95%B0%E6%8D%AE%E5%8C%85%E8%A7%A3%E5%89%96%E4%BD%BF%E7%94%A8-wireshark-%E5%AF%B9%E6%97%A0%E4%BA%BA%E6%9C%BA%E8%BF%9B%E8%A1%8C%E9%80%86%E5%90%91%E5%B7%A5%E7%A8%8B
published: 2020-01-01
fetched: 2026-12-09T10:03:35.041822+08:00
category: "无人机"
score: 0
keywords: []
sha256: 9995d12c879d9ab31caa57624c64bd43c03f5b51df370a2f02e77d1682e4e76a
bytes: 880
truncated: false
body_mode: meta
kind: practical
status: published
published_at: 2026-12-09T10:11:07.437288+08:00
---

# 用 Wireshark 解析无人机数据包：图传/遥控链路的逆向入门

> 来源：HackerNoon · 2020-01-01 · [原文](https://hackernoon.com/lang/zh/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8%E6%95%B0%E6%8D%AE%E5%8C%85%E8%A7%A3%E5%89%96%E4%BD%BF%E7%94%A8-wireshark-%E5%AF%B9%E6%97%A0%E4%BA%BA%E6%9C%BA%E8%BF%9B%E8%A1%8C%E9%80%86%E5%90%91%E5%B7%A5%E7%A8%8B)
> 归档用于安全研究参考；版权归原作者所有。

> ⚠️ 本条为「元数据 + 摘要」归档（论文/PDF/前端渲染页面），完整内容请读原文。

## 收录理由

- **核心**：以抓包为入口解析无人机通信：从空口流量中识别协议、还原数据结构，是链路层逆向的第一步。
- **价值**：把“无人机通信怎么分析”落到可操作的工具流程，适合动手起步。
- **难度**：中 —— 需要抓包与协议分析基础。


