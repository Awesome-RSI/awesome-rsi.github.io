---
title: "MLAgentBench: Evaluating Language Agents on Machine Learning Experimentation"
authors:
- "Qian Huang"
- "Jian Vora"
- "Percy Liang"
- "Jure Leskovec"
institutions:
- "Stanford University"
year: 2023
published_at: "2023-10-05T04:06:12Z"
updated_at: "2024-04-14T21:02:16Z"
venue: "ICML 2024"
publication_status: "accepted"
collection_added_at: "2026-12-28"
abstract: |-
  A central aspect of machine learning research is experimentation, the process of designing and running experiments, analyzing the results, and iterating towards some positive outcome (e.g., improving accuracy). Could agents driven by powerful language models perform machine learning experimentation effectively? To answer this question, we introduce MLAgentBench, a suite of 13 tasks ranging from improving model performance on CIFAR-10 to recent research problems like BabyLM. For each task, an agent can perform actions like reading/writing files, executing code, and inspecting outputs. We then construct an agent that can perform ML experimentation based on ReAct framework. We benchmark agents based on Claude v1.0, Claude v2.1, Claude v3 Opus, GPT-4, GPT-4-turbo, Gemini-Pro, and Mixtral and find that a Claude v3 Opus agent is the best in terms of success rate. It can build compelling ML models over many tasks in MLAgentBench with 37.5% average success rate. Our agents also display highly interpretable plans and actions. However, the success rates vary considerably; they span from 100% on well-established older datasets to as low as 0% on recent Kaggle challenges created potentially after the underlying LM was trained. Finally, we identify several key challenges for LM-based agents such as long-term planning and reducing hallucination. Our code is released at https://github.com/snap-stanford/MLAgentBench.
arxiv_id: "2310.03302"
doi: "10.1145/3586183.3606763"
url: "https://arxiv.org/abs/2310.03302v2"
pdf: "https://arxiv.org/pdf/2310.03302v2"
github:
- "https://github.com/google/jax"
- "https://github.com/fchollet/keras"
- "https://github.com/snap-stanford/MLAgentBench"
- "https://github.com/Significant-Gravitas/Auto-GPT"
research_directions:
- "Machine Learning"
- "Artificial Intelligence"
research_keywords:
- "AI Agents"
- "AI Safety"
- "Machine Learning"
- "ICML"
arxiv_categories:
- "cs.LG"
- "cs.AI"
metadata_sources:
- "arxiv"
- "pdf"
extracted_at: "2026-12-28T08:08:04Z"
warnings:
- "OpenAlex 查询失败：HTTP 429（请求受限，请稍后重试或配置 API Key）: {\"error\":\"Rate limit exceeded\",\"message\":\"Anonymous search is temporarily\
  \ rate-limited while the search cluster is under elevated load. Please retry in 40s, or use a free API key for uninterrupted\
  \ access: https://openalex.org/rest-api.\",\"retryAfter\":40}"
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
