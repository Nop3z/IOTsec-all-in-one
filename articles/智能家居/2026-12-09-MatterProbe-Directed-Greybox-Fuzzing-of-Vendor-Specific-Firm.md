---
title: "MatterProbe: Directed Greybox Fuzzing of Vendor-Specific Firmware Logic"
source: "arXiv cs.CR"
url: https://arxiv.org/abs/2612.12917
published: 2026-12-09
fetched: 2026-12-10T10:00:19.209312+08:00
category: "智能家居"
score: 7.5
keywords: ["firmware", "iot", "embedded", "rtos"]
sha256: 83621cd8ffa94f65dae44d5e685554bfd94a42b8dfa39adaf37512a5b786c178
bytes: 6342
truncated: false
body_mode: fulltext
kind: practical
status: published
published_at: 2026-12-10T10:09:36.603632+08:00
---

# MatterProbe: Directed Greybox Fuzzing of Vendor-Specific Firmware Logic

> 来源：arXiv cs.CR · 2026-12-09 · [原文](https://arxiv.org/abs/2612.12917)
> 自动抓取快照，仅供安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：Matter 是让异构 IoT 设备互通的應用层协议，官方 SDK 测试充分，但**厂商在 SDK 之上叠加的私有业务逻辑**几乎没人测；MatterProbe 提出“定向灰盒 fuzz”，在静态链接成一个二进制的固件里定位厂商特有函数并引导 fuzz。
- **价值**：Matter 正在成为智能家居的统一底座，白牌厂商的私有扩展是最大的未知面；这是针对该场景的少数专门方法。
- **难度**：高 —— 需要固件二进制分析、Matter 协议栈与 fuzz 框架定制。

rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#" xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:trackback="http://madskills.com/public/xml/rss/module/trackback/"> <rdf:Description rdf:about="/abs/2612.12917" dc:identifier="/abs/2612.12917" dc:title="MatterProbe: Directed Greybox Fuzzing of Vendor-Specific Firmware Logic" trackback:ping="/trackback/2612.12917" /> </rdf:RDF>

# Computer Science > Cryptography and Security

arXiv:2612.12917 (cs)

[Submitted on 8 Dec 2026]

# Title: MatterProbe: Directed Greybox Fuzzing of Vendor-Specific Firmware Logic

Authors:Igor Mogou (X, ENSPY), Lucien Dikla Ngueleo (SERENDIPITY), Kevin Jiokeng (X), Val{é}ria Loscri (SERENDIPITY)

View a PDF of the paper titled MatterProbe: Directed Greybox Fuzzing of Vendor-Specific Firmware Logic, by Igor Mogou (X and 4 other authors

 View PDF

> Abstract:Matter is an application-layer protocol designed to enable interoperability among heterogeneous IoT devices and vendors. While the official Matter SDK is extensively tested, vendor-specific code that extends it with proprietary features and business logic represents an important security-testing surface that is not directly covered by standard SDK-level testing. Testing such logic is challenging because embedded firmware statically combines application, SDK, and OS/RTOS code into a single binary, making vendor-specific functions difficult to isolate. In addition, physical devices provide limited execution visibility, preventing the coverage feedback required for greybox fuzzing. In this work, we present MATTERPROBE, a framework for identifying and selectively fuzzing vendorspecific logic in Matter based firmware. We formulate vendorcode identification as an Out-of-Distribution (OOD) detection problem, distinguishing known SDK/OS functions from previously unseen vendor-specific functions, which are then targeted by directed greybox fuzzing. To provide execution feedback, we develop a firmware rehosting environment for ESP and nRF platforms that preserves Matter communication while exposing basic-block coverage. Our system successfully rehosts 36 production firmware images, and our OOD detector achieves up to 96.7% AUROC, demonstrating the feasibility of automatically isolating vendor-specific code for targeted security testing.

 CONTEXT

| Subjects: | Cryptography and Security (cs.CR) ; Networking and Internet Architecture (cs.NI) |
| Cite as: | arXiv:2612.12917 [cs.CR] |
|  | (or arXiv:2612.12917v1 [cs.CR] for this version) |
|  | https://doi.org/10.48550/arXiv.2612.12917 arXiv-issued DOI via DataCite (pending registration) |

## Submission history

 From: Kevin Jiokeng [view email] [via CCSD proxy]
 [v1] Tue, 8 Dec 2026 10:56:01 UTC (267 KB)

 end leftcolumn

Full-text links:

## Access Paper:

View a PDF of the paper titled MatterProbe: Directed Greybox Fuzzing of Vendor-Specific Firmware Logic, by Igor Mogou (X and 4 other authors

- View PDF
- TeX Source

view license

 end full-text

### Additional Features

- Audio Summary

### Current browse context:

cs.CR

[< prev](https://arxiv.org/prevnext?id=2612.12917&function=prev&context=cs.CR)   |   [next >](https://arxiv.org/prevnext?id=2612.12917&function=next&context=cs.CR)

new  |  recent  | 2026-12

Change to browse by:

cs
 cs.NI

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
