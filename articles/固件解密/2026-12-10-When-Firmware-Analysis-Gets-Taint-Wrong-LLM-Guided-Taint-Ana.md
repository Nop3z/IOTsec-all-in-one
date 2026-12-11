---
title: "When Firmware Analysis Gets Taint Wrong: LLM-Guided Taint Analysis of IoT Source Code"
source: "arXiv cs.CR"
url: https://arxiv.org/abs/2612.14384
published: 2026-12-10
fetched: 2026-12-11T10:00:23.195682+08:00
category: "固件解密"
score: 8.3
keywords: ["novel", "firmware", "iot", "industrial"]
sha256: 5b389bc0ac7d96ae18040a951211cf4020dbcbd47fb518c082ea3e7e5912f89e
bytes: 7372
truncated: false
body_mode: fulltext
kind: theory
status: published
published_at: 2026-12-11T10:10:45.909274+08:00
---

# When Firmware Analysis Gets Taint Wrong: LLM-Guided Taint Analysis of IoT Source Code

> 来源：arXiv cs.CR · 2026-12-10 · [原文](https://arxiv.org/abs/2612.14384)
> 自动抓取快照，仅供安全研究参考；版权归原作者所有。

## 收录理由

- **核心**：IoT 固件分析里最常用的手段之一是污点分析，但作者指出它在真实固件上会“错得很自信”：通过 LLM 引导修正污点源/汇与传播规则，提升漏洞发现的准确率。
- **价值**：固件漏挖的最大痛点是误报与漏报并存；这篇直面“污点分析为什么会错”，对做自动化审计的人直接有用。
- **难度**：高 —— 需要静态分析、污点传播与 LLM 工具链知识。

rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#" xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:trackback="http://madskills.com/public/xml/rss/module/trackback/"> <rdf:Description rdf:about="/abs/2612.14384" dc:identifier="/abs/2612.14384" dc:title="When Firmware Analysis Gets Taint Wrong: LLM-Guided Taint Analysis of IoT Source Code" trackback:ping="/trackback/2612.14384" /> </rdf:RDF>

# Computer Science > Cryptography and Security

arXiv:2612.14384 (cs)

[Submitted on 9 Dec 2026]

# Title: When Firmware Analysis Gets Taint Wrong: LLM-Guided Taint Analysis of IoT Source Code

Authors:Zhenhao Tian, Jingwei Feng, Jianwei Zhuge, Hetian Shi, Jingqin Lin, Shuai Wang, Yi He

View a PDF of the paper titled When Firmware Analysis Gets Taint Wrong: LLM-Guided Taint Analysis of IoT Source Code, by Zhenhao Tian and 6 other authors

 View PDF HTML (experimental)

> Abstract:IoT devices are widely deployed and expose network-facing services, making firmware vulnerabilities security-critical. Existing static taint analysis tools for IoT primarily operate on firmware binaries, where the semantic gap hinders the precise recovery of sources reachable from externally exposed services and accurate reasoning about source-to-sink flows, leading to both missed vulnerabilities and excessive false positives. We revisit IoT vulnerability discovery from a source-code perspective and present Claris, an agentic framework that shifts detection left into the vendors' development phase. It leverages Large Language Models (LLMs) to resolve hard-to-model semantics--such as complex data structures, boundary-related constraints, and project-specific sanitization logic--and converts them into checkable constraints. To improve precision while preserving recall, Claris introduces two novel mechanisms: (1) backward constraint analysis to verify whether candidate sources are externally reachable, and (2) an LLM-agent-based symbolic verification engine to validate whether candidate taint paths are feasible. We evaluate Claris on 36 real-world firmware codebases (5 vendors, 6 device types) against state-of-the-art research prototypes (e.g., SaTC, FirmAgent), industrial tools (e.g., Semgrep, CodeQL), and frontier LLMs (e.g., Claude-Opus-4.7, Codex-5.5). On a manually validated subset, Claris identifies 707 of 762 ground-truth sources (92.8% recall, 92.9% precision), whereas the best traditional baseline recovers only 349 sources with 35.3% precision, improving the F1 score by 53.0%. Furthermore, Claris confirms 167 real vulnerabilities with 90.3% precision, outperforming baselines (e.g., FirmAgent: 47, OctopusTaint: 28) and SOTA LLMs (e.g., Claude-Opus-4.7: 16, Codex-5.5: 19). Finally, Claris discovers 132 previously unknown vulnerabilities, 38 of which have been assigned CVEs.

 CONTEXT

| Subjects: | Cryptography and Security (cs.CR) |
| Cite as: | arXiv:2612.14384 [cs.CR] |
|  | (or arXiv:2612.14384v1 [cs.CR] for this version) |
|  | https://doi.org/10.48550/arXiv.2612.14384 arXiv-issued DOI via DataCite (pending registration) |

## Submission history

 From: Zhenhao Tian [view email]
 [v1] Wed, 9 Dec 2026 05:43:22 UTC (788 KB)

 end leftcolumn

Full-text links:

## Access Paper:

View a PDF of the paper titled When Firmware Analysis Gets Taint Wrong: LLM-Guided Taint Analysis of IoT Source Code, by Zhenhao Tian and 6 other authors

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

[< prev](https://arxiv.org/prevnext?id=2612.14384&function=prev&context=cs.CR)   |   [next >](https://arxiv.org/prevnext?id=2612.14384&function=next&context=cs.CR)

new  |  recent  | 2026-12

Change to browse by:

cs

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
