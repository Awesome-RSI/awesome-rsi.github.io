---
title: "Self-Taught Optimizer (STOP): Recursively Self-Improving Code Generation"
authors:
- "Eric Zelikman"
- "Eliana Lorch"
- "Lester Mackey"
- "Adam Tauman Kalai"
year: 2023
published_at: "2023-10-03T17:59:32Z"
updated_at: "2024-08-16T17:28:08Z"
venue: "COLM 2024"
publication_status: "accepted"
collection_added_at: "2026-12-28"
abstract: |-
  Several recent advances in AI systems solve problems by providing a "scaffolding" program that structures multiple calls to language models (LMs) to generate better outputs. A scaffolding program is written in a programming language such as Python. In this work, we use a language-model-infused scaffolding program to improve itself. We start with a seed "improver" that improves an input program according to a given utility function by querying an LM several times and returning the best solution. We then run this seed improver to improve itself. Across a small set of downstream tasks, the resulting improved improver generates programs with significantly better performance than its seed improver. A variety of self-improvement strategies are proposed by the language model, including beam search, genetic algorithms, and simulated annealing. Since the language models themselves are not altered, this is not full recursive self-improvement. Nonetheless, it demonstrates that a modern language model, GPT-4 in our experiments, is capable of writing code that can call itself to improve itself. We consider concerns around the development of self-improving technologies and evaluate the frequency with which the generated code bypasses a sandbox.
arxiv_id: "2310.02304"
doi: "10.1093/oxfordhb/9780198857815.013.18"
url: "https://arxiv.org/abs/2310.02304v3"
pdf: "https://arxiv.org/pdf/2310.02304v3"
github:
- "https://github.com/microsoft/stop"
research_directions:
- "Natural Language Processing"
- "Artificial Intelligence"
- "Machine Learning"
research_keywords:
- "Self-Evolving Models"
arxiv_categories:
- "cs.CL"
- "cs.AI"
- "cs.LG"
- "stat.ML"
metadata_sources:
- "arxiv"
- "pdf"
extracted_at: "2026-12-28T08:08:14Z"
warnings:
- "OpenAlex 查询失败：HTTP 429（请求受限，请稍后重试或配置 API Key）: {\"error\":\"Rate limit exceeded\",\"message\":\"Anonymous search is temporarily\
  \ rate-limited while the search cluster is under elevated load. Please retry in 38s, or use a free API key for uninterrupted\
  \ access: https://openalex.org/rest-api.\",\"retryAfter\":38}"
- "Semantic Scholar 查询失败：HTTP 429（请求受限，请稍后重试或配置 API Key）: {\"message\": \"Too Many Requests. Please wait and try again or\
  \ apply for a key for higher rate limits. https://www.semanticscholar.org/product/api#api-key-form\", \"code\": \"429\"}"
- "引用数暂不可用；可稍后重试，或通过环境变量配置 API Key"
- "未识别到机构；该论文可能未使用编号机构格式，且外部数据库无机构数据"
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
