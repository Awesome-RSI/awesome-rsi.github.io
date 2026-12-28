---
title: "History-Aware and Scope-Constrained Skill Evolution for Coding Agents"
nickname: "EvoGraph"
authors:
- "Xuyang Zheng"
- "Zhonghao Jiang"
- "Zhongxin Liu"
- "Tao Jiang"
- "Jianfeng Chen"
- "Shuiguang Deng"
institutions:
- "Zhejiang University"
- "Ant Group"
year: 2026
published_at: "2026-12-17T15:13:11Z"
venue: "ICLR 2027"
publication_status: "accepted"
abstract: |-
  Large language model (LLM)-based coding agents have made substantial progress in automated software engineering, and recent studies further enable them to accumulate reusable knowledge from completed task trajectories. However, as code repositories continuously evolve, accumulated knowledge may become outdated or even mislead agents on new tasks, making it necessary for knowledge to evolve alongside the repository. Existing knowledge self-evolution methods typically update knowledge based on its current state and newly acquired experience, overlooking both the history of successive updates and the scope within which knowledge remains applicable. This leads to knowledge degeneration as repeated updates make knowledge increasingly redundant or overly task-specific, and cross-repository contamination as repository-specific experience is inappropriately used to modify knowledge beyond its applicable scope. To address these limitations, we propose EvoGraph, a history-aware and scope-constrained framework for knowledge self-evolution in coding agents that represents reusable knowledge as skills. To mitigate knowledge degeneration, EvoGraph maintains an Evolution History Graph (EHG) that preserves historical skill versions and their revision, derivation, and consolidation relations, enabling proposed updates to be assessed against earlier versions and evolution-related skills. To reduce cross-repository contamination, the EHG further records the repository scope of each skill, based on which EvoGraph constrains both skill retrieval and skill updates, restricting inappropriate knowledge reuse and modification across repositories. Experiments on SWE-bench Verified and Pro with Qwen3.6-27B, GPT-5 mini, DeepSeek-V4-Flash, and GPT-6-Luna show that EvoGraph achieves average relative improvements of 6.90%-14.04% in resolution rate over all baselines across the four models.
arxiv_id: "2612.28888"
doi: "10.48550/arXiv.2612.28888"
url: "https://arxiv.org/abs/2612.28888v1"
pdf: "https://arxiv.org/pdf/2612.28888v1"
github:
- "https://github.com/xuanZH424/EvoGraph"
research_directions:
- "Software Engineering"
- "Artificial Intelligence"
arxiv_categories:
- "cs.AI"
- "cs.CL"
- "cs.SE"
rsi_taxonomy:
  artifact:
  - "Non-parametric"
  - "Skill"
  mode:
  - "Online"
  topology:
  - "Graph"
  selection:
  - "Instance result"
  updater:
  - "Self"
  source:
  - "Environment"
  feedback:
  - "Binary"
  - "Non-score"
  frequency:
  - "Trajectory"
  scope:
  - "Specialized"
citation_count: 0
citation_source: "OpenAlex"
citation_checked_at: "2026-12-28T07:56:58Z"
metadata_sources:
- "pdf"
- "arxiv"
- "openalex"
extracted_at: "2026-12-28T07:56:58Z"
---

## 摘要

基于大语言模型的编码智能体在自动化软件工程中进展显著，近期研究进一步让它们从已完成任务轨迹中积累可复用知识。然而随着代码仓库持续演进，已积累的知识可能过时甚至误导新任务，因此知识需要随仓库共同演化。现有知识自演化方法通常只根据知识当前状态和新经验进行更新，忽略了历次更新历史以及知识的适用范围，导致两类问题：一是反复更新使知识变得冗余或过度针对特定任务（知识退化）；二是某仓库的专属经验被不恰当地用于修改超出其适用范围的知识（跨仓库污染）。为此作者提出 EvoGraph，一个面向编码智能体、以技能（skill）为载体、具备历史感知与范围约束的知识自演化框架。EvoGraph 维护演化历史图（EHG），保留历史技能版本及其修订（revision）、派生（derivation）和合并（consolidation）关系，使新提出的更新能与早期版本及相关演化技能对照；同时记录每条技能的仓库适用范围，并据此约束技能检索与更新。在 SWE-bench Verified 和 Pro 上，使用 Qwen3.6-27B、GPT-5 mini、DeepSeek-V4-Flash 和 GPT-6-Luna 四种骨干模型实验，EvoGraph 的解决率相对所有基线平均提升 6.90%–14.04%。

## 核心思路

EvoGraph 的核心是：**把可复用技能存成一张带版本历史和适用仓库范围的图（EHG），而不是只会原地覆盖的扁平列表**；检索时按仓库范围与图关系找当前可用的活跃版本，维护时对照历史版本决定“跳过、修改还是新建”，避免技能越学越碎、越学越偏，或把某个仓库的经验误用到别的仓库。

1. **EHG 节点与边：保留版本，不原地覆盖**
   - 每个节点是一个技能版本，包含四元组：内容 $c(v)$（`SKILL.md` 指令及附带脚本/资源）、路由描述 $d(v)$（名称、描述、何时使用）、仓库范围 $\sigma(v)$（`GENERAL` 通用或某个具体仓库）以及状态 $a(v)$（`ACTIVE` 活跃或 `INACTIVE` 非活跃）。只有活跃版本能被执行或编辑，非活跃版本保留用于查重与回溯。
   - 有向边记录三种演化关系：`REVISION`（修订后新旧替换）、`CONSOLIDATION`（多个技能合并为一个）和 `DERIVATION`（派生出新技能但不替代原技能）。

2. **受范围约束的技能检索（复用阶段）**
   - **仓库级语义锚定**：只在当前仓库 $r$ 适用的子图 $G_t(r)$（范围是 `GENERAL` 或 $r$ 的版本及相互之间的边）里，按任务描述 $q$ 与路由描述 $d(v)$ 的 embedding 相似度取 Top-$N$ 作为语义锚点。
   - **演化引导的候选扩展**：一跳扩展锚点的父、子、兄弟节点找回相关遗漏技能；沿 `REVISION` / `CONSOLIDATION` 边做“活跃版本替换解析”，把匹配到的非活跃旧版本映射到当前替代它的活跃版本（不走 `DERIVATION`，因为派生不等于替代）。
   - **LLM 路由精选**：由 LLM 路由器结合任务描述与候选子图中的关系，从活跃候选里挑出最终加载给编码智能体的技能集合 $S_t$。智能体随后执行任务，产生轨迹 $\tau_t$ 和测试反馈 $f_t$。

3. **历史感知的技能维护（更新阶段）**
   - 经验抽取器把轨迹 $\tau_t$ 与测试反馈 $f_t$ 转成原子经验（附带轨迹步骤或代码证据引用）。维护子图在当前仓库范围 $G_t(r)$ 内由相关技能扩展并沿入边回溯历史版本构成。
   - 技能编辑器把原子经验与活跃技能及历史版本对照后三选一：已被覆盖则 **skip**（跳过）；有证据支持的改进则 **update**（更新，旧版本转为非活跃并连 `REVISION` 边）；确属独立可复用能力才 **create**（新建），重复/合并情形走合并维护并连 `CONSOLIDATION` 边。整个过程在线进行，不需要单独的离线评测集做更新门禁。

4. **结果与机制证据**
   - 在 SWE-bench Verified / Pro × 4 个模型的 8 个设定下均取得最高解决率（最高相对提升 31.21%），平均相对所有基线提升 6.90%–14.04%。
   - 知识库更紧凑：SWE-bench Pro 上最终活跃技能约 207–241 条，比 ReasoningBank 等基线少 9.10–11.86 倍；维护中大量执行的是 revise（433–489 次）和 skip（134–174 次）而非新建。跨仓库受污染技能调用占比从无范围约束变体的 83.78% 降到 3.85%（相对降低 95.4%）。

## 创新点

- **用一张统一的有向类型图同时编码“演化历史”和“仓库范围”**：不同于只给单个技能记修订日志的方法，EHG 同时显式建模跨技能的修订、合并与派生关系，让查重、防过度泛化收窄和版本替换解析都能沿图结构完成。
- **把历史对照用于“编辑决策”而非只做事后记录**：维护时把当前技能连同祖先版本一起放进上下文，能识别“每一步改动看似合理、累计却把通用故障定位技能收窄到单个 API”这类渐进退化；非活跃旧版本还能防止把历史上已覆盖过的经验重新当成新能力 `create` 进去。
- **检索与写入双向做仓库范围隔离**：不仅在生成/修改知识时打标签，还在检索入口就过滤其他仓库专属技能，并对非活跃匹配结果做图上的活跃版本解析，兼顾了“找得到对应技能”和“不跨仓库误用”。
- **不依赖额外评测集的轻量在线演化**：技能更新不需要为每个候选变体跑独立验证 benchmark，而是靠执行轨迹证据、历史对照和范围约束控制质量，开销和工程侵入性较低。

## 局限性

- **适用范围约束是软性的文本/元数据约束，不是隔离保证**：作者实验里剩余 3.85% 的受污染调用全部来自标记为 `GENERAL` 的通用技能——它们虽然通过范围过滤，正文里却举例引用了特定仓库的接口与契约。这说明“通用 vs 仓库专属”的标注和路由描述质量高度依赖 LLM 自觉，仓库范围标签本身挡不住例子里的跨仓库泄漏。
- **不做独立验证门禁，更新错误可能直接进入知识库**：为了在线低成本，技能修改主要凭 LLM 编辑器对照历史判断；虽然附录报告了证据引用减少无依据修改、能力回退有限，但缺乏硬性测试回归验证时，低概率的错误修订仍会沉淀并沿 `REVISION` 链影响后续版本。
- **评估场景集中在 SWE-bench 类仓库 issue 修复**：SWE-bench Verified / Pro 都是 Python 开源仓库的缺陷修复任务，且仓库相对成熟、任务分布相近。“通用 vs 仓库专属”二值划分能否推广到多语言、强领域框架差异大或频繁重构的工业代码库，证据还不充分。
- **“不随仓库代码自动演化”的边界**：论文解决的是积累的技能随经验更新而不过时，但仓库自身的 API/契约发生变化时，系统主要靠新任务失败轨迹触发经验抽取来修正旧技能，并没有把仓库代码 diff 直接作为一等触发信号（不同于专门吃 release patch 的 Repo2Skill-Evo）。
- **历史遍历与上下文开销随演化轮数增长**：每次维护和检索都要做图扩展与多代祖先回溯，节点与边持续增长后，候选子图构建、LLM 路由和编辑器上下文的 token 成本会增加，论文对超长周期（数千任务以上）下的效率与扩展性验证有限。

## 下一步工作

1. **给技能更新补上轻量回归验证**：结合仓库已有测试或从历史任务派生的快速探针（类似 practice probes），对高影响更新或通用技能的修改做选择性回归检查，在不回到全量 benchmark 高成本的前提下兜住错误修订。
2. **细化仓库范围模型**：从 `GENERAL` / 单仓库二值范围扩展为多级范围（语言、框架、组织内共享库、仓库族），并对技能正文中的示例代码做仓库特定符号/API 检测，解决通用技能举例夹带私有契约的问题。
3. **把仓库代码变更纳入触发信号**：将提交 diff、接口废弃与依赖升级直接作为技能失效/修订的触发器，主动巡检受影响的技能子图，而不是只等智能体在新任务里踩坑后再被动学习。
4. **验证跨语言与更长周期的可扩展性**：在 JS/TS、Java、Go 等多语言以及上万任务流式设定下评估 EHG 图规模、祖先回溯深度和路由延迟，探索对冷僻历史节点的分层归档。

## 阅读笔记

由人工或 Agent 自由记录阅读过程、公式推导、实验理解、复现经验和其他想法。
