# 社区讨论雷达：哪些争论值得写回 Scaling Law 综述？

初版检索日期：**2026-09-16**。当时建立了 **18 条可回溯记录：X 4 条、YouTube 6 条、Reddit 8 条**。其中 8 条达到筛选阈值，7 条作为课程或争议对照，3 条 X 原帖的互动数仍无法核验。这里的日期代表本轮检索时间，**不代表搜索索引中的浏览或投票数就是当日实时数值**。

社区的作用是暴露研究者和使用者尚未解决的问题。技术结论仍需回到论文、作者代码和官方报告：高观看量说明传播广，不能证明方法正确；讨论激烈也不等于结论已被独立复现。完整字段见 [community.json](../sources/community.json)，检索轨迹及未纳入线索见 [community-search-log.md](../sources/community-search-log.md)。

9月至11月增补后共有24条；12月2日新增两个研究事件的三条平台观察，12月7日再增一个事件的两条观察，累计29条。旧计数保留原日期，增补内容见第6–8、10–14节。

## 1. 如何操作化“讨论度高”

第一轮采用明确但保守的编辑筛选阈值：YouTube 搜索索引显示观看数 ≥100,000，或 Reddit 帖子 score ≥100，就标记为 `high_attention_proxy`。这只是优先阅读信号，不是统计意义的“热门”定义，更不是平台全量排名。X 使用明确标注的观看数 ≥100,000 作为同样的阅读优先信号；当前仅 X-04 取得低于阈值的原帖索引观看数，其余三条仍未核验。第三方镜像声称的浏览、点赞不写入 X 指标。

`context_below_screening_threshold` 留给有技术辨析价值的样本，例如 Chinchilla 最优性误读和 Apple 论文的反驳。这样既能采集广泛传播的议题，也能保留小众但必要的异议。阈值只决定检索优先级，不决定论文的科学价值。

所有缺失计数记为 `null`，不是 0。Reddit score 与点赞总数、评论总数不同；某条高票回复不能当作主帖指标。当前没有可靠的评论总量，所以本轮更精确的表述是“可见关注信号”，不能声称测量了完整讨论强度。不同平台的观看、点赞、score 不求和，也不生成跨平台总榜。

## 2. 已观察到的传播样本

下面的计数均为 **2026-09-16 检索时返回的索引快照**；计数本身的采集时间未知。YouTube 读取范围是元数据和说明栏，没有完整观看视频或分析评论区。

| ID / 平台 | 帖子或视频 | 可见关注信号 | 状态与综述用途 |
|---|---|---:|---|
| YT-02 / YouTube | [Dave Plummer explains Deepseek R1](https://www.youtube.com/watch?v=r3TpcHebtxM)，2025-01-27 | 2,436,922 观看；128,000 赞 | 达到阈值；检索 R1 效率叙事 |
| YT-03 / YouTube | [Fireship: Did DeepSeek R1 just pop the AI bubble?](https://www.youtube.com/watch?v=Nl7aCUsWykg)，2025-01-27 | 3,884,394 观看；152,000 赞 | 达到阈值；区分效率改进与“规模失效” |
| YT-01 / YouTube | [AI Coffee Break: s1 / “wait…”](https://www.youtube.com/watch?v=XuH2QTAC5yI)，2025-03-23 | 5,544 观看；335 赞 | 未达阈值；技术解释样本 |
| RD-02 / Reddit | [DeepSeek R1 has been officially released!](https://www.reddit.com/r/LocalLLaMA/comments/1i5p549/deepseek_r1_has_been_officially_released/)，2025-01-20 | score +301 | 达到阈值；基准、实际编码与蒸馏 |
| RD-03 / Reddit | [讨论 Apple 的 The Illusion of Thinking](https://www.reddit.com/r/MachineLearning/comments/1l4nk5s)，2025-06-06 | score +103 | 达到阈值；推理边界与评测混淆 |
| RD-04 / Reddit | [讨论对 The Illusion of Thinking 的反驳](https://www.reddit.com/r/LocalLLaMA/comments/1lbgczn)，2025-06-14 | score +58 | 未达阈值；必须保留的相反解释 |
| RD-01 / Reddit | [New Llama scaling laws?](https://www.reddit.com/r/MachineLearning/comments/1eq95ga)，2024-08-12 | score +48 | 未达阈值；Chinchilla 常见误读 |
| RD-05 / Reddit | [There Will Be a Scientific Theory of Deep Learning](https://www.reddit.com/r/MachineLearning/comments/1sun588/there_will_be_a_scientific_theory_of_deep/)，2026-04-24 | score +263 | 达到阈值；经验规律与机制理论 |
| RD-06 / Reddit | [Thoughts About Scaling Law - Z.ai](https://www.reddit.com/r/LocalLLaMA/comments/1vsf9eg/thoughts_about_scaling_law_zai/)，2026-08-19 | score +519 | 达到阈值；新主张待主源核验 |

补充了与 scaling law 直接相关的研究者讲座和工程复现讨论。课程的阅读价值不依赖达到热度阈值；所有视频均只核验元数据及说明栏。

| ID / 平台 | 帖子或视频 | 索引关注信号 | 接入问题线 |
|---|---|---:|---|
| YT-04 / YouTube | [Jared Kaplan 在 YC 的 scaling 讲座](https://www.youtube.com/watch?v=p8Jx4qvDoSo)，2025-07-29 发布 | 60,347 观看；965 赞 | 研究者如何连接预训练、RL 与计算效率；讲座举行于 2025-06-16 |
| YT-05 / YouTube | [Stanford CS336 2026 Lecture 9](https://www.youtube.com/watch?v=Q15rhEWZPQ4)，2026-04-30 | 12,604 观看；173 赞 | 基础课程入口 |
| YT-06 / YouTube | [Stanford CS336 2026 Lecture 11](https://www.youtube.com/watch?v=vTfEyOyzV9E)，2026-05-19 | 8,699 观看；128 赞 | 同一课程的后续讲授 |
| RD-07 / Reddit | [HF 作者发布搜索复现与 DVTS](https://www.reddit.com/r/LocalLLaMA/comments/1hfw14v/)，2024-12-16 | score +507 | 高关注；生成器、验证器与成本应一起比较 |
| RD-08 / Reddit | [o3 与 test-time scaling 讨论](https://www.reddit.com/r/LocalLLaMA/comments/1hirf2f/)，2024-12-20 | score +142 | 高关注；预算收益与本地部署约束 |

X 原帖另列，避免将“作者权威”误记为“互动热度”：

| ID | 原帖与关联主源 | 本次可验证范围 |
|---|---|---|
| X-01 | [Niklas Muennighoff 发布 s1](https://x.com/Muennighoff/status/1886405528777073134)；[作者仓库](https://github.com/simplescaling/s1)、[论文](https://arxiv.org/abs/2501.19393) | 作者仓库直接链接该帖；原帖 403；发布时间、点赞、回复、转发、浏览均 `null` |
| X-02 | [DeepSeek 发布 R1-Lite-Preview](https://x.com/deepseek_ai/status/1859200141355536422)；[官方公告](https://api-docs.deepseek.com/news/news1120/) | 原帖 URL 被 s1 论文引用，官方公告搜索索引可读；原帖 403；计数均 `null` |
| X-03 | [Jie Tang: Thoughts About Scaling Law](https://x.com/jietang/status/2089941544581403107)；[关联官方 blog](https://z.ai/blog/glm-5.3) | Reddit 与二级报道可回溯同一原帖；X 403，官方 blog 未返回正文；计数均 `null` |

| X-04 | [HF 搜索结果传播帖](https://x.com/kimmonismus/status/1869337064740938145)，2024-12-18 | 原帖索引显示 7,143 Views；直接页面正文未返回；其他未标注数字不解释为赞或转发。与 RD-07 是同一研究事件 |

## 3. 把讨论转成问题驱动的研究脉络

### 3.1 “小模型继续训练有效，是否推翻了 Chinchilla？”

RD-01 的问题有价值，因为它暴露了目标函数的混淆：固定一次训练的 FLOPs，和固定部署尺寸、承担大量推理请求，是不同的优化问题。综述应从“给定训练预算如何分配参数和数据”自然转到“训练与服务的全生命周期怎样分配预算”。[Chinchilla](https://arxiv.org/abs/2203.15556) 提供前一问题的经验建模；[Beyond Chinchilla-Optimal](https://arxiv.org/abs/2401.00448) 将推理需求纳入目标，并检验极高 tokens-per-parameter 区间的外推误差。

因此后续文献的关联不是“小模型反例推翻旧定律”，而是**旧目标没有覆盖部署成本 → 改写成本目标 → 小模型长训练成为合理选择 → 极端区间又需要重新校准拟合**。这段因果链由主源支撑，Reddit 提供的是读者最容易卡住的入口。

### 3.2 “R1 或 s1 便宜，是否说明继续扩大算力没有意义？”

R1 的两条百万观看视频和发布帖显示，方法效率与成本叙事能迅速进入大众讨论；它们不能单独支持“scaling 已失效”。[DeepSeek-R1 报告](https://arxiv.org/abs/2501.12948) 将 RL 训练、推理行为和小模型能力传递放在一起讨论；[s1](https://arxiv.org/abs/2501.19393) 则用已有 Qwen 基座、精选推理轨迹与 budget forcing 展示另一条可控测试时计算路线。

值得写入综述的下一问题是：**新增预算应花在基座预训练、RL、教师轨迹生成，还是每次测试时的额外计算？** 对少量 SFT 样本的计数不能代替全流程成本；R1-Lite-Preview 与正式 R1 也不能被当作同一实验。本雷达不从新闻视频提取训练成本数字或排行榜结论。

### 3.3 “多想会变好”在什么条件下失效？

[Apple 的原研究](https://machinelearning.apple.com/research/illusion-of-thinking) 在受控拼图复杂度中区分低、中、高复杂度表现；[Lawsen 的 Comment v2](https://arxiv.org/abs/2506.09250v2) 质疑输出长度、评分和无解实例等混淆。RD-03 与 RD-04 的争论应转化成一组可验证的问题：预算是否可比，任务是否可解，答案表示是否迫使指数长度输出，工具使用是否改变任务定义？

这条分支不能压成“LLM 不会推理”或“反驳已证明完全没有边界”。原实验和反驳各自限定了论据成立的范围；反驳 v2 本身也说明更正了早期版本的部分内容。综述需要记录版本，并区分**增加计算的收益曲线**与**某个评测协议的失败点**。

### 3.4 2026 年新增的问题：经验规律能否升级为机制解释？

RD-05 链接的 [2026 年观点论文](https://arxiv.org/abs/2604.21691) 主张把可解模型、可处理极限、宏观经验规律、超参数理论和普遍现象连接起来。这为综述增加“为什么会出现这样的指数、在哪些条件下可迁移”的理论分支；它是研究议程，不能写成统一理论已经完成。

RD-06 与 X-03 则是近期候选：它们把部署条件、MoE 与后训练预算放到同一讨论中。不过本轮未取得关联官方 blog 的可读正文，所以**只记录问题，不采纳其中具体新模型效果或架构机制主张**。该事件在两个平台出现，算跨平台传播，不算两次独立技术验证。

### 3.5 “3B 超过 70B”究竟比较了什么？

RD-07 提供了一个比转述标题更有用的研究对话。发帖作者发布基于开放模型的搜索实验，读者马上追问：小生成器之外还有多大的验证器？256 次候选与大模型单次生成相比，是否真的节省计算？作者在回复中说明，未完成严格 FLOPs 比较，并认为大量采样的 3B 系统可能不如 70B 计算高效，但显存需求使其更容易部署。这里的回复是作者对自己实验的补充说明，仍应与正式技术材料一起阅读。[原帖及作者回应](https://www.reddit.com/r/LocalLLaMA/comments/1hfw14v/)。

[作者技术文章](https://huggingface.co/spaces/HuggingFaceH4/blogpost-scaling-test-time-compute) 的生成器、验证器和搜索算法共同构成被测系统。这个案例推动的问题不是“参数已无意义”，而是**在模型放得下、延迟可接受的约束内，如何组合生成和验证计算**。它与[架构与部署](03-architecture-deployment.md)章讨论相同的成本口径问题，又直接承接[推理时预算](05-inference.md)章的搜索分配。

RD-08 将这种技术变化与 o3 的公众讨论联系起来，但社区对尚未公开训练过程的猜测没有足够证据。本综述仅采用其显式提出的预算问题，不采用“预训练已停止进步”之类推断。X-04 的传播标题同样压缩了实验条件，因此一次完整的更新应把**标题 → 作者实验 → 评论追问 → 作者限定 → 综述修订**连起来，而不是只新增一个热门链接。

## 4. 更新时如何保持可比性

每次更新先检索最近 7–30 天，再补充作者回应、勘误和独立复现。以论文 DOI / arXiv ID、canonical URL 合并同一事件；保留旧观测，在新观测中追加计数、访问状态和证据时间，不能把最新数值覆盖成历史事实。

能够获得稳定计数后，可在同一平台、同一时间窗、相近频道或社区内报告中位数、分位数与增长率。当前种子样本具有选择性，尚不具备计算可靠“前 10% 热门”或互动增速的条件。后续若获得平台 API 或用户已授权的可读页面，再补全评论、转发和浏览数据；访问失败继续记 `null`，不推测缺失值。

每条候选只有在主源能回答“修复了哪一项前人限制、实验控制了什么、遗留什么 trade-off”后才进入综述正文。更新优先级依次是：会改变已有结论的反证与勘误、独立复现、改变资源配置的新证据，最后才是单纯高曝光的观点。没有改变认识的新转发，只更新雷达，不反复增加综述段落。

## 5. 本轮局限

本轮是有目的的种子检索，集中于英语社区、LLM 与指定的技术转折；搜索引擎可见性、频道体量、社区人口、标题情绪与历史积累都会影响计数。X 登录限制和 YouTube 评论缺失使跨平台覆盖不对称。中文及非英语讨论、负结果、较小研究团队和不使用社交平台的工作可能被低估。因此本表支持“哪些问题值得进一步核验”，不支持“全领域最受欢迎论文榜”或“社区已达成共识”。

## 6. 2026-09-21 追加观测：机器人迁移的 zero-shot 边界

本次检索覆盖 2026-09-02 至 2026-09-21。下面是独立追加的观测，前面的 2026-09-16 样本与计数保持原义。本轮没有新增可核验的高关注样本；纳入一条低于筛选阈值、但有技术辨析价值的讨论。

| ID | 讨论与关联主源 | 发帖日期证据 | 可见关注度与定位 |
|---|---|---|---|
| RD-09 | [The Birth of the Robotics Scaling Law (Helix 2.5)](https://www.reddit.com/r/accelerate/comments/1wj3owl/the_birth_of_the_robotics_scaling_law_helix_25/)；[Figure 官方报告](https://www.figure.ai/news/helix-2-5-zero-shot-30-home-generalization) | 本轮索引快照明确显示 2026-09-17 | 索引快照 52 分，低于 Reddit 100 分的编辑筛选阈值；计数生成时间未知 |

这条记录保留了两次不同的观测：主研究者在 9 月 21 日检索时看到带明确日期和 52 分的索引结果；直接打开页面时只读到相对时间“5h ago”，没有读到计数。后者的参照时间不明，不能据此改写发帖日期，也不能把两次读取拼成实时互动变化。未完整读取回帖，不概括社区共识。

这个标题带来的研究问题是：**机器人数据规模的收益，究竟跨越了哪一种分布变化？** 官方报告将 zero-shot 限定为未见的环境和对象，任务通过别处收集的数据微调；其对照是相同下游设置下的随机初始化。因此该实验不能直接回答相对于通用 VLM 预训练是否更优。数据规模曲线使用动作预测损失，也不能直接等同于闭环任务成功率的幂律。这些限定来自[报告本身](https://www.figure.ai/news/helix-2-5-zero-shot-30-home-generalization)，仍需独立复现。

相关 X 与 YouTube 链接虽可从公开页面交叉确认，但本轮未取得可核验的平台发帖日期或互动指标，继续留在候选日志，不作为高关注证据。完整查询、访问限制和未纳入候选见[本周检索日志](../sources/weekly-2026-09-21-community.json)；RD-09 的两次观测见[正式社区记录](../sources/community.json)。

## 7. 2026-09-28 追加观测：把当前评测失败与长期外推分开

[RD-10：RSI 讨论](https://www.reddit.com/r/MachineLearning/comments/1wgazy4/rsi_is_not_happening_r/) 的索引明确显示发帖日期 2026-09-14、288 分，达到本雷达 Reddit 的编辑筛选阈值；观测日期为 9 月 28 日，计数生成时间未知。标题是发帖者的概括。关联的[原研究 v2](https://arxiv.org/abs/2607.27191v2) 本轮仅核验摘要与版本：两个案例的观察不能论证 RSI 不可能。评论中的分歧提示应记录模型、任务、预算与人工介入，再讨论外推；评论本身不构成技术证据。本次直接页面没有可见计数，X 与 YouTube 亦未取得新的可核验热度指标，旧观测数值保持不变。

## 8. 2026-10-12 追加观测：小参数量不等于完整系统低成本

检索窗口为 2026-09-21 至 2026-10-12。

| ID | 讨论与关联主源 | 发帖日期证据 | 可见关注度与定位 |
|---|---|---|---|
| RD-11 | [FrogNano 4B 发布讨论](https://www.reddit.com/r/LocalLLaMA/comments/1ww40o2/microsoftfrognano4b2609_hugging_face/)；[原论文 v5](https://arxiv.org/abs/2609.07925v5)、[官方模型卡](https://huggingface.co/microsoft/FrogNano-4B-2609) | 索引明确显示 2026-10-02 | 索引快照 223 分；10 月 12 日观测，计数生成时间未知，达到 Reddit 编辑筛选阈值 |

这条讨论将小模型本地部署与任务课程、工具接口联系起来。[官方模型卡](https://huggingface.co/microsoft/FrogNano-4B-2609)区分“不模仿强模型解题轨迹”和“仍由 AI 生成任务、参考补丁与隐藏测试”。因此值得追踪的是完整生成、训练、验证成本及接口条件，不能由参数小推断总算力最优。本轮核验摘要、版本史、模型卡及部分方法段落，未复现；论文 v1 发布于 9 月 7 日，v5 修订于 10 月 5 日，未完成版本全文差分。10 月 2 日社区帖早于 v5，不能解释成对该修订的反馈。直接页面未显示计数，选读回帖不代表社区共识；本次仅收入雷达与主源索引。

X 原帖身份、日期或有标签的指标仍未核验；YouTube 本轮未获得满足条件的新样本，已检查的旧候选直接访问失败。这些限制不表示没有新讨论。见[本周完整日志](../sources/weekly-2026-10-12-community.json)。

## 9. 2026-10-19 检索：未取得符合条件的新观测

本轮覆盖 2026-09-28 至 2026-10-19，32 条三平台查询未得到可正式追加的观测，既有 21 条记录及历史计数保持不变。Goodfire 的讨论留作候选：Reddit 原链未显示可核验的绝对日期和分数，X 原链返回 403，第三方转述的浏览量不作平台指标。YouTube 转录日期不能替代视频上传日期，缺失计数仍留空。这些访问与核验限制不表示没有新讨论，也不足以改写关于 superposition 或 scaling 的技术结论。见[完整检索记录](../sources/weekly-2026-10-19-community.json)。

## 10. 2026-10-26 追加观测：可读标签是否解释了计算？

本轮覆盖 2026-10-05 至 10-26，24 条三平台查询得到 1 条正式新增。上周未核验的 [Goodfire 原帖](https://www.reddit.com/r/singularity/comments/1x6pc0o/interpretability_might_have_been_solved_by_an/) 现取得明确的 10 月 15 日日期及 887 票索引快照；这不是实时计数，原有 21 条历史观测不变。[作者文章](https://already-clean.goodfire.com/) 自称工作假说，神经元可读性比例依赖阈值，配套技术论文仍标为待发布；[Leo Gao 10 月 17 日的回应](https://www.lesswrong.com/posts/Dkh7pXKjoNWkkxQDz/neural-networks-are-not-already-clean) 则主张用替代激活后的下游行为检验解释，并指出解释神经元尚不等于理解神经元之间的计算。这是证据标准的争论，不能推出可解释性已经解决或普遍 scaling 机制已获证明。X 原链仍为 403，YouTube 旧候选本轮返回 Cache miss；没有指标不等于零关注。 见[完整检索记录](../sources/weekly-2026-10-26-community.json)。

## 11. 2026-11-09 追加观测：外推规模与研发加速分别测量了什么？

本轮32条查询覆盖10月19日至11月9日，追加2条记录。旧22条的计数与观测日期不变；新计数也只是11月9日看到的索引快照，生成时间未知。

[RD-13：Q Labs讨论](https://www.reddit.com/r/accelerate/comments/1xmfv2j/q_labs_research_presents_quadrillionparameter/)的索引显示11月3日、192分。[作者blog](https://qlabs.sh/research/parameters/)中的巨大参数量是外推的集成总量，不是已经训练的单个模型；其[关联论文](https://arxiv.org/abs/2610.37842v1)首发于10月27日。应先区分固定数据下的预算目标与参数口径，再讨论标题中的人类类比。

[RD-14：METR讨论](https://www.reddit.com/r/agi/comments/1xpboa1/metrs_ryan_greenblatt_estimates_ai_is_now/)的索引显示11月6日、132分。[原报告](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/)的1.9倍（95%区间1.5–2.8）是基准能力指数 AECI 增长斜率之比；不同链接函数得到1.1–2.9倍。所报 95% 区间不包含选取哪些模型的不确定性。AI 归因依赖主观判断和大量删节证据，不是公开复现的因果乘数。

X原帖仍有403、YouTube旧候选仍返回Cache miss；没有取得新指标不表示没有新讨论。两条记录均未完整读取评论树。截至当轮观测，Goodfire配套论文在原站仍标为待发布；新回应只入待查。详见本周日志。 [检索与核验记录](../sources/weekly-2026-11-09-community.json)

## 12. 2026-11-16 追踪：从待发布声明到可检查的神经元实验

Goodfire 的[配套技术报告](https://www.goodfire.com/research/neurons-as-an-interpretable-basis/)已公开，原站日期为 11 月 10 日；此前“等待配套论文”的状态应更新。[11月13日Reddit讨论](https://www.reddit.com/r/singularity/comments/1xvb8kj/neurons_as_an_interpretable_basis/)在本轮索引中显示 53 分，低于 100 分阈值。它是 RD-12 既有争论的后续，不新增独立高关注事件或刷新旧计数。

新报告把标签推进到稀疏化和留出替换实验，但推理恢复另用 91M token 的 SFT 与 9M token 的 RL；约 73% 指 486 个神经元极点、固定原路由下的强激活区间模拟，相对于十级 oracle 可恢复损伤上限，不是全模型解释率。

X 发布帖返回 403；[作者访谈](https://www.cognitiverevolution.ai/the-neuron-basis-goodfire-s-curt-tigges-on-agentic-interp-monosemanticity-reverse-engineering/)确认节目身份，YouTube 页面返回 Cache miss，观看数保持未知。计数是本轮取得的索引快照，实际采集时间未知；24 条既有观测不变。Unbundling 的作者讨论已找到，但原帖缺绝对日期和计数，保留待查。 [本周检索及阅读范围](../sources/weekly-2026-11-16-community.json)。

## 13. 12月2日：损失曲线修订与权重编辑的预算对照

新检索保留两个研究事件、三条平台观察：LoopRes 的 Reddit 帖和自改权重研究的 Reddit／YouTube 传播。索引分别显示138分、377分和169,258次观看（7,700个赞）；计数的实际测量时间未知，不能当作12月2日实时热榜。X 原帖访问受限，镜像及作者新闻汇总的数字不升级为平台直接观测；平台访问失败不代表没有新材料。 [LoopRes](https://www.reddit.com/r/LocalLLaMA/comments/1y53dpq/unlocking_the_power_of_loops_in_pretrained_llms/) · [自改权重](https://www.reddit.com/r/Futurology/comments/1y1r33c/261121885_language_models_can_rewrite_their_own/) · [视频](https://www.youtube.com/watch?v=VyzoltTI_NA)

OpenAI 11月22日披露内部代码留出集上的预训练损失；METR 11月24日据此讨论进展。其11月30日修订已把“约7倍”改为依赖拟合的约4–10倍，并加入既有研究集中部署的解释。这是随日历时间变化的损失斜率，不能直接解释为能力或AI生产率倍数。仍需其他语料、训练完成日期和资源投入，METR亦未就预测含义形成共识。 [METR, 11月30日修订](https://metr.org/blog/2026-11-24-interpreting-a-recent-acceleration-in-pretraining-loss/)

12月2日时，自改权重论文与11月29日独立实验仍待深读。后者报告16k预算下的局部收益及32k下的零观测差值；关闭思考的比较还改变了采样参数。它采用另一份 DeepScaleR 样本，不能视为精确重放原实验，也不能否定所有权重编辑。当时尚未完成复现协议审阅，故未写成普遍结论。 [Fan et al.](https://arxiv.org/abs/2611.21885v2) · [独立实验](https://morethanamachine.com/posts/can-a-model-edit-its-own-weights/)

检索截止12月2日；版本与双语复核在此后继续。索引指标保留原始观测日期。

## 14. 12月7日：一次损失披露，两条讨论样本

本轮搜索中，两条12月4日讨论 Anthropic 损失披露的 Reddit 帖分别显示索引分数385和284。它们是同一研究事件的两次观察，并非独立验证。原帖页面未返回数字计数，只显示无法锚定的相对时间；索引计数的实际测量时间未知。既有27条观察保持原样。[r/Anthropic](https://www.reddit.com/r/Anthropic/comments/1ycx9b4/anthropic_publishes_its_pretraining_loss_curve/) · [r/ClaudeCode](https://www.reddit.com/r/ClaudeCode/comments/1ycxosq/anthropic_reveals_their_training_loss_showing_how/)

METR 12月4日更新加入 Anthropic 的损失序列，并保留11月30日的修订。语料不同，不能直接比较损失高低。新讨论把问题从哪条曲线更低推进到指标测量了哪个训练阶段和评测设置；12月5日的初步笔记仍是待检验的解释。X 原帖未能读取，YouTube 搜索未取得可核验且达到阈值的新视频；访问限制或空搜索都不能证明没有新材料。[METR，12月4日更新](https://metr.org/blog/2026-11-24-interpreting-a-recent-acceleration-in-pretraining-loss/) · [12月5日笔记](https://metr.org/notes/2026-12-05-possible-explanation-for-trend-break-discrepancies/)

12月7日的定向阅读补完了此前自编辑待查项。Fan 等的编辑器保持冻结，测试的是修改后的副本；第二套协议的各次会话均从基座重新开始。所报16,384 token 下6.6个百分点的收益，经过练习集筛选及200题门控，再在另一组490题上作最终评测；第8次会话使用预先规定的序贯查看规则。Reddy 的独立抽样实验在16k下得到4.5个百分点增益，在32k下差值为0.0个百分点（95%区间−2.8至2.8）；后者不是等效性检验。32k下编辑模型的生成 token 约少8%，仅作描述性报告；关闭思考的比较还改变了解码参数。这些结果限定了依赖预算的编辑效果，既非完全复现，也没有证明累积式递归改进。两条记录纳入证据索引与雷达。[Fan 等，v3](https://arxiv.org/html/2611.21885v3) · [Reddy，11月29日](https://morethanamachine.com/posts/can-a-model-edit-its-own-weights/)

## 15. 12月14日：访谈提供发现线索，不等于缩放实验

12月6日 a16z 对 Sam Altman、Ben Horowitz 和 Erik Torenberg 的访谈成为新增发现观察：YouTube 原站索引显示759,448次观看，计数实际测量时间未知。发布方介绍提及智能体群体讨论，但本轮未取得转录或审阅任何实验性 scaling 结果，因此只作为阅读线索，不能支持能力或生产率倍数。视频直接读取未显示计数，且标题别名不同。此前29条观察保持原样。[视频](https://www.youtube.com/watch?v=oXqDllZfe5g) · [发布方](https://a16z.com/podcast/openai-ceo-on-where-ai-takes-us-next/)

X 与 Reddit 检索未获得新增的已核验合格观察；结果稀疏或不可访问不等于没有讨论。重新检查 Anthropic 与 METR 原站后，未发现12月4／5日材料有日期更晚的更正。[检索与访问记录](../sources/weekly-2026-12-14-community.json)
