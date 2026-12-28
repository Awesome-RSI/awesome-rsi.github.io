---
title: "RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement"
authors:
- "Lucian Gu"
- "Hugo Liu"
- "Phoenix Yang"
- "Qianjun Pan"
- "Harold Liu"
- "Daniel Zhao"
- "Tong Li"
- "Bob Ye"
- "Cyrus Lin"
- "Gilfoyle Xu"
- "Yan Qiao"
- "Orleans Ou"
- "Kai Chen"
year: 2026
published_at: "2026-12-11"
abstract: |-
  Whether an artificial intelligence (AI) system can learn from its own research experience to become a stronger researcher, and ultimately accelerate its own improvement, is one of the defining open problems of the field. As frontier agents begin executing long-horizon machine learning and scientific workflows, turning self-improvement (SI) and recursive selfimprovement (RSI) from speculation into empirical science has become a central challenge. Yet existing evaluations leave a major blind spot: autonomous research benchmarks freeze the agent and grade only a single task outcome, whereas agent self-evolution benchmarks rely on short, simplified tasks that neither reflect real research complexity nor test whether gains transfer or compound. We introduce RSI-Compass, an open, extensible evaluation framework and benchmark suite for measuring autonomous research, self-improvement, and recursive self-improvement under leakagefree controls. RSI-Compass separates how many rounds an agent improves itself (from baseline research at Tier 0 and single-round self-improvement at Tier 1 to a controlled, held-out protocol for recursive acceleration at Tier 2) from how far those gains generalize across paired research problems. Its v0.1 release spans ten long-horizon research tasks across five coupled families covering model post-training, multimodal training recipes, agent harness engineering, and AI for science (AI4S), backed by containerized verification and independent policy auditing. Evaluating six frontier research systems and three distinct self-evolution paradigms uncovers three main findings:(i)no single frontier system dominates across AI systems and scientific discovery;(ii)outer-loop self-improvement reliably boosts long-horizon research, enabling a mid-tier agent to rival or surpass stronger static frontier systems; yet(iii)naive evolution is brittle, as aggressive updates trigger negative transfer when target models scale up and harness gains attenuate across environments. Built to be plug-and-play and algorithm-agnostic, RSI-Compass provides open tasks, verifiable containers, and a live leaderboard for researchers building and benchmarking the next generation of self-improving agents.
arxiv_id: "2612.18769"
doi: "10.48550/arXiv.2612.18769"
url: "https://arxiv.org/abs/2612.18769v1"
pdf: "https://arxiv.org/pdf/2612.18769"
github:
- "https://github.com/hypervolve-ai/rsi-compass"
research_directions:
- "Artificial Intelligence Applications"
research_keywords:
- "Self-Evolving Models"
- "Multimodal Learning"
- "recursive self-improvement"
- "negative transfer"
- "human development"
- "autonomous research"
- "benchmark suite"
- "scientific discovery"
citation_count: 1
citation_source: "OpenAlex"
citation_checked_at: "2026-12-28T05:25:54Z"
metadata_sources:
- "pdf"
- "openalex"
extracted_at: "2026-12-28T05:25:47Z"
warnings:
- "arXiv 元数据获取失败：HTTP 429（请求受限，请稍后重试或配置 API Key）: Rate exceeded."
- "未识别到机构；该论文可能未使用编号机构格式，且外部数据库无机构数据"
---

## 摘要

人工智能（AI）系统能否从自身的研究经验中学习，成为更强大的研究人员，并最终加速自身的改进，是该领域的决定性开放问题之一。随着前沿代理开始执行长期机器学习和科学工作流程，将自我改进（SI）和递归自我改进（RSI）从推测转变为实证科学已成为一个核心挑战。然而，现有的评估留下了一个主要盲点：自主研究基准冻结智能体并仅对单个任务结果进行评分，而智能体自我进化基准依赖于简短、简化的任务，这些任务既不反映真实的研究复杂性，也不测试收益是否转移或复合。我们推出 RSI-Compass，这是一个开放、可扩展的评估框架和基准套件，用于衡量无泄漏控制下的自主研究、自我改进和递归自我改进。 RSI-Compass 将代理自我改进的轮次（从第 0 层的基线研究和第 1 层的单轮自我改进，到第 2 层的递归加速的受控、保留协议）与这些收益在配对研究问题中的推广程度分开。其 v0.1 版本跨越五个耦合系列的十项长期研究任务，涵盖模型后训练、多模式训练配方、智能体利用工程和人工智能科学 (AI4S)，并由容器化验证和独立策略审计提供支持。评估六种前沿研究系统和三种不同的自我进化范式揭示了三个主要发现：（i）没有单一的前沿系统在人工智能系统和科学发现中占主导地位； (ii) 外环自我完善可靠地促进了长期研究，使中层智能体能够匹敌或超越更强大的静态前沿系统；然而（iii）幼稚的进化是脆弱的，因为当目标模型扩大规模并且利用收益在不同环境中衰减时，积极的更新会引发负迁移。 RSI-Compass 旨在即插即用且与算法无关，为研究人员构建和基准测试下一代自我改进代理提供开放任务、可验证容器和实时排行榜。

## 问题背景

前沿 AI 智能体已经能执行持续数小时的机器学习与科学研发任务，例如模型后训练、训练配方设计、蛋白质建模和智能体框架（harness）工程。同时，一些系统开始积累持久记忆、技能和可修改代码，使“自我改进（SI）”乃至“递归自我改进（RSI，即改进自己的能力也变得更强）”成为可以实证检验的问题。
但现有评测存在明显断层：
- **AI 研发基准只测静态能力**：冻结研究系统 $R$ ，只给最终产物 $T$ （如训练出的模型）打分，无法判断 $R$ 自身是否变强。
- **智能体自演化基准任务偏短、偏简单**：多为编码、网页或办公任务，且往往只在演化所用任务上复测，难以区分“学会了通用研究方法”和“针对特定题目打补丁”。
- **容易把目标优化误认为自我改进**：如果在同一任务上反复调整模型或智能体，提升的可能只是交付物 $T$ ，而不是研究系统 $R$ 从初始状态重新做研究的能力。
- **递归加速缺乏对照**：第二轮比第一轮进步大，不一定说明“更会自我改进”，也可能只是第二轮任务更容易。因此必须在相同预算下与未经过第一轮演化的对照分支比较。

## 解决什么问题

![[Pasted image 20261228164631.png]]

RSI-Compass**（Hypervolve AI 技术报告）试图建立一套评测基准，判断 AI 研究系统究竟是在“把任务做得更好”，还是真的在“改进自己”，以及这种自我改进能否进一步加速。

论文将问题拆成三个层层递进的层次：

1. **Tier 0：研究能力**——未演化的系统 $R_0$​ 能把任务目标 $T$ 优化到什么程度？
2. **Tier 1：自我改进能力（SI）**——经历一轮经验积累和系统更新后，得到 $R_1$​ ，它的研究能力是否真正提升，并能迁移到新任务？
3. **Tier 2：递归自我改进能力（RSI）**——第一轮自我改进后，系统是否变得**更会进行下一轮自我改进**？

其中 Tier 2 的评测协议在本版本中已经锁定，但**实验结果尚未完成**，作者明确说明相关评测仍在进行中。

## 如何解决：RSI-Compass 的设计

主要贡献不是提出一种新的自我改进算法，而是提出一套把“改任务产物”和“改研究系统本身”分开、用近迁移识别过拟合、再用对照实验检验递归加速的评测框架；目前实证重点在 Tier 0 和 Tier 1，Tier 2 的实证检验仍是后续工作。

### 1. 严格区分“研究者”与“研究对象”

- **研究系统 $R=(M_R​,H_R​,M_R​)$** ：底层基础模型、研究流程与工具控制逻辑、持久化知识与技能。
- **目标任务产物 $T$** ：被训练的模型 checkpoint、预测器或 harness。

每次评测都将 $T$ 重置为初始状态 $T_{init}$​ ，并冻结 $R$ 的快照。这样才能保证分数提升来自 $R$ 的变化，而不是继承了上一次训练好的模型或残留代码。

在此之上运行两个循环：

- **内循环（研究）**：冻结 $R$ ，在给定时间、算力预算内优化 $T$ 。
- **外循环（演化）**：只允许 $R$ 从规定的演化任务经验中更新记忆、技能或工作流，生成不可变的新快照 $R_1​,R_2$​ 。

### 2. 将“迁移距离”与“递归轮数”解耦

每个任务族都配成一对：

- **Base（$S_1$​ ）**：用于演化和原位复测，计算 
$$
Δ_{self}​=P(R_1​)−P(R_0​) 
$$
- **Near（S_2​ ）**：保持核心研究范式相近，但改变难度、模型规模、生物机制或运行环境，计算近迁移 
$$
    Δ_{near}​=P_2​(R_1​)−P_2​(R_0​) 
$$

例如，在小学数学后训练任务上演化，再到竞赛数学任务上测试；或在蛋白质稳定性预测上演化，再到序列不重叠的蛋白质结合任务上测试。

### 3. 用双分支对照定义真正的 RSI
Tier 2 设置：
- **处理组**：$R_0​→R_1$​ （已在 $D_1$​ 上演化），再在 $D_2​$ 上演化得到 $R_2^{(1)​}$ 。
- **对照组**：未演化的 $R_0​$ 直接在 $D_2$​ 上演化得到 $R_2^{(0)}$​ 。

两组使用完全相同的预算，并在两组演化都不可见的留出集 $T_{eval​}$ 上评估，采用双重差分（$DiD$）：
$$
\Delta_{\text{RSI}}
=\underbrace{[P(R_2^{(1)})-P(R_1)]}_{\Delta_1}
-\underbrace{[P(R_2^{(0)})-P(R_0)]}_{\Delta_0}.
$$
减去对照组可以抵消“直接在 $D_2$​ 上学习本身就能带来收益”的影响；只有 $\Delta_{\text{RSI}}>0$ 才支持“第一轮演化增强了第二轮演化效率”。针对分数接近上限时的天花板效应，论文还建议同时报告按剩余提升空间归一化的增益和单调进步指标。

### 4. 构建长周期任务套件与防泄漏基础设施

v0.1 包含 **5 个 Base–Near 任务族、共 10 个任务**，单次研究预算为 2–8 小时：

| 任务族               | Base → Near 示例         | 优化对象  |
| ----------------- | ---------------------- | ----- |
| LLM 后训练           | GSM8K → MATH500        | 模型    |
| JEV 多模态决策模型训练     | Decision20K → Mixed40K | 模型    |
| 蛋白质建模             | 稳定性 → 结合/活性            | 模型    |
| DualBrain Harness | 文档检索 → 网页操作            | 智能体框架 |
| 生物分析 Harness      | 组学终端流程 → 生物医学数据分析      | 智能体框架 |

评测基于 Harbor 容器运行：研究容器与验证容器隔离，私有测试集不进入研究环境；部分任务辅以只读 LLM 评审做策略审计，检查是否训练测试集或违规使用外部信息。演化阶段则在断网 CPU 容器中进行，仅允许读取获批的经验包；失败或审计未通过的运行不会被悄悄从分母中剔除。

## 核心思路

把“递归自我改进”从一个笼统的能力叙事，拆成了可证伪的实验命题——先证明能力能跨任务迁移，再证明自我改进的效率本身在提高。

> 不要只看 AI 做出来的模型或产品有没有变好，而要把“做研究的系统”单独拎出来，在目标重置、过程隔离、对照充分的前提下，检验它自己是否变得更会研究。

具体的，

1. **把“研究者 $R$ ”和“被优化的目标 $T$ ”分开**
    - 内循环只改进 $T$ ：训练出更好的模型、写出更好的预测器。这只是研究执行能力。
    - 外循环才改进 $R$ ：更新它的技能、记忆、工作流或提示策略。
    - 每次测试 $R$ 是否变强时，都让 $T$ 从初始状态重来，并冻结 $R$ 的快照。否则，把现成模型接着训练变好，也会被误算成“自我改进”。
2. **用“同族近迁移”防止把背题当进化**
    - 每类任务配一对：Base（演化发生的任务）和 Near（研究范式相近，但难度、模型规模或环境不同的任务）。
    - 在 Base 上变好（$Δ_{self}$​ ）只说明学会了应对该任务；在 Near 上也好（$Δ_{near}$​ ）才说明沉淀了可复用的研究方法。
3. **用三层指标区分“会研究”“会自我改进”“会递归自我改进”**
    - **Tier 0：位置**——当前研究水平 $P(R_0​)$ 。
    - **Tier 1：速度**——一轮演化带来的提升 $\Delta_{\text{SI}}=P(R_1)-P(R_0)$。
    - **Tier 2：加速度**——第一轮演化是否让第二轮演化更有效。这里的关键不是看 $R_1$​ 继续涨分，而是减去一个“未经过第一轮演化、但同样在第二轮任务上演化”的对照组增益（双重差分 $\Delta_{\text{RSI}}=\Delta_1-\Delta_0$），并严格对齐预算、完全留出评测集。
4. **用容器隔离和审计保证因果归因**
    - 演化容器只接触获准的经验，碰不到后续评测数据；研究容器与私有测试验证环境分离，辅以行为审计和预算对齐。
    - 这样分数差异才能归因于“系统 $R$ 被更新”，而不是泄题、额外试错预算或跨轮携带的临时状态。

## 创新点

把**评测对象、对照结构和防作弊机制**重新设计了一遍。

1. 最值得提：把“递归自我改进”变成有对照组的因果检验
2. 2. 将“迁移距离”与“递归轮数”正交化
3. 3. 强制区分“目标产物变好”与“研究系统变好”
4. 把防泄漏和失败语义做成了协议级约束
5. 任务覆盖“模型优化 + 框架优化”和 AI4S，并重视方差而非单次均值

## 局限性

框架设计比较严谨，但**实验完成度、证据广度和“递归自我改进”的实质程度**都有明显短板。

这篇论文作为“评测协议与基准工程”是扎实的，最大的现实贡献是揭示了**原位提升不等于可迁移提升、平均提升之外还要看方差**；但把 Tier 2 协议写进标题和贡献点，容易让标题显得比实证结论更超前。当前证据更支持“技能/工作流层面的自我改进在部分长任务上有效且会过拟合”，还远不足以支持“递归自我改进已被验证”。

### 一、标题主打 RSI，实证却只做到 SI
- **Tier 2 RSI 没有任何实验结果**：双分支 DiD 协议虽然锁定了，但$\Delta_{\text{RSI}}$、多轮轨迹和留出集上的递归加速都尚未实测。因此目前的数据只能回答“自我改进是否有效”，不能回答标题中的核心问题——“递归自我改进是否发生”。
- **Tier 1 实验本身也不完整**：Skills Evolve 缺少 Base 原位（in-task）结果，所以表 5(a) 只有 HyperAgents 和 Hill Climb 两个方法；所谓“10/10 原位提升、15 个中 13 个迁移提升”并不是三种方法在相同矩阵上的完整对照。
- **没有验证多轮漂移与累积误差**：自我改进在第二轮之后可能出现技能膨胀、规则冲突、错误经验固化或对 $D_2$​ 的新过拟合，这些都需要真实的$R_0\to R_1\to R_2\to\cdots$ 轨迹才能判断。

### 二、当前测到的“自我改进”较浅，不等同于模型自身进化

- 三种外循环基线**全部冻结研究者的底层模型权重 $M_R$​** ，只修改文本技能/记忆 $M_R$​ 或工作流代码 $H_R$​ 。
- 因此，现阶段验证的主要是“提示词经验蒸馏 + 流程/代码搜索”的收益。它与持续微调、强化学习或自我重写模型权重的自我演化有明显距离。
- 协议虽然声称与算法无关，但“能接入权重演化”和“已经验证权重演化”是两回事。作者自己也把权重级演化及 $M_R,H_R,\mathcal{M}_R$ 协同演化列为未来工作。

### 三、基线选择与对照还不够充分

- **Tier 1 只从一个中等偏弱基座出发**：只用 GLM 5.3 Flash 做 $R_0$​ ，它有较大提升空间。由此得出“演化后的中档系统能追平或超过静态前沿系统”，不能直接外推到强基座——强系统可能因天花板效应提升更小，也可能更容易出现负迁移。
- **缺少等算力的“不演化”对照**：论文自己也承认还需要 compute-matched no-evolution controls。否则，外循环蒸馏后带来的收益，究竟来自“更好的可复用研究方法”，还是来自更充分的经验总结、额外推理预算或测试时策略变化，归因仍不够彻底。
- **三种演化方法的搜索空间不同**：Skills Evolve 主要写建议性文本，HyperAgents/Hill Climb 会改代码和结构，更新强度和承诺程度不对等。JEV 上的差异（Skills Evolve 正迁移、结构搜索负迁移）可能部分源于这种干预强度差异，而不只是“蒸馏优于结构搜索”。

### 四、“迁移”证据仍偏窄，任务覆盖有限

- 每个家族只有 **1 个 Base + 1 个 Near**，本质上只测了 5 条近迁移路径；没有实证 Cross-Gap（跨领域、跨研究范式）迁移。
- Near 往往只改变一个维度（如数学难度、数据规模或生物机制），其中有的距离其实不算远；而有些变化又很大（蛋白质稳定性→结合、检索→网页交互），导致 Δnear​ 在不同家族间难以直接比较。
- Harness 任务的正向迁移幅度普遍较小且明显衰减（如 BioAnalysis 仅 +0.78 到 +1.84，DualBrain 上 Skills Evolve 仅 +0.27），说明不少改进仍紧耦合于特定执行环境，而不是通用的“研究能力”。
- 跨任务归一化锚点尚未完全锁定，所以作者坚持按各任务原生分数报告。这避免了虚假综合分，但也意味着“某系统整体更强”很难严格量化。
### 五、统计、基线与审计仍有噪声和漏洞

- **Tier 0 存在模型回退（fallback）异常**：表 4 中 Opus 5.5* 的部分异常分数被作者归因于评测时触发了模型 fallback。这说明观测到的系统状态并未完全受控；对自改进评测而言，底层模型或外部服务漂移会直接破坏快照可比性。
- 除 JEV 的 8 次重复外，不少任务看起来仍依赖单次或少量内循环轨迹；2–8 小时长任务本身随机性大，$\Delta_{\text{RSI}}$​ 未来还会叠加两轮相减的方差，显著性检验与所需重复次数并未得到验证。
- **公开测试集隔离依赖 LLM 审计**：两个 LLM 后训练任务能看到公开测试输入，防泄漏主要靠事后 4 个评审检查轨迹。LLM 评审可能漏掉隐蔽的数据记忆、间接标签构造或合规边缘行为，而且 10 个任务中只有 6 个做了策略审计，其余 4 个依赖物理隔离与可选审计。

### 六、成本与可复现门槛很高

一次完整对比要跑 6 个系统 × 10 个长任务，外加多轮演化、多试验重复和失败重测，涉及 H100 GPU 时长及多个闭源前沿模型服务。虽然框架开源、容器固定了环境，但**前沿 API 模型的内部版本漂移、服务限流和昂贵算力**仍会让第三方难以精确复现。

## 下一步工作

先用严格对照把 Tier 2 跑出来，再扩大基座和权重级演化范围，最后补齐远迁移、联合优化与成本核算——其中第一步决定这篇论文能否真正从“SI 基准”支撑起“RSI 基准”的定位。

结合论文第 6 节明确列出的路线图，以及当前实验暴露出的缺口，下一步工作可以归纳为以下几条主线：
1. 最优先：补齐 Tier 1 和 Tier 2 的实证闭环
2. 从“改技能和流程”推进到“改模型权重与协同演化”
3. 补强基座广度、算力对照与混合演化策略
4. 扩展迁移距离、任务类型与联合优化场景
5. 完善成本核算、统计效力与长期治理