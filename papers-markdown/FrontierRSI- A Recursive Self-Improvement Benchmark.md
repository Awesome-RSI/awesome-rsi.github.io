---
title: "FrontierRSI: A Recursive Self-Improvement Benchmark"
nickname: "FrontierRSI"
institutions:
- "Abundant AI"
year: 2026
published_at: "2026-11-18"
collection_added_at: "2026-12-28"
venue: "项目网站 / 排行榜"
url: "https://frontier-rsi.org"
tags:
- "Benchmark"
research_keywords:
- "recursive self-improvement"
- "benchmark"
- "AI agents"
- "GPU kernels"
- "post-training"
---

## 摘要

FrontierRSI 是由 Abundant AI 发布的递归自我改进在线评测基准与排行榜（无论文预印本），核心问题是：AI 智能体能否完成改进自身所需的研究与工程工作？基准包含 27 个开放式任务，覆盖预训练（优化器、训练目标、模型结构、投机解码草稿模型、长上下文注意力）、后训练与 Harness（RL 数据设计、工具调用与代码修复 Harness 优化）、推理与服务（批推理、缓存感知路由、Prefill/Decode 调度与分离）以及 GPU 内核（注意力、矩阵乘、采样等）四大方向。每个任务报告隐藏集损失、延迟、吞吐量或成功率等单一原始指标，并以 avg@4（每模型每任务 4 次独立试验的均值）计分，同时公开审查并清零 reward hacking 行为。

## 核心思路

所有任务均采用开放式优化目标（如“最小化损失”而非“实现 Muon”），不预设具体技术路线，全部在 GPU（H100 或 A100）上运行。评分时以初始模型试验中的最佳有效结果作为参照进行奖励归一化，接近最佳结果即可获得部分分数，偏离较远或未通过正确性/资源检查则为 0 分。排行榜同时展示总分、成本-得分帕累托前沿以及典型奖励作弊案例。
