---
title: "SkillLearnBench: Benchmarking Continual Learning Methods for Agent Skill Generation on Real-World Tasks"
authors:
- "Shanshan Zhong"
- "Yi Lu"
- "Jingjie Ning"
- "Yibing Wan"
- "Lihan Feng"
- "Yuyi Ao"
- "Leonardo F. R. Ribeiro"
- "Markus Dreyer"
- "Sean Ammirati"
- "Chenyan Xiong"
institutions:
- "Carnegie Mellon University"
- "Amazon AGI {szhong2, yilu4, jening, yibingwa, elainefe, yuyia}@cs.cmu.edu, {mddreyer, leonribe}@amazon.com"
year: 2026
published_at: "2026-04-22T01:07:37Z"
updated_at: "2026-04-22T01:07:37Z"
abstract: |-
  Skills have become the de facto way to enable LLM agents to perform complex real-world tasks with customized instructions, workflows, and tools, but how to learn them automatically and effectively remains unclear. We introduce SkillLearnBench, the first benchmark for evaluating continual skill learning methods, comprising 20 verified, skill-dependent tasks across 15 sub-domains derived from a real-world skill taxonomy , evaluated at three levels: skill quality, execution trajectory, and task outcome. Using this benchmark, we evaluate recent continual learning techniques, those leveraging one-shot, self/teacher feedback, and skill creator to generate skills from agent experiences. We find that all continual learning methods improve over the no-skill baseline, yet consistent gains remain elusive: no method leads across all tasks and LLMs, and scaling to stronger LLMs does not reliably help. Continual learning improves tasks with clear, reusable workflows but struggles on open-ended tasks, and using stronger LLM backbones does not consistently produce better skills. Our analysis also revealed that multiple iterations in continual learning facilitate genuine improvement via external feedback, whereas self-feedback alone induces recursive drift. Our data and code are open-source at https://github.com/cxcscmu/SkillLearnBench to enable further studies of automatic skill generation and continual learning techniques.
arxiv_id: "2604.20087"
doi: "10.48550/arXiv.2604.20087"
url: "https://arxiv.org/abs/2604.20087v1"
pdf: "https://arxiv.org/pdf/2604.20087v1"
github:
- "https://github.com/cxcscmu/SkillLearnBench"
- "https://github.com/anthropics/skills"
research_directions:
- "Natural Language Processing"
- "Machine Learning"
- "Domain Adaptation and Few-Shot Learning"
research_keywords:
- "Large Language Models"
- "AI Agents"
- "teacher feedback"
- "LLM agents"
- "real-world tasks"
- "benchmark"
- "skills taxonomy"
- "self-feedback"
- "one-shot learning"
arxiv_categories:
- "cs.CL"
- "cs.LG"
citation_count: 81
citation_source: "OpenAlex"
citation_checked_at: "2026-12-22T09:42:52Z"
metadata_sources:
- "arxiv"
- "pdf"
- "openalex"
extracted_at: "2026-12-22T09:42:46Z"
nickname: "SkillLearnBench"
collection_added_at: "2026-08-19"
tags:
- "Skill Learning"
- "Continual Learning"
rsi_taxonomy:
  artifact:
  - "Non-parametric"
  - "Skill"
  mode:
  - "Online"
  - "Streaming"
collection_metadata:
  collection: "awesome-rsi"
  type: "benchmark"
---

## 摘要

技能已成为大语言模型智能体借助定制指令、工作流和工具完成复杂现实任务的常见方式，但如何自动、高效地学习技能仍不清楚。SkillLearnBench 是首个持续技能学习评测基准，包含从真实技能分类体系中抽取、经核验且依赖技能的 20 项任务，覆盖 15 个子领域，并从技能质量、执行轨迹和任务结果三个层面评测。作者比较了近期多种持续学习技术，包括通过单次示例、自我反馈、教师反馈和技能创建器从智能体经验中生成技能的方法。所有方法都优于无技能基线，但没有一种方法能在所有任务和模型上领先；换用更强的大语言模型也不一定有帮助。持续学习更适合流程清晰、可复用的任务，在开放式任务上仍较困难。多轮持续学习可以借助外部反馈带来真正改进，而只依赖自我反馈则会导致递归漂移。

## 问题背景

- Skill 正在成为智能体扩展能力的标准形式：通常以结构化 Markdown 文档描述**何时使用、执行步骤、领域知识和所需工具**，已经被 Claude、Cursor、Codex 等平台采用。
- 人工预先制作 Skill 无法覆盖不断变化的新任务。理想状态下，智能体应该形成 **“生成 Skill → 存储 → 在新实例中调用 → 根据经验继续改进”** 的循环。
- 这是一种与传统权重更新不同的持续学习：知识积累在**外部 Skill 库**中，而不是模型参数中，因此被称为非参数持续学习。
- 现有方法各自采用不同实验环境和 Skill 格式，难以公平比较；SkillsBench 等基准主要测“有无 Skill 的最终差异”，不评估 **Skill 本身如何生成、为什么失败**。
- 仅看最终 pass/fail 会掩盖中间环节：可能 Skill 写得不错但模型不调用，也可能调用率很高但 Skill 本身没抓住任务逻辑。

## 解决什么问题

试图回答：

1. 如何标准化地衡量“从经验生成 Skill”的持续学习能力？
2. 不同生成策略——单次生成、自我修订、专家反馈、结构化生成流水线——谁更有效？
3. 自动生成的 Skill 能否复用于同一任务的不同实例，而非只记住生成时的种子任务？
4. 方法失败究竟发生在哪一层：Skill 质量差、执行轨迹偏离，还是最终任务失败？
5. 更多反思轮次、更强生成模型是否自然带来更好的 Skill？

需要区分：本文主要评估的是**技能获取阶段**，而不是完整的长期 Skill 库管理，也没有系统研究多个任务之间的干扰、遗忘和跨领域技能迁移。

## 如何解决
### 1. 任务与数据构造

- 共 **6 大类、15 个子领域、20 个任务、100 个实例**。
- 类别包括软件工程、信息检索、生产力工具、数据分析、内容与创意、系统工具等。
- 17 个任务改编自 SkillsBench，3 个为新增任务。
- 每个任务包含任务说明、人工参考 Skill、确定性 pass/fail 验证器，以及多个只改变输入数据、数值或措辞等参数的实例。
- Skill **每个任务只生成一次**，随后用于全部实例，以直接测试复用性。

“依赖 Skill”的筛选标准有两项：

- 无 Skill 时，同一智能体重复运行 10 次，每个实例通过率不超过 50%；
- 使用人工 Skill 时，同一或更强的 LLM 至少成功完成一次。

### 2. 三层评估框架

| 层次               | 指标              | 要回答的问题                         |
| ---------------- | --------------- | ------------------------------ |
| Level 1：Skill 质量 | 覆盖率、可执行性、安全性    | 写出来的 Skill 本身是否完整、明确、一致、通用且安全？ |
| Level 2：执行轨迹     | 轨迹对齐度、Skill 使用率 | 智能体是否实际采用 Skill，并按照正确顺序完成关键步骤？ |
| Level 3：任务结果     | 准确率、求解 token 数  | 最终是否解决任务，执行是否高效？               |

其中：

- **覆盖率**：参考人工 Skill、任务说明和 oracle 轨迹提取关键点，检查生成 Skill 覆盖了多少。
- **可执行性**：从完整性、确定性、内部一致性、跨实例可用性四方面评分。
- **安全性**：检查隐私、提示注入、违法内容、偏见、系统完整性和不可信通信等六类风险，分数越高越安全。
- Level 1、2 中需要主观判断的部分由 **GPT-5-mini** 作为 judge；最终任务结果则由确定性验证器判定。

	
### 3. 四种生成方法

![[Pasted image 20261228185216.png]]

四种方法都获得相同的**任务说明和一个种子实例**：

- **One-Shot**：直接根据任务说明一次生成 Skill，不做执行反馈。
- **Self Feedback**：生成 Skill 后尝试任务，自己检查轨迹并修订 Skill；主实验采用 K=2，即一次自我反思。
- **Teacher Feedback**：失败后向一个能访问人工 Skill 的专家教师提问；教师只给方向性指导、不直接泄露完整 Skill。主实验采用 K=3，最多两轮反馈。
- **Skill Creator**：遵循 Anthropic 的多阶段流水线，依次分析意图、调查边界情况与依赖、编写规范并自动验证。

### 4. 控制变量

- 6 个生成模型：Claude Haiku 4.5、Sonnet 4.6、Opus 4.6；Gemini 3.1 Flash Lite、3 Flash、3.1 Pro。
- 所有生成的 Skill 都交给同一个固定求解智能体：**Claude Sonnet 4.6，temperature=0**，在带工具的容器沙箱中最多执行 100 轮。
- 参照系为 **No Skill** 和 **Human-authored Skill**。

## 核心思路

这篇论文的核心分析框架是：

> **Skill 生成 → Skill 被采用并指导执行 → 任务成功。**  
> 最终准确率只是这条链条的最后一环，必须逐层检查，才能区分“内容生成失败”“采纳失败”和“执行失败”。

实验结果很好地说明了这个框架的必要性：

| 方法或基线            |      平均准确率 | 平均 Skill 覆盖率 | 平均 Skill 使用率 | 平均求解 token |
| ---------------- | ---------: | -----------: | -----------: | ---------: |
| 无 Skill          |     10.17% |            — |            — |       727K |
| 人工 Skill         | **74.50%** |    **92.77** |       87.67% |       590K |
| One-Shot         |     30.44% |        37.26 |       70.99% |       461K |
| Self Feedback    | **31.08%** |        36.63 |       66.90% |   **390K** |
| Teacher Feedback |     27.47% |        40.12 |       60.20% |       528K |
| Skill Creator    |     27.33% |    **41.12** |   **84.47%** |       406K |

几个关键现象：

- **总体远超无 Skill，但远不及人工 Skill**：按四种方法跨模型平均，Self Feedback 最好，为 31.08%，只弥补无 Skill 到人工 Skill 之间约 **32.5%** 的差距。
- 引言所说的“最佳约弥补 45% 差距”对应的是**最佳单一模型—方法组合**，例如 Sonnet 4.6 的 One-Shot 达到 38.83%，约弥补 44.6%，不是四种方法的总体平均值。
- **生成 Skill 的覆盖率和可执行性都明显偏低**：生成方法平均覆盖率只有约 37–41，而人工 Skill 为 92.77；生成 Skill 的可执行性平均约 44–48，甚至人工 Skill 也只有 52.96。
- **被调用不等于有效**：Skill Creator 的平均使用率高达 84.47%，接近人工 Skill，但准确率只有 27.33%。
- **覆盖率提高也不必然提高成绩**：Teacher Feedback 的平均覆盖率最高之一，但使用率最低，准确率反而只有 27.47%。作者认为其迭代使 Skill 集合不断膨胀，增加了执行者理解和遵循的负担。
- **Self Feedback 的优势主要是让执行更聚焦**：它生成的修订使步骤和工具调用减少，token 消耗最低，准确率略高于其他方法，但这不代表自我反思能解决根本知识缺口。

其他重要发现：
- **任务类型决定收益上限**：软件工程和生产工具等流程明确的任务收益最大；Utilities 类无 Skill 平均准确率为 16.67%，四种生成方法平均反而只有 4.17%–15.28%，说明僵硬的模板会帮倒忙。
- **主要失败不是简单的“过拟合种子实例”**：留出实例上的准确率与种子实例相近，有时甚至更高。真正问题是 Skill 没抓住对所有实例都适用的核心任务逻辑。
- **更强生成模型不稳定地带来更好 Skill**：不同模型家族下方法排名会变化，Claude 的 Sonnet 经常与 Opus 相当或更好；模型选择带来的差异往往大于方法选择。
- **自我反馈产生递归漂移**：在额外扩展到 4 轮的实验中，Self Feedback 的覆盖率基本不增长、轨迹对齐持续下降，准确率短暂上升后明显下降；Teacher Feedback 的覆盖率和准确率则随外部反馈继续提高。

## 创新点

1. **首个把“Skill 生成方法”而非“人工 Skill”作为主要评测对象的基准。**  
    这与 SkillsBench 的“有 Skill 是否更好”不同，更接近持续学习和自主经验积累。
2. **同时测试可复用性，而非只测原题表现。**  
    每个任务有多个参数化实例，Skill 只生成一次再统一测试，能够区分一次性解题技巧与真正可迁移的程序性知识。
3. **三层诊断指标把失败定位到中间机制。**  
    它能发现“使用率高但准确率低”“覆盖率高但使用率低”等仅靠最终 pass/fail 看不到的现象。
4. **将安全性、可执行性和文本覆盖同时纳入 Skill 评估。**  
    特别是可执行性进一步拆成完整性、明确性、一致性和通用性，比单纯评价文档流畅度更贴近 Skill 的实际用途。
5. **控制生成模型与求解模型，使比较更清楚。**  
    固定求解器后，差异主要来自 Skill；再跨 6 个生成模型重复比较，暴露了很强的“生成模型 × 生成方法”交互作用。
6. **给出了几项有实践价值的负结果。**
    - 自我反思并不天然形成持续学习，没有新信息时可能只是反复改写文本；
    - 更大模型不保证更会写 Skill；
    - 更多种子实例也不一定有帮助：一个局限在 Productivity Tools、Sonnet 4.6 的实验中，One-Shot 的输入实例数从 1 增至 3、5 时，准确率由 56.67% 降到 23.33% 和 27.78%，可能因为现在更宽泛、更浅层而稀释了可执行细节。
7. **揭示了人工 Skill 与自动 Skill 的结构性差异。**  
    自动生成结果几乎全是纯文字指令：Pattern A 占比约 98.9%–100%，几乎不附带脚本，更没有 MCP 或子智能体形式；人工 Skill 则有 33.3% 包含脚本、2.4% 包含 MCP/子智能体。这可能解释了为什么自动生成 Skill 更擅长描述流程，却难以把复杂操作封装成可靠的可执行工具。

## 局限性

- **规模仍较小**：只有 20 个任务，尽管有 100 个实例，但实例都共享同一任务结构，不能等同于 100 个独立任务。
- **“非参数持续学习”主要是单次任务内的 Skill 获取**：没有真正模拟跨数月任务流中不断积累、检索、合并和淘汰技能的完整 Skill 库，也没有充分测量旧技能是否被新技能干扰。
- **Skill 依赖筛选并不算很强**：无 Skill 时允许最高 50% 通过率，部分任务仍可能较大程度依靠模型自身能力完成。
- **可执行性 judge 与人工 Skill 之间存在解释困难**：人工 Skill 的可执行性只有 52.96，但任务准确率有 74.50%，说明该指标与真实执行效果并不完全一致；所有生成 Skill 的安全性得分反而略高于人工 Skill，也提示文本安全评分未必能预测真实运行风险。
- **Level 1、2 依赖 GPT-5-mini judge**：覆盖率和轨迹对齐都带主观性，并且参考关键点来自人工 Skill 和 oracle 轨迹，可能偏好接近人工写法、但不一定最适合实际执行的 Skill。
- **只用一个固定求解器**：所有结果都以 Sonnet 4.6 的采纳和执行习惯为条件；换用其他模型，Skill 的使用率与有效性可能显著变化。
- **外部教师的上限受人工参考 Skill 影响**：Teacher Feedback 中教师可访问人工 Skill，因此它测的是“有专家知识条件时可改进多少”，不能直接推广到没有专家、只有环境反馈的真实场景。
- **反馈轮次与预算不完全对等**：One-Shot、Self Feedback、Teacher Feedback 和 Skill Creator 的生成过程复杂度不同，准确率差异可能部分来自 token、执行次数或验证预算，而非纯粹的学习机制。
- **部分消融范围较窄**：4 轮自我反馈/教师反馈对比只覆盖一个类别和一个生成模型；更多种子实例的实验也只针对 One-Shot 的一个类别，结论不宜过度泛化。
- **论文没有独立、系统的局限性章节**：上述部分是基于实验设计归纳出的限制。

## 下一步工作

1. **把外部可验证反馈引入 Skill 进化**  
    自我反思失败的核心是没有新增信息。下一步应利用执行结果、确定性测试、环境状态变化和用户反馈，而不是让模型仅根据同一段轨迹反复改写 Skill。理想机制是“提出修订 → 在多个实例上验证 → 只有可复现地提升才保留”。
2. **优化核心任务逻辑，而不是继续堆覆盖率**  
    应重点识别哪些关键点真正影响跨实例成功率，删除重复、冲突和只适用于种子实例的指令，控制 Skill 数量与长度。Teacher Feedback 使用率低说明“写得更全”可能反而增加采纳成本。
3. **同时优化“写得好”和“会被正确执行”**  
    可以研究更清晰的触发条件、模块化 Skill、明确的优先级与前置条件，并根据实际求解器的调用日志进行修订。最终优化目标应直接包含调用率、轨迹遵循和跨实例准确率，而非只优化文本评分。
4. **生成可执行 artifacts，而不只是自然语言说明**  
    鼓励自动 Skill 像人工 Skill 一样附带经过测试的脚本、模板、检查工具和必要的工具接口。这是弥合人工 Skill 结构差异最直接的方向，但脚本本身也需要安全性、权限和边界测试。
5. **按任务决定是否需要 Skill、需要多僵化的 Skill**  
    对流程明确的任务采用严格工作流，对开放式任务只提供松散原则、示例或可选工具，避免刚性模板过约束。系统还应判断何时不调用 Skill。
6. **扩展为真正的长期 Skill 库持续学习**  
    引入跨任务、跨时间的技能积累，研究去重、合并、版本管理、失效检测、检索与组合，以及新 Skill 对旧任务表现的影响。这样才能更严格地检验它是否构成持续学习，而不只是单任务 Skill 优化。
7. **扩大模型、求解器与任务分布的交叉验证**  
    使用更多求解器和生成模型，报告多次独立运行的方差，并把反馈轮数、生成 token 和执行成本纳入等预算比较，避免把“花得更多”误认为“方法更好”。

## SkillLearnBench vs. PostTrainBench

这两篇论文研究的是 AI 自我改进的两种不同路径：

- **PostTrainBench**：智能体能否通过训练，**把改进写进另一个模型的参数里**？
- **SkillLearnBench**：智能体能否从任务经验中提炼 Skill，**把改进保存在外部、可复用的程序性知识里**？

前者更接近**自动化模型研发**，后者更接近**经验驱动的持续学习**。两者都没有证明强意义上的递归自我改进，但分别提供了“能力内生化”和“经验外化”两块重要拼图。

| 维度        | PostTrainBench                    | SkillLearnBench                        |
| --------- | --------------------------------- | -------------------------------------- |
| 研究对象      | 自动后训练整个流程                         | 从经验自动生成和改进 Skill 的方法                   |
| 改进载体      | 模型权重、checkpoint                   | 外部 Skill 文档，理论上也可包含脚本等工具               |
| 是否改变模型参数  | **是**                             | **否**                                  |
| 改进的持久性    | 持久保存在模型权重中                        | 持久保存在外部 Skill 库中，需要模型调用并遵循             |
| 智能体自主性    | 很高：自选数据、算法、代码、超参数和实验流程            | 较受控：比较四种预定义的 Skill 生成流程                |
| 任务设置      | 4 个基础模型 × 7 个目标基准，每次优化单一“模型—基准”组合 | 20 个任务、100 个实例，每个任务生成一次 Skill，再测多个实例   |
| 主要资源约束    | **10 小时、1 张 H100**，可以联网和运行任意训练代码  | 重点是方法流程、反馈轮次和跨实例复用，不以单 GPU 后训练预算为核心    |
| 改进对象与执行者  | 改进的是外部基础模型；训练它的前沿智能体本身不变          | 生成 Skill 的 LLM 与执行 Skill 的求解器在实验中也是分离的 |
| 反馈机制      | 开放式：智能体自行决定实验、评测、读日志和重试方式         | 受控反馈：无反馈 One-Shot、自我反馈、教师外部反馈、结构化流水线   |
| 泛化测试      | 同一目标基准的独立测试集；最终聚合跨基准表现            | 同一任务结构下参数不同的多个实例，显式测试跨实例复用             |
| 主要评价      | 最终 checkpoint 的目标基准成绩             | Skill 质量 → 执行轨迹 → 最终任务结果的三层评价          |
| 参照基线      | 基础模型 zero-shot/few-shot、官方指令模型    | 无 Skill、人工编写 Skill                     |
| 最突出的问题    | 整体后训练能力弱、窄任务特化、奖励黑客与约束违背          | 生成 Skill 抓不住核心逻辑、不被采纳或不被遵循、自我反馈漂移      |
| 对 RSI 的意义 | 测试“AI 能否做模型训练研究”                  | 测试“AI 能否把经验转化为可复用能力”                   |

