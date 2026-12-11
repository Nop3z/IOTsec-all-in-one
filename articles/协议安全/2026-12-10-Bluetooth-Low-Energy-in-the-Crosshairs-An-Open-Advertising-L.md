---
title: "Bluetooth Low Energy in the Crosshairs: An Open Advertising-Layer Dataset and Lessons Learned from Spam Attack Analysis"
source: "arXiv cs.CR"
url: https://arxiv.org/abs/2612.15408
published: 2026-12-10
fetched: 2026-12-11T10:00:23.195682+08:00
category: "协议安全"
score: 5.9
keywords: ["iot", "bluetooth", "ble"]
sha256: 4d30c74f357c4593997649bacaef01617dd788344c42b3ec0723956d381e7408
bytes: 7026
truncated: false
body_mode: fulltext
kind: theory
status: published
published_at: 2026-12-11T10:10:45.909274+08:00
---

# Bluetooth Low Energy in the Crosshairs: An Open Advertising-Layer Dataset and Lessons Learned from Spam Attack Analysis

> 来源：arXiv cs.CR · 2026-12-10 · [原文](https://arxiv.org/abs/2612.15408)
> 自动抓取快照，仅供安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：开源一个 BLE 广播层（advertising layer）数据集，并基于它分析蓝牙垃圾广告/骚扰攻击（spam attack）的特征与教训。
- **价值**：BLE 广播层是无需配对即可触达的攻击面（垃圾广告、仿冒设备、追踪），公开数据集很少，便于复现与做检测。
- **难度**：中 —— 需要 BLE 抓包与分析基础。

rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#" xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:trackback="http://madskills.com/public/xml/rss/module/trackback/"> <rdf:Description rdf:about="/abs/2612.15408" dc:identifier="/abs/2612.15408" dc:title="Bluetooth Low Energy in the Crosshairs: An Open Advertising-Layer Dataset and Lessons Learned from Spam Attack Analysis" trackback:ping="/trackback/2612.15408" /> </rdf:RDF>

# Computer Science > Cryptography and Security

arXiv:2612.15408 (cs)

[Submitted on 9 Dec 2026]

# Title: Bluetooth Low Energy in the Crosshairs: An Open Advertising-Layer Dataset and Lessons Learned from Spam Attack Analysis

Authors:Adalynn Martinez, Usman Rauf, Fadi Mohsen

View a PDF of the paper titled Bluetooth Low Energy in the Crosshairs: An Open Advertising-Layer Dataset and Lessons Learned from Spam Attack Analysis, by Adalynn Martinez and 2 other authors

 View PDF HTML (experimental)

> Abstract:Bluetooth Low Energy (BLE) advertising enables billions of phones, wearable, and Internet of Things (IoT) devices to send out announcements without pairing, yet nothing in these advertisements is authenticated. Low-cost tools such as the Flipper Zero have turned this feature into a practical attack surface. Forged advertisements can flood the advertising channels and trigger unsolicited pairing pop-ups on nearby phones and laptops, consuming bandwidth for real advertisements and battery resources. Detecting such attacks requires data that preserve the advertising layer stats during/after capture, whereas the most public BLE datasets record only signal strength, aggregated statistics, or application-layer stats. This article first explains how BLE advertising works and how attackers can use the advertising feature to launch spam attacks. Second, it compares six public BLE datasets and highlights the gaps that need to be addressed. Third, it presents an open dataset of more than 5.7 million raw advertisement packets captured using a heterogeneous testbed under benign conditions and under spam attacks at various (20 \, ms and 100 \, ms intervals) settings. Finally, it discusses the lessons learned throughout the process and open challenges for advertising-layer intrusion detection; among them, a (100 \, ms) spammer adds no more traffic than a single laptop's beacons, yet betrays itself through address churn and payloads that no genuine device would send.

 CONTEXT

| Subjects: | Cryptography and Security (cs.CR) ; Emerging Technologies (cs.ET) |
| Cite as: | arXiv:2612.15408 [cs.CR] |
|  | (or arXiv:2612.15408v1 [cs.CR] for this version) |
|  | https://doi.org/10.48550/arXiv.2612.15408 arXiv-issued DOI via DataCite (pending registration) |

## Submission history

 From: Usman Rauf [view email]
 [v1] Wed, 9 Dec 2026 18:14:44 UTC (831 KB)

 end leftcolumn

Full-text links:

## Access Paper:

View a PDF of the paper titled Bluetooth Low Energy in the Crosshairs: An Open Advertising-Layer Dataset and Lessons Learned from Spam Attack Analysis, by Adalynn Martinez and 2 other authors

- View PDF
- HTML (experimental)
- TeX Source

![license icon](https://arxiv.org/icons/licenses/by-4.0.png)

 view license

 end full-text

### Additional Features

- Audio Summary

### Current browse context:

cs.CR

[< prev](https://arxiv.org/prevnext?id=2612.15408&function=prev&context=cs.CR)   |   [next >](https://arxiv.org/prevnext?id=2612.15408&function=next&context=cs.CR)

new  |  recent  | 2026-12

Change to browse by:

cs
 cs.ET

### References & Citations

- SciX
- Google Scholar
- Semantic Scholar

Loading...

## BibTeX formatted citation

loading...

Data provided by:

### Bookmark

![BibSonomy](https://arxiv.org/static/browse/0.3.4/images/icons/social/bibsonomy.png)

![Reddit](https://arxiv.org/static/browse/0.3.4/images/icons/social/reddit.png)

 end extra-services  LABS AREA

Bibliographic Tools

# Bibliographic and Citation Tools

Bibliographic Explorer Toggle

Bibliographic Explorer ([What is the Explorer?](https://info.arxiv.org/labs/showcase.html#arxiv-bibliographic-explorer))

Connected Papers Toggle

Connected Papers ([What is Connected Papers?](https://www.connectedpapers.com/about))

Litmaps Toggle

Litmaps ([What is Litmaps?](https://www.litmaps.co/))

scite.ai Toggle

scite Smart Citations ([What are Smart Citations?](https://www.scite.ai/))

  Code, Data, Media

# Code, Data and Media Associated with this Article

alphaXiv Toggle

alphaXiv ([What is alphaXiv?](https://alphaxiv.org/))

Links to Code Toggle

CatalyzeX Code Finder for Papers ([What is CatalyzeX?](https://www.catalyzex.com))

DagsHub Toggle

DagsHub ([What is DagsHub?](https://dagshub.com/))

GotitPub Toggle

Gotit.pub ([What is GotitPub?](http://gotit.pub/faq))

Huggingface Toggle

Hugging Face ([What is Huggingface?](https://huggingface.co/huggingface))

ScienceCast Toggle

ScienceCast ([What is ScienceCast?](https://sciencecast.org/welcome))

  Demos

# Demos

Replicate Toggle

Replicate ([What is Replicate?](https://replicate.com/docs/arxiv/about))

Spaces Toggle

Hugging Face Spaces ([What is Spaces?](https://huggingface.co/docs/hub/spaces))

Spaces Toggle

TXYZ.AI ([What is TXYZ.AI?](https://txyz.ai))

  Related Papers

# Recommenders and Search Tools

Link to Influence Flower

Influence Flower ([What are Influence Flowers?](https://influencemap.cmlab.dev/))

Core recommender toggle

CORE Recommender ([What is CORE?](https://core.ac.uk/services/recommender))

- Author
- Venue
- Institution
- Topic

   About arXivLabs

# arXivLabs: experimental projects with community collaborators

arXivLabs is a framework that allows collaborators to develop and share new arXiv features directly on our website.

Both individuals and organizations that work with arXivLabs have embraced and accepted our values of openness, community, excellence, and user data privacy. arXiv is committed to these values and only works with partners that adhere to them.

Have an idea for a project that will add value for arXiv's community? Learn more about arXivLabs.

  END LABS AREA

Which authors of this paper are endorsers? | Disable MathJax (What is MathJax?)
