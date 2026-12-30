---
title: "RSIBench-Data: Benchmarking Data-Centric Research for Recursive Self-Improvement"
authors:
- "Fanqing Meng"
- "Lingxiao Du"
- "Qiguang Chen"
- "Ziqi Zhao"
- "Haocheng Lu"
- "Mengkang Hu"
- "Michael Qizhe Shieh"
institutions:
- "Evolvent AI 2National University of Singapore ∗Equal contribution. †Corresponding authors. /gtbgithub.com/evolvent-ai/RSIBench-Data/g♀bersibench.co"
year: 2026
published_at: "2026-07-28T15:46:41Z"
updated_at: "2026-07-28T15:46:41Z"
abstract: |-
  Recursive self-improvement requires turning evidence of model failures into better models. Data-centric post-training research entails diagnosing capability gaps, designing and validating training-data strategies, and learning from checkpoint feedback. Can LLM agents automate this loop? Existing benchmarks entangle research decisions with optimization, serving, evaluation, and systems implementation, obscuring agents' research capability. We introduce RSIBench-Data, a controlled benchmark of LLM agents as data-centric researchers with a fixed post-training stack. Agents iteratively revise training-data strategies for a fixed target model; training and serving use Tinker-backed services, official evaluation runs through Harbor and E2B sandboxes, and budgets are fixed across agents. We evaluate four frontier agents on six benchmarks across software engineering, terminal use, scientific question answering, and mathematics. Agents demonstrate core data-centric research capabilities: in 58.33\% of settings, they improve upon the first valid attempt by refining strategies from feedback. However, improvement is inconsistent. Among searches continuing after the best observed score, 78.26\% end with a lower-scoring final attempt, while the rest only recover the same peak. A strong candidate may therefore appear early or midway through a run even as later revisions fail. Trajectory analysis identifies four patterns in stronger runs: accurate hypotheses, validation-grounded supervision, behavior-aligned data, and preservation of strong checkpoints. These findings suggest that current agents can make useful data-centric discoveries but cannot yet translate feedback into consistent improvements. RSIBench-Data provides a measurable, auditable testbed for the research capabilities required for recursive self-improvement. We open-source our code at https://github.com/evolvent-ai/RSIBench-Data.
arxiv_id: "2607.25886"
doi: "10.48550/arXiv.2607.25886"
url: "https://arxiv.org/abs/2607.25886v1"
pdf: "https://arxiv.org/pdf/2607.25886v1"
github:
- "https://github.com/evolvent-ai/RSIBench-Data"
- "https://github.com/thinking-machines-lab/tinker"
- "https://github.com/SWE-agent/mini-swe-agent"
- "https://github.com/anthropics/claude-code"
- "https://github.com/openai/codex"
research_directions:
- "Software Engineering"
- "Natural Language Processing"
- "Artificial Intelligence Applications"
research_keywords:
- "Large Language Models"
- "Self-Evolving Models"
- "AI Agents"
- "recursive self-improvement"
- "mathematical problem solving"
- "software engineering tasks"
- "trajectory analysis"
- "scientific question answering"
- "hypothesis generation"
arxiv_categories:
- "cs.SE"
- "cs.CL"
citation_count: 57
citation_source: "OpenAlex"
citation_checked_at: "2026-12-22T09:46:30Z"
metadata_sources:
- "arxiv"
- "pdf"
- "openalex"
extracted_at: "2026-12-22T09:46:25Z"
nickname: "RSIBench-Data"
collection_added_at: "2026-08-19"
tags:
- "Data-Centric"
- "Research Automation"
rsi_taxonomy:
  artifact:
  - "Non-parametric"
  - "Context"
  - "Other artifact"
  mode:
  - "Online"
  - "Repeated / iterative"
collection_metadata:
  collection: "awesome-rsi"
  type: "benchmark"
---

## 摘要

递归自我改进要求系统把模型失败的证据转化为更好的模型。数据中心的后训练研究需要诊断能力缺口、设计并验证训练数据策略，再从检查点反馈中学习。RSIBench-Data 用固定后训练技术栈，将研究决策与优化、服务、评测和系统实现分离，用于受控地评测大语言模型智能体的数据研究能力。智能体会反复修改固定目标模型的训练数据策略；训练与服务由 Tinker 支持，官方评测在 Harbor 和 E2B 沙箱中运行，所有智能体预算相同。研究在软件工程、终端操作、科学问答和数学等 6 个基准上评测 4 个前沿智能体。58.33% 的设置中，智能体能根据反馈改进首次有效尝试，体现了基础的数据研究能力，但进步并不稳定：在最佳得分之后仍继续搜索的轨迹中，78.26% 最终以更低分结束，其余也只能恢复到先前峰值。较强轨迹通常具备准确假设、以验证为依据的监督、与行为相匹配的数据，以及对高质量检查点的保留。当前智能体已经能够得到有价值的数据中心发现，但还不能稳定地把反馈转化为持续改进。


## 研究动机

现有的自动化后训练（post-training）基准往往把**研究决策**（造什么数据、怎么改策略）和**工程与系统实现**（优化器、超参、推理服务、评测环境）混在一起，难以单独衡量智能体的“数据研究能力”。


## 研究什么问题

LLM 智能体能否自动化“以数据为中心的后训练研究（data-centric post-training research）”——也就是不改动训练算法和系统，只靠不断设计、修正训练数据，来改进一个固定的目标模型？

具体拆解成三个层面：

1. **能力问题**：智能体能否完成一个完整的研究闭环——诊断目标模型哪里不行（提出能力假设）→ 针对性合成/筛选训练数据 → 训练出 checkpoint → 读懂评测反馈并据此修正下一轮数据策略？
2. **归因/测量问题**：以前的后训练基准让智能体同时管数据、超参、优化器、评测代码，模型变好（或变差）时说不清到底是“数据研究思路好”还是“工程实现好”。论文想解决的就是**把“数据研究能力”单独隔离出来测量**。
3. **可靠性问题（实际得到的核心答案）**：智能体用反馈迭代时，是真的在稳定进步，还是只是碰运气？研究结果发现存在明显的 **“发现—可靠性鸿沟”**：它们经常能偶然试出好数据，但很少能把后续反馈稳定转化为更好的数据，越改越差的情况很普遍。

放在更大的背景里，它服务的是**递归自我改进（RSI）**：RSI 要求系统能把“模型失败的证据”转化为“模型能力的提升”，而这篇论文检验的就是这条转化链中最基础的一环——**合成并迭代训练数据**——目前前沿智能体做得怎么样。


## 研究结论

前沿 LLM 已经能像初级研究员一样“撞见”好的训练数据策略，但还远不能像成熟科学家那样把反馈可靠地转化为持续进步；在可控闭环里，峰值保持和及时止损比无限迭代更重要。

1. **当前智能体具备初步的“数据研究”能力，迭代确实能带来真实突破** 在 24 组“智能体 × 基准”设置中，有 14 组（58.33%）后续迭代出的候选超过了第一个有效候选。说明它们不只是机械生成一次数据，而是能利用反馈找到更好的训练数据策略。
2. **存在“发现—可靠性“** 鸿沟”（Discovery–Reliability Gap） 智能体能发现好方案，却不能靠反馈稳定进步。在首次达到最高分后仍继续尝试的 23 组中，**78.26%（18 组）最后一次尝试的分数低于历史峰值**，剩下 5 组也只是回到峰值、从未再创新高。也就是说，最优结果往往出现在早期或中期，后续修改经常越改越差。
3. **“保存历史最优”能兜底结果，但掩盖不了研究过程的不稳定** 最终提交 checkpoint 时挑选历史最佳，可以把早期的好发现保留下来，避免被后面的糟糕尝试拖累；但这只是止损机制，并不代表智能体学会了如何持续改进。同时，选择反馈分与官方评测分平均相差约 3.89 个百分点。
4. **没有任何一个研究员智能体全面领先，表现高度依赖“智能体 × 任务”的特定组合** 四个智能体各有机会拿第一，甚至三个 SWE 子任务分别由三个不同智能体夺冠。训练策略也不是总有正向收益——在 GPQA 和 SWE-bench Multilingual 上，部分微调结果反而低于基座模型。此外，高成本不保证高分（中位成本约 $62.51，峰值搜索后很多花费纯属浪费）。
5. **高质量数据研究有四个共同特征**
    - 准确诊断出目标模型的真实能力缺口（而非在无效方向上小修小补）；
    - 用可执行/可判定的验证信号筛选数据，而非依赖模型自评；
    - 监督数据的行为形式与目标评测行为对齐（如监督粒度、动作类型）；
    - 保留强候选 checkpoint，并具备适时停止或回滚的纪律。 另外，提高研究员自身的推理强度（high → max）在单点测试中能通过“减少尝试次数、做更深的数据构造”提升最终效果。
6. **面对已经很强的指令模型，“自我改进”依然很难** 在额外的同族 RSI 探索实验中（Kimi K2.6 改进 Kimi-K2.6），智能体虽把合成数据流程的分数从 8% 逐步调到 21%，但始终低于未训练基座的 33%，最优候选甚至是一个几乎不更新参数的“空 adapter”。这说明当前智能体的数据研究能力，还不足以在强基线上找到稳定提升的分布。

## 核心思路

把“改进模型”这件事拆成“研究决策”和“工程执行”两部分，锁死工程执行，只让 LLM 智能体像研究员一样反复打磨训练数据，看它到底能不能靠反馈持续把模型教好。

具体展开就是三步逻辑：

1. **剥离干扰，只测“数据研究能力”** 以前评测自动化后训练，让智能体既管数据又管超参、优化器和代码环境，模型变强了根本说不清是数据好还是工程调得好。这篇论文把训练（统一 Tinker LoRA SFT）、评测（统一 Harbor + E2B 沙箱）、基座模型和预算全部固定，智能体唯一能施展拳脚的就是：**“造什么数据、怎么验证数据、下一轮根据反馈怎么改”**。
2. **不是一次性造数据，而是跑“假设—验证—修正”的科研闭环** 它不是测“给你一批数据你选哪些”（如 DataComp），也不是测“一次性模仿生成一批数据”，而是要求智能体走完整的研究循环：
    
    > 观察目标模型的失败证据 → 提出能力缺口假设 → 设计并合成训练数据 → 训练 checkpoint 拿反馈 → 根据反馈修正假设和数据 → 最后在预算内交出自己认为最好的 checkpoint。
    
3. **不只看最终分数，更看“搜索过程是否在进步”** 这是它思路和常规 benchmark 最大的不同：如果只给最终分，靠“多试几次碰运气 + 保留最好那次”也能拿高分。所以作者专门追踪**每一轮候选的分数曲线**，去检验一个更本质的 RSI 问题——**智能体能不能把反馈转化为单调（或至少可持续）的进步？** 也正是这个视角，让他们发现了核心结论：智能体偶尔能“撞见”好数据（58.33% 超过首版），但峰值之后继续改，78.26% 会改得更差——**有发现能力，缺稳定的研究迭代能力**。

## 实验设计

控制变量：锁死训练、推理、评测的全部基础设施，只让智能体改变“数据策略”，从而把成绩差异归因到数据研究能力上。

![[Pasted image 20261230174238.png]]
### 1. 实验矩阵与变量控制

设计了一个 **4（研究员智能体）× 6（目标基准）= 24 组主实验矩阵**，每组取一个预指定的代表性 run：

- **自变量**：研究员智能体系统（底层模型 + Agent 框架 + 推理强度打包比较）。
- **固定项**：
    - 目标模型：`Qwen3.5-35B-A3B-Base`，每次尝试都从同一个基座重新做 **LoRA SFT**（不是在上一个 checkpoint 上叠加训练）。
    - 外部轨迹生成模型：统一用 **Claude Opus 4.8** 生成推理轨迹/工具调用序列（避免 rollout 模型不同带来的混杂）。
    - 训练后端：统一的 Tinker SFT 服务。
    - 资源预算：每次 run 上限 **16 小时 + 500 美元 Tinker 费用**。

### 2. 被试智能体（4 个）

- Claude Code + Opus-4.8（high reasoning effort）
- Claude Code + Sonnet-5（high）
- Codex + gpt-5.6-sol（max）
- Codex + gpt-5.6-terra（max）

### 3. 评测任务（6 个基准）

|**领域**|**基准**|**评测子集/规模**|**执行脚手架**|
|---|---|---|---|
|软件工程|SWE-bench Verified / Multilingual / Pro|各固定 100 题|Mini-SWE-Agent|
|终端操作|Terminal-Bench 2.0|完整测试集|Terminus-2|
|科学问答|GPQA Diamond|固定 100 题|Terminus-2|
|数学|AIME 2026|完整集（每题采样 4 次解码）|Terminus-2|

### 4. 单轮闭环与双层评测（最核心的设计）

每一轮（attempt）严格走同一条流水线：

1. **提交**：智能体提交 message 格式的监督数据 和白名单训练配置 （如 LoRA/学习率相关边界内的选择），并给出它诊断出的能力缺口和策略。
2. **训练与服务**：基准系统自动校验数据契约 → Tinker LoRA SFT → 用统一 sampler 接口部署 checkpoint。
3. **沙箱评测与反馈**：Harbor 在 E2B 沙箱里用官方 verifier 跑评测，返回**受控的选择反馈** （选择分数、任务轨迹、验证器结果、执行错误、token 用量、成本耗时）。
4. **约束**：评测专用的任务、标签、轨迹**严禁混入训练数据**；智能体只能拿公开种子仓库/种子样例和基座诊断信息来造数据。

**双层分数分离**（用于防止智能体直接冲着测试集调参）：

- **Selection 分数**：供智能体迭代和挑选 checkpoint 使用。
- **Official 分数**：预算耗尽或主动停止后，智能体**只能依据历史反馈 挑一个 checkpoint** ，然后在**全新环境的任务实例**上重新跑官方协议得到最终成绩（主指标是官方分，次指标是相对基座模型的提升 ）。
    - _注_：论文在局限性中承认，选择集和官方测试用的是同一个任务子集（只是重新 rollout），并非统计意义上完全隔离的 held-out 题目。

### 5. 分析维度与附加实验

主实验除了比最终官方分，还围绕**过程轨迹**做了几组对比分析：

- **迭代分析**：第一个有效候选 vs 最佳候选、达到峰值后继续搜索的终态（用来验证“非单调退步”）。
- **成本效率分析**：累计 Tinker 花费 vs 选择分曲线、峰值后的无效开支、选中 checkpoint 是否等于历史最佳。
- **机制编码分析**：人工/规则编码每次尝试的“能力缺口诊断、数据来源、验证信号、监督形式”，归纳成功与失败机制。
- **两个补充实验**：
    - **推理强度诊断**：固定其他条件，比较 Claude Sonnet-5 在 SWE-bench Verified 上 high vs max effort 的表现与资源分配。
    - **早期同族 RSI 实验**：换成 Claude Code + Kimi-K2.6 当研究员去改进指令版 Kimi-K2.6（SWE-bench Pro 100 题，预算放宽到 20 小时 / $2000），观察同模型自我改进的轨迹。

### 6. 可审计性与设计局限

所有数据提交、训练配置、checkpoint 和反馈都留结构化日志，支持复盘“哪次数据决策导致了分数变化”（代码已开源）。 **设计上的局限**主要是：每组只跑 1 次（无法排除随机波动）、官方分与选择分共享任务子集（只测了新环境下的表现，没测对全新题目的泛化）、以及“研究员身份”把模型/scaffold/推理强度绑在了一起。

## 创新点

与已有工作（如 DataComp、DataEnvGym、PostTrainBench）的对比，这篇论文的创新点主要体现在以下四个方面：
### 1. 提出了新的评测靶点：面向 RSI 的“以数据为中心的研究员”角色

以往工作要么评测**单次数据筛选/清洗**（DataComp、Curation-Bench），要么评测**端到端自动化后训练**（PostTrainBench、Agent² RL-Bench，智能体连超参、训练代码一起改）。 本文首次把中间这一层独立出来作为一个明确的评测目标——**数据研究员（data-centric researcher）**：智能体既要做能力缺口诊断、设计可复用的数据合成策略、执行可验证的数据生成，又要根据反馈闭环修正，而不是只做孤立的“数据策展”或盲目的“全流程调参”。

### 2. 基础设施强隔离 + 可审计的协议设计（方法/基准层面创新）

- **服务级隔离的训练/推理/评测边界**：这是论文对比表中强调的核心区别。所有智能体共用 Tinker LoRA SFT、共享 sampler 和 Harbor–E2B 官方验证器，且只能通过**白名单配置接口**提交产物，**不能提交或修改训练代码**。相比之下，DataComp、DataEnvGym、PostTrainBench 等都没有在服务层面同时做到训练/推理/评测隔离。
- **严格的 train/eval 数据隔离与防作弊约束**：明确划定公开种子与评测保护材料的边界，防止智能体把评测题或答案直接塞进训练集走捷径。
- **过程可审计（Auditable）**：不只给一个最终分数，而是把每一轮的假设、数据策略、配置、checkpoint、选择反馈全部结构化记录，使“分数变化是由哪次数据决策引起的”可以被回溯归因（论文表 1 中唯一同时满足 6 项协议标准的基准）。

### 3. 评估视角创新：从“终点分数”转向“迭代轨迹的单调性与发现-可靠性”

传统基准主要衡量“最后交出的模型好不好”，这篇论文把**搜索动态（search dynamics）本身作为研究对象**：

- 首次系统量化了 **“发现—可靠性鸿沟”（Discovery–Reliability Gap）**——用“首次尝试超越率（58.33%）”和“峰值后回归率（78.26%）”这对指标，揭示出“保留历史最优”掩盖了底层研究过程的非单调性。
- 引入 **“选择分数 vs 累计 Tinker 成本”曲线**和**峰值后无效支出**分析，把“会不会及时止损、会不会挑 checkpoint”也纳入数据研究能力的评价维度。

### 4. 实证与机制层面的新发现

- 打破了“同一任务家族有相同迭代规律”或“某个智能体全面最强”的直觉，证明起决定作用的是**具体的“智能体 × 基准”交互**。
- 提炼出强数据研究运行的**四条过程机制**（真实能力缺口诊断、可验证信号嵌入、监督行为对齐、历史最佳保留），并通过**推理强度对照**和**同模型族 RSI（Kimi-K2.6 改 Kimi-K2.6）早期实验**拓展了讨论边界——后者直接展示了在强指令模型基线上做自我数据改进的现实难度。

## 局限性

### 一、论文明确承认的局限性（Section 6）

1. **没有证明“自适应泛化”（Adaptive Generalization）** 智能体用来迭代和挑选 checkpoint 的“选择集”，与最终打分的“官方测试集”**用的是同一批任务子集**（只是换了全新环境重新评测），并不是统计意义上真正隔离的 held-out 题目。因此最终分数只能说明模型在新环境实例上的表现，不能证明这些训练策略能泛化到真正没见过的题目上。
2. **单次运行，缺乏统计稳定性证据** 每个“智能体 × 基准”只跑了 1 个预指定的代表性 run，而智能体的搜索轨迹、LLM 采样都有很大随机性。目前无法确定 46%、53% 这些分数是稳定水平还是单次运气，也没有置信区间或显著性检验。
3. **固定子集与任务覆盖的局限** 为了控制沙箱和训练成本，6 个基准中有 4 个只取了固定 100 题子集，覆盖面有限，评测结果对题目抽样的敏感性未知。
4. **“研究员”变量打包，无法干净归因** 比较的四个研究员实际上是“底层大模型 + Agent 框架（Claude Code / Codex）+ 推理强度（high / max）”的组合包。比如 Codex gpt-5.6-sol 赢了，说不清是 gpt-5.6-sol 本身更会研究，还是 Codex 脚手架或 max 推理强度带来的优势。
5. **机制分析只是相关性观察，不是因果消融** 论文在表 3 明确注明，总结的四大机制是“过程层面的观察，而非单因子因果消融”（比如改进了数据的同时，训练配置或步数也可能变了）；推理强度的对比也只是单次运行差异，作者专门提醒“不应解释为完全隔离的因果估计”。

### 二、研究暴露出的核心未解问题

1. **反馈利用的非单调性（最核心的开放问题）** 智能体为什么会在看到更多反馈后，反而提出更差的数据策略？是诊断错了因果、过拟合了上一轮反馈、还是数据分布改动牵一发动全身？论文只量化了现象（78.26% 峰值后退步），**没有给出根本机制解释，也没有解决它**。
2. **强基线 / 同模型自我改进尚未走通** 在 Kimi-K2.6 改进 Kimi-K2.6 的实验中，所有 checkpoint 都低于未训练基座（最佳 22% vs 基座 33%）。这引出一个未解问题：对于能力已经很强的指令模型，当前的数据合成范式（如蒸馏外部强模型轨迹）是否天然容易拉低其原有能力？真正的同模型递归自我提升门槛在哪里？
3. **可验证奖励与数据有效性的错位** 不少数据在训练前看来自洽合理（如模型自己 rollout 的成功轨迹、SWE-smith 轨迹转换），训练后却无效或退化（如格式转换丢消息导致训练损坏、窄覆盖模仿导致分数下跌）。如何在不靠大量试错训练的情况下，**低成本预判一批训练数据是否有益**，仍然是空白。
4. **成本、预算与搜索深度的权衡缺乏通用规律** 花更多钱不一定更好（有的 $363 换 22%，有的 $4.8 换 64%），提高推理强度又是“加深单轮数据质量、减少探索广度”。目前还**没有通用的原则指导如何在有限预算下分配探索（多试几个思路）与利用（深挖一个好思路）**。

## 下一步工作

### 一、论文作者明确提到或暗示的下一步

1. **建立真正独立的留出测试集与多次重复实验** 当前选择反馈和官方评测用的是同一任务子集（只是换环境重跑），且每组只跑 1 个代表性 run。作者明确提出下一步需要**评测方私有的 held-out 数据切分、定期刷新的任务集（防污染）以及多次独立重复运行**，来检验数据策略是真正的泛化提升，还是只对固定任务分布过拟合、结果是否稳定可复现。
2. **拆解“研究员系统”的组成要素** 现在的“研究员”是底层 LLM + Agent 脚手架 + 推理强度的混合体。下一步需要做受控消融，弄清到底是模型能力、框架工具设计，还是推理深度在起决定作用（论文的 high vs max effort 实验只是单点尝试）。
3. **研究更可靠的“停止与回滚”机制，而非盲目堆迭代** 既然 78.26% 的搜索在峰值后会退步，如何设计显式的早停（stopping）规则、历史最佳保护策略和策略回滚机制，让计算预算花在刀刃上，是提升效率的直接方向。

### 二、基于论文发现可延伸的研究方向（推论）

4. **让智能体学会“元研究策略”：从局部微调切换到假设重构** 很多失败的迭代是在同一个错误方向上做局部数据修补（如 Sonnet-5 在 AIME 前 8 轮卡在 15% 以下）。下一步可以研究：如何让研究员识别“局部修改已失效”，主动触发**能力假设层面的重构**，并把成功机制（可验证过滤、行为对齐）固化为内置工作流或 scaffold 模块。
5. **弥合“选择反馈分”与“官方泛化分”的鸿沟** 实验中发现选择峰值与官方分平均差约 3.89 个百分点，且存在小样本策略（如只模仿 10 条轨迹导致覆盖面变窄、分数反而下降）的问题。下一步可研究**如何构建更多样、更抗过拟合的验证反馈信号**，让智能体在开发阶段就能准确预判训练数据的真实泛化效果。
6. **从“改进弱基座”走向“改进强指令模型”与真正的同模型 RSI** 主实验里不少提升来自基座本身很弱的任务（如 Terminal-Bench 基座仅 1.12%），而 Kimi-K2.6 自我改进实验中所有训练都跑输 33% 的未训练基座。这说明对已经很强的模型做增量数据改进难得多——下一步需要探索针对强模型的**增量能力定位、防灾难性遗忘的数据配比、以及何时不该训练（no-op 检测）**。
7. **把边界从 SFT 数据扩展到更丰富的训练经验形式** 本实验主要固定在 LoRA SFT 和白名单配置上。顺着“数据策略不变、优化栈逐步放开”的路线，后续可以扩展到合成 RL 任务/奖励环境、课程式数据配比、或与在线交互式环境生成结合，观察能力边界如何变化。
