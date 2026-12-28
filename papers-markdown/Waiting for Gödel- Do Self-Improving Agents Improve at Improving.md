---
title: "Waiting for Gödel: Do Self-Improving Agents Improve at Improving?"
authors:
- "Anja Surina"
- "Thomas Foster"
- "Louis Kirsch"
- "Edward Hughes"
institutions:
- "Thomas Foster"
- "Edward Hughes 1"
venue: "arXiv preprint"
publication_status: "preprint"
collection_added_at: "2026-12-28"
abstract: |-
  Recursive self-improvement (RSI) is a feedback loop in which improvements to a system also make it better at producing further improvements. As AI models contribute to the research and engineering behind their successors, measuring the strength of this feedback becomes increasingly important. Attempting to detect RSI by looking for accelerating benchmark performance can be misleading – benchmark improvements do not necessarily isolate changes in a system’s ability to produce further improvements. We distinguish two roles of a self-improving agent: the editor making a modification and the target being modified. By comparing initial and self-modified agents as editors of the same targets, we can quantify a model’s capability to recursively selfimprove. We apply our evaluation method to the self-modification of agent harnesses across five models and three benchmarks. Our results show that self-modification improves validation task performance across all models, but evolved editors do not consistently produce better edits than their initial counterparts, even with explicit selection for editor advantage. They do, however, generate fewer tokens per edit. We revisit apparently conflicting evidence from prior work and find that a simple prompt change substantially narrows the reported advantage of evolved editors. By isolating changes in improving ability, our methodology can inform efforts to understand and steer recursive self-improvement.
arxiv_id: "2612.06167"
doi: "10.48550/arXiv.2612.06167"
url: "https://arxiv.org/abs/2612.06167v1"
pdf: "https://arxiv.org/pdf/2612.06167"
github:
- "https://github.com/aiming-lab/RSI-Exam"
- "https://github.com/SWE-agent/mini-swe-agent"
- "https://github.com/facebookresearch/HyperAgents"
- "https://github.com/Aider-AI/polyglot-benchmark"
- "https://github.com/theredbluepill/arc-interactive"
research_directions:
- "Self-Evolving Models"
research_keywords:
- "Self-Evolving Models"
metadata_sources:
- "pdf"
extracted_at: "2026-12-28T08:06:23Z"
warnings:
- "arXiv 元数据获取失败：HTTP 429（请求受限，请稍后重试或配置 API Key）: Rate exceeded."
- "OpenAlex 查询失败：HTTP 503: {\"error\":\"Search temporarily unavailable\",\"message\":\"Anonymous search is paused while the\
  \ search cluster recovers from heavy load. Please retry shortly, or use a free API key for uninterrupted access: https://openalex.org/rest-api.\"\
  }"
- "Semantic Scholar 查询失败：HTTP 429（请求受限，请稍后重试或配置 API Key）: {\"message\": \"Too Many Requests. Please wait and try again or\
  \ apply for a key for higher rate limits. https://www.semanticscholar.org/product/api#api-key-form\", \"code\": \"429\"}"
- "引用数暂不可用；可稍后重试，或通过环境变量配置 API Key"
---

## 摘要

由人工或 Agent 后续编写的中文摘要。Paperflow 不自动覆盖。

## 核心思路

由人工或 Agent 后续整理论文解决的问题、核心机制，以及方法如何运行。Paperflow 不自动覆盖。

## 创新点

- 由人工或 Agent 后续补充。

## 局限性

- 由人工或 Agent 后续补充。

## 下一步工作

- 由人工或 Agent 后续补充。

## 阅读笔记

由人工或 Agent 自由记录阅读过程、公式推导、实验理解、复现经验和其他想法。
