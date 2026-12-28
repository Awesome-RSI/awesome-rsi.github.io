---
title: "RSI Bench: Recursive Self-Improvement Benchmark"
nickname: "RSI Bench"
institutions:
- "Scale Labs"
year: 2026
published_at: "2026-12-01"
collection_added_at: "2026-12-28"
venue: "项目网站 / 排行榜"
url: "https://rsi-benchmark.com"
tags:
- "Benchmark"
research_keywords:
- "recursive self-improvement"
- "benchmark"
- "AI agents"
- "AI R&D"
---

## 摘要

RSI Bench 是由 Scale Labs 发布的递归自我改进在线评测基准与排行榜（无论文预印本）。该基准向 AI 智能体提供研究任务，并衡量其在固定时间与算力预算内相对基线的改进幅度。任务涵盖训练数据选择、模型组件设计与推理时间优化等；每个智能体的最终提交由独立评分器在隐藏测试输入上评估，并采用归一化隐藏测试得分（0 分对应基线水平，100 分对应满分或理论最优水平）。

## 核心思路

以固定预算下的真实 AI 研发与系统优化任务衡量智能体能否通过实验改进基线方案，并用独立的隐藏测试集评分器防止过拟合与投机取巧。官网公开了长程记忆（固定大小记忆的长程回忆）、流式说话人日志、合成推理数据筛选、SGLang KV-cache 剪枝以及组合式自我改进等任务的得分分布与 CSV 数据。
