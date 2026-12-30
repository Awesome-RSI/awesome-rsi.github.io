---
title: "SkillFlow:Benchmarking Lifelong Skill Discovery and Evolution for Autonomous Agents"
authors:
- "Ziao Zhang"
- "Kou Shi"
- "Shiting Huang"
- "Avery Nie"
- "Yu Zeng"
- "Yiming Zhao"
- "Zhen Fang"
- "Qishen Su"
- "Haibo Qiu"
- "Wei Yang"
- "Qingnan Ren"
- "Shun Zou"
- "Wenxuan Huang"
- "Lin Chen"
- "Zehui Chen"
- "Feng Zhao"
institutions:
- "University of Science and Technology of China"
- "University of Toronto 3University of Sydney /gl⌢beProject Page"
year: 2026
published_at: "2026-04-19T07:51:46Z"
updated_at: "2026-04-19T07:51:46Z"
abstract: |-
  As the capability frontier of autonomous agents continues to expand, they are increasingly able to complete specialized tasks through plug-and-play external skills. Yet current benchmarks mostly test whether models can use provided skills, leaving open whether they can discover skills from experience, repair them after failure, and maintain a coherent library over time. We introduce SkillFlow, a benchmark of 166 tasks across 20 families in which task construction within each family follows a Domain-Agnostic Execution Flow (DAEF) that defines an agent workflow framework, allowing these tasks to share a consistent workflow. Agents are evaluated under an Agentic Lifelong Learning protocol in which they begin without skills, solve tasks sequentially within each family, externalize lessons through trajectory- and rubric-driven skill patches, and carry the updated library forward. Experiments reveal a substantial capability gap. For Claude Opus 4.6, lifelong skill evolution improves task success from 62.65% to 71.08% (+8.43 points). However, high skill usage does not necessarily imply high utility: Kimi K2.5 gains only +0.60 points despite 66.87% skill usage, while Qwen-Coder-Next reaches only a 44.58% task completion rate and still regresses relative to the vanilla setting. SkillFlow contributes a structured testbed for this direction and an in-depth empirical analysis of skill discovery, patching, transfer, and their failure modes under lifelong evaluation.
arxiv_id: "2604.17308"
doi: "10.48550/arXiv.2604.17308"
url: "https://arxiv.org/abs/2604.17308v1"
pdf: "https://arxiv.org/pdf/2604.17308v1"
github:
- "https://github.com/ZhangZi-a/SkillFlow"
- "https://github.com/anthropics/claude-code"
- "https://github.com/ComposioHQ/awesome-claude-skills"
- "https://github.com/google-gemini/gemini-cli"
- "https://github.com/harbor-framework/harbor"
- "https://github.com/MoonshotAI/kimi-cli"
- "https://github.com/QwenLM/qwen-code"
- "https://github.com/VoltAgent/awesome-openclaw-skills"
- "https://github.com/anthropics/skills"
- "https://github.com/openai/codex"
research_directions:
- "Artificial Intelligence"
- "Domain Adaptation and Few-Shot Learning"
research_keywords:
- "skill discovery"
- "skill evolution"
- "lifelong learning"
- "failure modes"
- "autonomous agents"
- "skill transfer"
- "large language models"
- "benchmark"
arxiv_categories:
- "cs.AI"
citation_count: 54
citation_source: "OpenAlex"
citation_checked_at: "2026-12-22T09:42:46Z"
metadata_sources:
- "arxiv"
- "pdf"
- "openalex"
extracted_at: "2026-12-22T09:42:37Z"
nickname: "SkillFlow"
collection_added_at: "2026-08-19"
tags:
- "Skill Learning"
- "Continual Learning"
rsi_taxonomy:
  artifact:
  - "Non-parametric"
  - "Context"
  - "Skill"
  mode:
  - "Online"
  - "Offline"
  - "Offline → Online"
  - "Repeated / iterative"
collection_metadata:
  collection: "awesome-rsi"
  type: "benchmark"
---

## 摘要

随着自主智能体能力边界不断扩展，它们越来越多地借助即插即用的外部技能完成专业任务。现有基准主要检验模型能否使用给定技能，却没有回答智能体能否从经验中发现技能、在失败后修复技能，并长期维护结构一致的技能库。SkillFlow 包含 20 个任务家族、共 166 项任务。每个家族中的任务遵循领域无关执行流（DAEF），从而共享一致工作流。智能体在“智能体终身学习”协议下从无技能状态开始，在每个家族内依次解题，并依据执行轨迹和评分标准把经验写成技能补丁，持续沿用更新后的技能库。Claude Opus 4.6 的任务成功率由 62.65% 提升到 71.08%，但高技能使用率并不等于高效用：Kimi K2.5 的技能使用率达到 66.87%，却只增加 0.60 个百分点；Qwen-Coder-Next 的任务完成率只有 44.58%，甚至低于无技能设置。SkillFlow 为终身场景中的技能发现、修补、迁移及其失败模式提供了结构化试验平台。


## 解决哪些问题

现在的基准（如 SkillsBench）大多只测“给定现成技能，模型会不会用”，而不测**技能从哪来、坏了怎么修、越积越多后会不会乱**。 作者提出的核心问题是：智能体能否做到——

1. 从自己的执行轨迹里发现可复用技能；
2. 根据失败反馈修补（repair）已有技能；
3. 在长期任务序列中维护一个连贯、紧凑的技能库，并迁移到后续同类任务上？

## 核心思路

不给智能体现成技能，而是让它在连续做同一类任务的过程中，自己从“做题轨迹 + 验证器反馈”里总结技能、打补丁更新技能库，看看它的“经验沉淀能力”到底靠不靠谱。

![[Pasted image 20261230181142.png]]

三层逻辑：
1. **为什么测“技能演化”，而不只是“用技能”？** 以前的工作把技能当成外部给定的工具包，只测模型会不会用。作者认为，真正的终身学习（lifelong learning）应该是**经验的外部化**：把一次踩坑的经验写成可复用的 `SKILL.md` 或脚本，下次遇到类似任务直接调用，做错了再改这份文件——这不需要重训模型参数，就能积累能力。
2. **怎么保证“技能可迁移”不是玄学？——用 DAEF 控制工作流一致性** 如果连续做的几道题毫无关联，总结出的技能自然用不上。所以作者设计了 **DAEF（领域无关执行流）**：剥掉行业术语和具体文件，只保留底层操作骨架（比如都是“读文件 → 提取 → 计算 → 校验输出”），同一任务族里的 8–9 道题共享这套骨架，只是业务场景和难度在变。这样既保证了技能有复用空间，又避免了“把原题答案背下来”式的假学习。
3. **怎么把“进化过程”变得可观测、可归因？——固定顺序 + 显式补丁接口**
    - **任务按难度固定顺序推进**，每个族从空技能库开始；
    - 每次做题后，强制模型根据**轨迹和评分细则反馈**输出结构化补丁（新增/覆盖文件、删除文件、写经验总结），只允许增量修改，不许推倒重来。

## 相关工作

### 1. 设计并提出了 DAEF（领域无关执行流）抽象框架

- 把智能体任务形式化为“带领域标注的工作流图”（节点是操作类型，边是先后依赖），再通过**剥除具体业务实体、文件名和语义**，抽出同一类任务共享的操作拓扑骨架（DAEF）。
- 制定了两阶段人工标注规范：先从种子任务抽取 5–8 个元步骤节点（read、compute、detect 等受控词表），再归一化合并成标准 DAEF，并明确允许哪些变化来构造难度梯度。

### 2. 构建并发布了 SkillFlow 基准（166 个任务、20 个任务族）

- **种子与素材准备**：从 GDPval（46 个）和 SkillsBench（18 个）筛出 64 个种子任务；从公开仓库收集 8000+ 开源技能并筛选出 2,318 个，用 Qwen3-embedding-4B 做语义匹配，给每个种子配上 5–10 个参考技能。
- **自动化多智能体任务生产管线**：设计了“双智能体迭代建造”流程——用 GPT-5.3-Codex 做 **Architect Agent** 生成新任务目标、资产、Docker 环境和验证器，用 Claude Opus 4.6 做 **Critic Agent** 在真实 Docker 环境里跑测审查（查工作流一致性、难度梯度、可解性、验证器正确性），打回修改最多 5 轮；通过初审后再扩产一轮，形成 8–9 题的序列（30 个候选 DAEF 最终收敛为 20 个族）。
- **人工复核**：从指令泄露、逻辑合理性、环境正确性、难度合理性四个维度逐族审查修订，产出符合 Harbor 格式、带可执行验证器的 20 个任务族、166 个任务，覆盖五大职场领域。

### 3. 提出并形式化了 Agentic Lifelong Learning 评测协议

- 定义了“空技能库起步 → 族内按固定难度顺序做题 → 根据轨迹和 verifier rubric 反馈生成技能补丁（summary / upsert_files / delete_paths 三字段接口）→ 增量更新技能库 → 带入下一题 → 换族重置”的完整闭环。
- 设计了**执行框架与补丁生成解耦**的方案（做题用各模型原生 CLI，生成补丁统一用固定 prompt 模板单轮输出），以及任务完成率、效率（轮数/成本/token）、技能生成数与复用率三类指标。

### 4. 开展了大规模对比实验与失败模式分析

- 在 **4 个主流 Agent CLI 框架（Claude Code、Codex CLI、Qwen-Coder、Kimi CLI）+ 11 个模型变体**上，对比了 Vanilla 与 Skills Evolve 两组设置的表现和成本效率（含完成率—成本帕累托分析）。
- 统计了技能数量膨胀与技能使用率的关系，识别并深入剖析了阻碍终身技能进化的典型失败模式（碎片化增长、错误逻辑强化、会写不会修导致认知过载），并用“精炼工作流沉淀 vs 杂乱经验堆积”解释了强模型与弱模型收益分化的原因。

代码已开源：`https://github.com/ZhangZi-a/SkillFlow`。

## 实验结论

技能演化这条路是通的，但目前的瓶颈不在“能不能调用技能”，而在于**模型能不能把杂乱经验压缩成简洁、正确、可维护的程序性知识**——做不到这一点的模型，给它终身学习的机制反而会被自己产生的技能垃圾拖累。

SkillFlow 的核心结论可以归纳为以下五点：

1. **终身技能演化确实能带来收益，但目前高度依赖强模型** 11 个模型里只有部分能从自我总结的技能中明显受益：表现最好的 **Claude Opus 4.6 完成率从 62.65% 提升到 71.08%（+8.43 个百分点）**，且每题成本下降 7.52%、输出 token 减少 20.33%。Claude Sonnet 4.5（+6.02）和 MiniMax M2.5（+6.63）也有正向收益。
2. **“技能使用率高”完全不等于“技能有用”（使用 ≠ 效用）**
    - Kimi K2.5 技能使用率达 66.87%，完成率却只提升了 0.60 分；
    - GPT 5.3 Codex 技能使用率最高（84.94%），完成率反而从 52.41% **暴跌到 46.39%（-6.02）**。 这说明当前很多模型只是“形式上读了技能文件”，并没有真正把技能转化为解题助力。
3. **多数模型无法实现稳定的自我进化，甚至会越学越差** 11 个模型中有 5 个在技能演化后成绩倒退（GPT 5.3 Codex、MiniMax M2.7、Qwen-Coder-Next、Qwen3-Coder-480B 等），还有像 Claude Sonnet 4.6 这样分数原地踏步（+0.00），但成本和输出 token 反而增加 45.83% 和 29.27% 的情况——**没有收益，却付出了额外开销**。
4. **强模型与弱模型的根本差距在“经验的抽象与整合方式”**
    - **强模型（如 Opus 4.6）**：能把多次经验提炼成**紧凑、稳定的工作流**，平均每个任务族最终只保留 **1.05 个技能**就够用，并持续打磨它。
    - **弱模型**：难以把多条经验整合成连贯流程，容易出现三种典型失败模式：
        - **碎片化技能膨胀**：不断新建零散技能文件而不整合（如 Qwen-Coder-Next 平均攒了 5.45 个技能、MiniMax M2.7 攒了 4.6 个，完成率却都在倒退）；
        - **错误逻辑的自我强化**：把做题中错误的思路当成经验写进技能，后续不断套用，越错越顽固；
        - **会写不会修（写与修的鸿沟）**：新建技能容易，但面对相互冲突或部分过时的经验时，难以精准修补旧技能，杂乱的规则堆叠反而在后续任务中造成“**认知过载**”。
## 创新点

SkillFlow 的创新点主要体现在以下四个方面：

1. **把评测焦点从“用现成技能”前移到“终身技能的发现、修复与演化”** 之前的 SkillsBench 主要测“给你外部技能包会不会用”，SkillWeaver、SkillRL、MemSkill 等工作则多是**提出一种技能学习方法并验证其有效**，而不是提供一个横向公平对比不同模型的基准。SkillFlow 专门聚焦三个此前没被系统评测的问题：智能体能否**从零发现**技能、失败后**修补**已有技能、并在长序列中**维护连贯不膨胀的技能库**。
2. **提出 DAEF（领域无关执行流）作为任务族构造与迁移控制的骨架** 这是任务构造层面的核心方法创新。通过形式化剥离业务实体、只保留操作节点类型和依赖拓扑，让 8–9 个业务场景不同、难度递增的任务共享同一底层工作流。
    - 好处一：保证“技能跨任务复用”在逻辑上天然成立，不会出现任务太杂导致技能根本用不上的情况；
    - 好处二：避免了直接改写原题带来的“背答案/泄题”伪学习，支持受控的难度梯度设计。
3. **设计了“执行与补丁解耦、增量可审计”的终身学习协议**
    - **族内连续、族间重置**：在单一 DAEF 内按固定难度顺序学习，避开跨异构任务流混合时的技能检索噪声（作者明确说明这是有意隔离的变量）。
    - **执行归原生框架、补丁生成归统一模板**：既尊重各模型（Claude Code、Codex、Kimi CLI 等）原生技能机制的最强形态，又用统一的单轮补丁接口（`summary` / `upsert_files` / `delete_paths`）标准化了技能库的更新格式，使“技能膨胀、碎片化、错误强化”等文件级演化过程可以直接被追踪和检查。
4. **揭示了“高使用率 ≠ 高收益”及技能库退化的实证规律** 首次在跨模型对比中系统展示：**技能自我演化并非对所有模型都是正收益**——11 个模型里近半数没有收益甚至倒退。并用量化指标（最终技能数 #Skills vs 使用率 %use vs 完成率 Δ）把问题具体归因到**技能库的“碎片化膨胀”和“错误逻辑强化”**，提出了“认知过载（cognitive overload）”这一解释弱模型越学越差的机制视角：强模型在做“减法与提炼”，弱模型在做“堆砌与冲突累积”。