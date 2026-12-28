---
title: "OWE-Bench: A long-horizon benchmark for measuring real-world engineering"
authors:
- "Jacob Cole"
- "Martin Dimakis"
- "Victor Barres"
- "Cindy Yang"
- "Aravind Selvan"
- "Daniel Babalola"
- "Bertie Vidgen"
- "Edward J. Hu"
- "Jason Wei"
year: 2026
published_at: "2026-11-23T04:19:40Z"
updated_at: "2026-12-11T19:25:40Z"
venue: "arXiv preprint"
publication_status: "preprint"
collection_added_at: "2026-12-28"
abstract: |-
  We present OWE-Bench (OpenWorldEngineer-Bench), a benchmark of 26 long-horizon engineering tasks written by domain experts in software engineering, physical engineering, machine learning, and scientific computing. Tasks range from optimizing kernels and designing an aircraft, to identifying the faults responsible for an earthquake. Each task requires significant domain knowledge and engineering work, with models averaging hundreds of millions of tokens per task. Solutions are scored on practical measures such as speed, cost and accuracy, both on provided cases the agent could test against and on hidden cases that an engineer would expect from the task description. The best-performing frontier model so far, Claude Fable 5.2, scores 54.6% and averages 211 million tokens per task. We highlight two findings. First, when models are given more time, they use more test-time compute and achieve higher scores. Models also scale differently with test-time compute: GPT-6 Astra achieves higher scores at shorter time limits and at equal token use, while Claude Fable 5.2 uses more tokens at longer limits to achieve the highest overall score. Second, each model scores lower on hidden cases than on the provided cases, by an average of 18 points, which we call the deployment gap. Models also fail to predict the deployment gap, overestimating their performance on hidden test cases by an average of 21 points. We hope that OWE-Bench grounds progress toward agents whose engineering solutions perform as well in deployment as they do in testing.
arxiv_id: "2611.30017"
doi: "10.48550/arXiv.2611.30017"
url: "https://arxiv.org/abs/2611.30017v3"
pdf: "https://arxiv.org/pdf/2611.30017v3"
github:
- "https://github.com/Mercor-Intelligence/OpenWorldEngineer"
- "https://github.com/riscv/riscv-isa-manual"
- "https://github.com/CadQuery/cadquery"
research_directions:
- "Artificial Intelligence"
- "Software Engineering"
arxiv_categories:
- "cs.AI"
- "cs.SE"
metadata_sources:
- "arxiv"
- "pdf"
extracted_at: "2026-12-28T08:07:13Z"
warnings:
- "OpenAlex 查询失败：HTTP 429（请求受限，请稍后重试或配置 API Key）: {\"error\":\"Rate limit exceeded\",\"message\":\"Anonymous search is temporarily\
  \ rate-limited while the search cluster is under elevated load. Please retry in 30s, or use a free API key for uninterrupted\
  \ access: https://openalex.org/rest-api.\",\"retryAfter\":30}"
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
