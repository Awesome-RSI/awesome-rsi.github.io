---
title: "The Red Queen Gödel Machine: Co-Evolving Agents and Their Evaluators"
authors:
- "Alex Iacob"
- "Andrej Jovanović"
- "William F. Shen"
- "Daniel Burkhardt"
- "Meghdad Kurmanji"
- "Nurbek Tastan"
- "Lorenzo Sani"
- "Niccolò Alberto Elia Venanzi"
- "Jiayi Nie"
- "Ambroise Odonnat"
- "Zeyu Cao"
- "Bill Marino"
- "Xinchi Qiu"
- "Rika Antonova"
- "Nicholas D. Lane"
institutions:
- "University of Cambridge 2NVIDIA 3Flower Labs 4MBZUAI 5Inria *Equal contribution."
year: 2026
published_at: "2026-06-24T18:38:26Z"
updated_at: "2026-10-08T10:42:36Z"
abstract: |-
  Self-improving agents are state-of-the-art on agentic coding benchmarks, yet their search methods assume a stationary evaluation criterion. This ignores a central feature of evolution: species adapt as their environments change with them. We introduce the Red Queen Gödel Machine (RQGM), an evolutionary framework for recursive self-improvement under non-stationary utilities. This allows learned evaluators to improve alongside the agents they guide. On DeepSWE, the RQGM improves over its fixed-evaluator baseline by adding a complementary agent-as-a-judge code-review signal: a co-evolved reviewer grades coder patches to guide search. At low reasoning effort, the RQGM coder passes 82.1% of held-out tasks against the baseline's 75.0%, and nearly matches the GPT-6 Astra model at high effort. In scientific paper writing and reviewing, and Olympiad-level proof writing and grading, co-evolved evaluators provide an evaluation criterion. Anchored to human IMO grades, a co-evolved grader writes its own milestone rubric and exceeds static baselines at a 3x lower search cost, driving the prover to the best mean score. Since the RQGM can modify the search objective across epochs, it can regularize the search. For example, the RQGM reduces self-preference bias via an additional adversarial objective to discover reviewers equally stringent on AI and human work. Guided by these calibrated reviewers, co-evolved writers reach 1.78x-1.86x higher acceptance rates than the baseline under an agent-as-a-judge panel. The RQGM enables self-improving systems where agents and evaluators recursively bootstrap each other beyond static evaluation.
arxiv_id: "2606.26294"
doi: "10.48550/arXiv.2606.26294"
url: "https://arxiv.org/abs/2606.26294v3"
pdf: "https://arxiv.org/pdf/2606.26294v3"
github:
- "https://github.com/SWE-agent/mini-swe-agent"
research_directions:
- "Machine Learning"
- "Artificial Intelligence"
- "Multiagent Systems"
- "Neural and Evolutionary Computing"
- "Evolutionary Algorithms and Applications"
research_keywords:
- "Reasoning"
- "Self-Evolving Models"
- "self-improving agents"
- "learned evaluation"
- "multi-agent systems"
- "au-"
- "coevolution"
- "adversarial regularization"
- "proof writing"
- "code review"
- "research paper writing"
- "search cost reduction"
arxiv_categories:
- "cs.LG"
- "cs.AI"
- "cs.MA"
- "cs.NE"
citation_count: 72
citation_source: "OpenAlex"
citation_checked_at: "2026-12-22T09:45:37Z"
metadata_sources:
- "arxiv"
- "pdf"
- "openalex"
extracted_at: "2026-12-22T09:45:31Z"
nickname: "Red Queen Gödel Machine"
collection_added_at: "2026-08-31"
venue: "arXiv preprint"
publication_status: "preprint"
summary: >-
  Extends archive-based self-improvement so the agent and its utility or evaluator can both evolve, while preserving stable
  selection within each evaluation epoch.
rsi_taxonomy:
  artifact:
  - "Non-parametric"
  - "Harness code"
  - "Context"
  mode:
  - "Offline"
  topology:
  - "Tree"
  selection:
  - "Combined metrics"
  updater:
  - "Teacher"
  source:
  - "Benchmark"
  - "LLM feedback"
  feedback:
  - "Score"
  - "Non-binary"
  - "Non-score"
  - "LLM-as-a-judge"
  frequency:
  - "Batch"
  scope:
  - "General"
collection_metadata:
  collection: "awesome-rsi"
  type: "method"
---

## 摘要

自我改进的智能体在智能体编程基准测试中已达到最先进水平，但它们的搜索方法假定评估标准是固定不变的。这忽视了演化中的一个核心特征：物种在适应环境的同时，也在改变着环境。我们提出了红皇后哥德尔机（Red Queen Gödel Machine, RQGM），这是一个面向非平稳效用下递归自我改进的演化框架，使学习得到的评估器能够与其所引导的智能体共同进步。

在 DeepSWE 上，RQGM 通过引入一种互补的“智能体作为评审”（agent-as-a-judge）代码审查信号，超越了其固定评估器基线：
* 一个共同演化的评审者会对编码智能体（coder）的补丁进行评分，从而引导搜索。
* 在低推理强度下，RQGM 编码智能体通过了 82.1% 的留一测试任务（held-out tasks），而基线为 75.0%，并且几乎追平了高推理强度下的 GPT-6 Astra 模型。
* 在科学论文写作与审稿，以及奥林匹克水平的证明写作与评分任务中，共同演化的评估器提供了评估标准。以对齐人类 IMO（国际数学奥林匹克）评分结果为锚点，共同演化的评分器自行撰写其里程碑式评分量规（milestone rubric），以低 3 倍的搜索成本超越了静态基线，并推动证明智能体（prover）取得最佳平均得分。

由于 RQGM 能够跨周期（epoch）修改搜索目标，因此它可以对搜索进行正则化。例如，RQGM 通过引入额外的对抗性目标来降低自我偏好偏差（self-preference bias），从而发现对 AI 作品和人类作品同样严格的评审者。

在这些经过校准的评审者引导下，共同演化的写作者在“智能体评审团”评估下，取得了比基线高 1.78–1.86 倍的接收率。

RQGM 使自我改进系统成为可能：智能体与评估器相互递归引导、共同超越静态评估的局限。

## 解决什么问题

以 Darwin Gödel Machine（DGM）、Huxley Gödel Machine（HGM）为代表的自我改进系统，通过修改自身代码、保留能提升外部指标的变体来进化。但它们通常假设**评估标准固定不变**，由此带来四个问题：

- 没有直接基准的任务（如论文写作、数学证明写作）难以提供搜索信号；
- 固定评估容易饱和，或被奖励黑客（reward hacking）利用；
- 静态指标覆盖不了代码审查质量、写作质量等维度；
- LLM 评审存在偏见，例如更偏袒 AI 自己生成的文本。

但如果简单地让评估器随智能体一起变，搜索目标就会不断漂移，历史得分失去可比性，还可能陷入“自己出题、自己评分、自我奖励”的闭环。

## 核心思路

自我改进不应只演化“做事的智能体”，还应同时演化“评价做事好坏的评估器”。

> 它借鉴“红皇后假说”——物种必须不断进化，才能应对同样在不断进化的环境。

RQGM 把“评价标准”从固定的外部规则变成受真值约束、分阶段更新的演化对象：
* *每个阶段内部仍是可分析的常规搜索；
* 阶段之间则通过换评估器和清除旧记录来改变选择压力。

## 如何解决

把“评估器也会变”和“每个阶段内目标不变”同时实现。

### 1. 把任务智能体和评估器放进同一个可演化代码库

搜索档案是一棵不断生长的树，每个节点是一个**共享工作区**，里面同时包含：

- 任务智能体，例如编码者、论文写作者、证明者；
- 学习得到的评估器，例如代码评审者、论文审稿人、证明评分器；
- 一个负责修改代码的元智能体（meta-agent）。

扩展节点时，元智能体从父节点出发修改代码，产生子节点。**任务智能体和评估器使用同一套可编辑基础设施**，所以一次修改可能同时让两者受益——实验中大多数被接受的补丁改的正是这种共享代码。相对地，只有打分和流程编排的外层框架固定不动，防止搜索直接篡改评分规则。

### 2. 用“演化纪元”把非平稳问题切成一串平稳问题

两个检查点（checkpoint）之间称为一个演化纪元。在每个纪元内：

- 当前正式使用的评估器被**冻结**；
- 所有任务智能体都按这套固定标准打分；
- 搜索按 HGM 的方式扩展和评测节点。

这样一来，虽然从整个运行过程看效用会变，但**每一个纪元内部仍是标准的固定目标二元结果搜索**，因此可以沿用 HGM 的节点选择与局部理论性质。系统用 Beta 后验的低分位数计算 best-belief（“有把握相信的真实水平”），而不是直接相信噪声很大的平均通过率。

### 3. 只有“在独立真值上更强”的挑战者才能替换现任评估器

在纪元内部，挑战者评估器也可以和任务智能体一起演化；到了检查点，才决定是否“换届”。
换届不看挑战者是否让任务智能体得分更高，而是让它和现任评估器在一个**评估器之外的真值锚点**上比赛，例如：

- 论文审稿：APReS 数据集的人类接收／拒稿决定；
- 证明评分：IMO-GradingBench 的人类评分；
- 代码评审：被接受／拒绝的代码补丁标注或 CRAVE 数据。

哪位评估器的 best-belief 真值分数最高，谁就成为下一纪元的正式评估器；平局保留现任，避免无意义抖动。这样就把“任务智能体想被谁夸”与“谁更接近真实标准”解耦，防止评估器靠迎合生成者上位。评分估计允许有误差时，论文也给出误差界：若每个候选的估计误差不超过 $η$ ，则新评估器相对候选最优者的真值损失至多 $2η$ 。

### 4. 换评估器时做“选择性擦除”，只扔受影响的数据

新评审器上任后，旧评审器打出的分数不能原样保留，否则会把两种不同标准混在一起。RQGM 给每条效用记录标记它的**依赖集合** $\operatorname{dep}(z)$ ：这条记录的产生、采样、回放或评分，是否受某个评估器槽位影响。
替换槽位 m 的评估器时：

- **删除**所有 $m \in \operatorname{dep}(z)$ 的旧记录；
- **保留**不依赖该评估器的记录（例如编码者自己的单元测试结果）；
- **保留**所有代码与产物，不删除节点本身；
- 重新计算节点和子树的统计量。

为了控制重测成本，旧节点不必立刻全部重评，而是之后被搜索再次访问时**按需重评分**；检查点采用指数间隔，以限制累计额外评估成本。消融实验显示，擦除很关键：不做擦除时，换评估器前后的候选排名相关性 $\rho \ge 0.90$ ，新标准很难真正改变搜索方向；做擦除后，排名会持续重排，同时最强谱系的主干仍然保留。

### 5. 在纪元边界施加固定标准做不到的干预

因为效用只在边界改变，RQGM 还能主动“设计选择压力”：

- **互补评审信号**：即使编码本身有测试基准，也加入一个更便宜、更细的代码评审信号。它提供额外区分度，避免搜索只依赖稀疏的二值测试通过／失败。
- **课程学习**：奖励设计实验中不换评审器，而是逐步提高行走任务的障碍难度，让学到的奖励设计能力迁移到跳跃任务。
- **对抗目标纠偏**：更换论文评审器后，把被旧评审器放行、存在自我偏好嫌疑的 AI 论文收集成对抗池；下一纪元不仅要求新评审器在人类标注数据上准确，还要求它拒绝这批 AI 论文。由此筛出对 AI 和人类作品同样严格的审稿人。

### 一个直观例子

以编码为例：

1. 第一纪元里，编码者和当前代码评审者共同修改代码，但所有补丁都按**当前冻结评审者＋固定测试规则**评分。
2. 检查点时，一批挑战者评审者在留出的真实补丁标签上考试，只有比现任更准的才能接任。
3. 新评审者上任后，凡是“因为旧评审者好评而被保留”的分数全部清除；单元测试通过记录不受影响。
4. 搜索接着在新标准下继续扩展。有些过去分数一般的编码方案可能重新受重视，而整体最强的工作区谱系得以延续。
5. 到下一个纪元再重复这一过程。


