# Community Radar: Which Debates Should Change the Scaling-Law Survey?

Initial search date: **September 16, 2026**. This round established **18 traceable records: 4 from X, 6 from YouTube, and 8 from Reddit**. Eight meet the screening threshold, seven provide instructional or contrasting context, and engagement counts remain unverified for three X posts. The date identifies this search round; **it does not mean that views or votes in the search index are live counts from that day**.

Community discussion exposes unresolved questions among researchers and practitioners. Technical conclusions still require papers, author code, and official reports: high view counts indicate reach, not correctness, and vigorous debate is not independent replication. Full fields appear in [community.json](../../sources/community.json); searches and leads not included appear in [community-search-log.md](../../sources/community-search-log.md).

The September–November additions brought the count to 24. December 2 added three platform observations for two research events; December 7 adds two observations for one further event, bringing the total to 29. Earlier counters retain their original dates; see Sections 6–8 and 10–14.

## 1. Operationalizing “High Attention”

The initial round uses explicit, conservative editorial thresholds: a YouTube search-index view count of at least 100,000 or a Reddit post score of at least 100 receives the label `high_attention_proxy`. This is a signal for reading priority, not a statistical definition of popularity or an exhaustive platform ranking. For X, an explicitly labeled view count of at least 100,000 provides the same priority signal. Only X-04 currently has an indexed original-post view count, below that threshold; the other three remain unverified. Counts claimed by third-party mirrors are not entered as X metrics.

`context_below_screening_threshold` is retained for items that clarify technical disagreements, such as misunderstandings of Chinchilla optimality and rebuttals to the Apple paper. This captures broadly circulated topics while preserving less prominent but necessary counterarguments. The threshold controls search priority, not scientific value.

Missing counts are recorded as `null`, not zero. Reddit scores differ from total likes and comment counts, and an upvoted reply cannot supply the parent post's metrics. Reliable total comment counts are unavailable in this round, so “visible attention signals” is more accurate than a claim to have measured the full intensity of discussion. Views, likes, and scores are neither summed across platforms nor combined into a universal ranking.

## 2. Observed Examples of Circulation

All counts below are **index snapshots returned during searches on September 16, 2026**; the time when the counts themselves were collected is unknown. YouTube inspection covered metadata and descriptions, not complete video viewing or comment analysis.

| ID / platform | Post or video | Visible attention signal | Status and role in the survey |
|---|---|---:|---|
| YT-02 / YouTube | [Dave Plummer explains Deepseek R1](https://www.youtube.com/watch?v=r3TpcHebtxM), 2025-01-27 | 2,436,922 views; 128,000 likes | Meets threshold; a lead into R1 efficiency narratives |
| YT-03 / YouTube | [Fireship: Did DeepSeek R1 just pop the AI bubble?](https://www.youtube.com/watch?v=Nl7aCUsWykg), 2025-01-27 | 3,884,394 views; 152,000 likes | Meets threshold; distinguish efficiency gains from claims that scaling has failed |
| YT-01 / YouTube | [AI Coffee Break: s1 / “wait…”](https://www.youtube.com/watch?v=XuH2QTAC5yI), 2025-03-23 | 5,544 views; 335 likes | Below threshold; a technical explanation example |
| RD-02 / Reddit | [DeepSeek R1 has been officially released!](https://www.reddit.com/r/LocalLLaMA/comments/1i5p549/deepseek_r1_has_been_officially_released/), 2025-01-20 | Score +301 | Meets threshold; benchmarks, practical coding, and distillation |
| RD-03 / Reddit | [Discussion of Apple's The Illusion of Thinking](https://www.reddit.com/r/MachineLearning/comments/1l4nk5s), 2025-06-06 | Score +103 | Meets threshold; reasoning boundaries and evaluation confounds |
| RD-04 / Reddit | [Discussion of the rebuttal to The Illusion of Thinking](https://www.reddit.com/r/LocalLLaMA/comments/1lbgczn), 2025-06-14 | Score +58 | Below threshold; a necessary alternative interpretation |
| RD-01 / Reddit | [New Llama scaling laws?](https://www.reddit.com/r/MachineLearning/comments/1eq95ga), 2024-08-12 | Score +48 | Below threshold; common misunderstandings of Chinchilla |
| RD-05 / Reddit | [There Will Be a Scientific Theory of Deep Learning](https://www.reddit.com/r/MachineLearning/comments/1sun588/there_will_be_a_scientific_theory_of_deep/), 2026-04-24 | Score +263 | Meets threshold; empirical regularities versus mechanistic theory |
| RD-06 / Reddit | [Thoughts About Scaling Law - Z.ai](https://www.reddit.com/r/LocalLLaMA/comments/1vsf9eg/thoughts_about_scaling_law_zai/), 2026-08-19 | Score +519 | Meets threshold; new claims await primary-source verification |

Additional records cover research talks and engineering reproduction discussions directly relevant to scaling laws. The value of a lecture does not depend on crossing an attention threshold; only metadata and descriptions were verified for all videos.

| ID / platform | Post or video | Indexed attention signal | Research connection |
|---|---|---:|---|
| YT-04 / YouTube | [Jared Kaplan's scaling talk at YC](https://www.youtube.com/watch?v=p8Jx4qvDoSo), published 2025-07-29 | 60,347 views; 965 likes | How a researcher connects pretraining, RL, and compute efficiency; the talk took place on 2025-06-16 |
| YT-05 / YouTube | [Stanford CS336 2026 Lecture 9](https://www.youtube.com/watch?v=Q15rhEWZPQ4), 2026-04-30 | 12,604 views; 173 likes | An entry point into foundational course material |
| YT-06 / YouTube | [Stanford CS336 2026 Lecture 11](https://www.youtube.com/watch?v=vTfEyOyzV9E), 2026-05-19 | 8,699 views; 128 likes | A later lecture in the same course |
| RD-07 / Reddit | [HF authors share search reproduction and DVTS](https://www.reddit.com/r/LocalLLaMA/comments/1hfw14v/), 2024-12-16 | Score +507 | High attention; compare generators, verifiers, and costs together |
| RD-08 / Reddit | [Discussion of o3 and test-time scaling](https://www.reddit.com/r/LocalLLaMA/comments/1hirf2f/), 2024-12-20 | Score +142 | High attention; returns to budget and local deployment constraints |

X posts are listed separately so that author authority is not confused with engagement:

| ID | Original post and associated primary source | Scope verified in this round |
|---|---|---|
| X-01 | [Niklas Muennighoff announces s1](https://x.com/Muennighoff/status/1886405528777073134); [author repository](https://github.com/simplescaling/s1), [paper](https://arxiv.org/abs/2501.19393) | The author repository links directly to the post; the original returned 403; publication time, likes, replies, reposts, and views remain `null` |
| X-02 | [DeepSeek announces R1-Lite-Preview](https://x.com/deepseek_ai/status/1859200141355536422); [official announcement](https://api-docs.deepseek.com/news/news1120/) | The post URL is cited by s1; the official announcement was readable in the search index; the post returned 403; all counts remain `null` |
| X-03 | [Jie Tang: Thoughts About Scaling Law](https://x.com/jietang/status/2089941544581403107); [associated official blog](https://z.ai/blog/glm-5.3) | Reddit and secondary coverage trace back to the same post; X returned 403 and the official blog did not return readable body text; all counts remain `null` |
| X-04 | [A post circulating the HF search results](https://x.com/kimmonismus/status/1869337064740938145), 2024-12-18 | The original-post index shows 7,143 Views; the direct page returned no body text; unlabeled numbers are not interpreted as likes or reposts. This is the same research event as RD-07 |

## 3. Turn Discussion into a Problem-Driven Research Narrative

### 3.1 Does Continued Training of Smaller Models Overturn Chinchilla?

RD-01 is useful because it exposes a confusion between objectives: fixed FLOPs for one training run and a fixed deployment size serving many requests define different optimization problems. The survey should move naturally from allocating parameters and data under a training budget to allocating resources across training and serving. [Chinchilla](https://arxiv.org/abs/2203.15556) provides an empirical model for the former; [Beyond Chinchilla-Optimal](https://arxiv.org/abs/2401.00448) incorporates inference demand and examines extrapolation errors at very high tokens-per-parameter ratios.

The resulting connection is **an objective that omits deployment cost → a revised cost objective → longer training of smaller models becomes reasonable → fits require recalibration in extreme regimes**. It is not simply a small-model counterexample overturning an old law. The primary sources support this chain; Reddit identifies an accessible entry point into the confusion.

### 3.2 If R1 or s1 Is Inexpensive, Does More Compute Stop Mattering?

The two R1 videos with millions of indexed views and the release discussion show how rapidly methodological efficiency and cost narratives circulate. They do not independently establish that scaling has failed. The [DeepSeek-R1 report](https://arxiv.org/abs/2501.12948) connects RL training, inference behavior, and capability transfer to smaller models. [s1](https://arxiv.org/abs/2501.19393) offers another route to controlled test-time computation through an existing Qwen base, selected reasoning trajectories, and budget forcing.

The next question worth integrating is: **should an additional budget go to base-model pretraining, RL, teacher-trajectory generation, or extra computation on each test request?** A small count of SFT examples is not a substitute for full-pipeline cost accounting. R1-Lite-Preview and the released R1 also cannot be treated as the same experiment. This radar does not extract training-cost figures or leaderboard conclusions from news videos.

### 3.3 Under What Conditions Does More Thinking Stop Helping?

[Apple's original study](https://machinelearning.apple.com/research/illusion-of-thinking) distinguishes low-, medium-, and high-complexity behavior in controlled puzzles. [Lawsen's Comment v2](https://arxiv.org/abs/2506.09250v2) raises confounds involving output length, scoring, and unsolvable instances. The RD-03/RD-04 debate should become a set of verifiable questions: are budgets comparable, are instances solvable, does the answer representation require exponentially long outputs, and does tool use change the task definition?

This branch cannot be compressed into either “LLMs cannot reason” or “the rebuttal proves there are no boundaries.” The experiment and response constrain the scope of their respective evidence; the response's second version also notes corrections to its earlier version. A review must retain versions and distinguish **the return curve for more computation** from **a failure point under one evaluation protocol**.

### 3.4 A Question Added in 2026: Can Empirical Regularities Become Mechanistic Explanations?

The [2026 position paper](https://arxiv.org/abs/2604.21691) linked by RD-05 advocates connecting solvable models, tractable limits, macroscopic empirical regularities, hyperparameter theory, and universal phenomena. It motivates a theoretical branch asking why particular exponents arise and when they transfer. It is a research agenda, not evidence that a unified theory is complete.

RD-06 and X-03 are recent candidates connecting deployment conditions, MoE, and post-training budgets. The associated official blog did not provide readable body text in this search round, so **we record the questions without adopting specific claims about new-model performance or architectural mechanisms**. Appearance on two platforms indicates cross-platform circulation, not two independent technical validations.

### 3.5 What Exactly Does “3B Beats 70B” Compare?

RD-07 provides a more useful research conversation than a repeated headline. After the authors shared open-model search experiments, readers asked how large the verifier was and whether 256 candidates actually saved compute relative to one generation from a larger model. The author replied that a strict FLOPs comparison had not been completed and suggested that extensive sampling with the 3B system might be less compute-efficient than 70B, while its memory requirements made deployment more accessible. This is an author's clarification of their own experiment and should still be read alongside the technical material. [Original post and author replies](https://www.reddit.com/r/LocalLLaMA/comments/1hfw14v/).

In the [authors' technical article](https://huggingface.co/spaces/HuggingFaceH4/blogpost-scaling-test-time-compute), the generator, verifier, and search algorithm together constitute the evaluated system. The case raises the question of **how to combine generation and verification within memory and acceptable-latency constraints**, rather than demonstrating that parameters no longer matter. It shares the cost-accounting issue in [architecture and deployment](03-architecture-deployment.md) and directly connects to search allocation in [inference-time budgets](05-inference.md).

RD-08 connects these changes to public discussion of o3, but community speculation about undisclosed training procedures lacks sufficient evidence. The survey retains the explicit budget questions, not inferences such as “pretraining has stopped improving.” X-04's headline similarly compresses experimental conditions. A complete update should therefore connect **headline → author experiment → reader questions → author qualifications → survey revision**, rather than merely adding a popular link.

## 4. Preserve Comparability Across Updates

Each update begins with searches over the preceding 7–30 days, followed by author responses, corrections, and independent reproductions. Merge records of the same event using DOI, arXiv ID, and canonical URL. Preserve earlier observations and append new counts, access status, and evidence timestamps; do not overwrite historical observations with current values.

Once stable counts are available, medians, quantiles, and growth rates could be reported within a platform, time window, and comparable set of channels or communities. The current selective seed sample does not support reliable “top 10%” rankings or engagement-growth estimates. Platform APIs or readable pages authorized by the user may later fill gaps in comments, reposts, and views. Failed access continues to produce `null`, not guessed values.

A candidate enters the technical narrative only after the primary source establishes which earlier limitation it addresses, what the experiment controls, and which trade-offs remain. Updates prioritize counterevidence and corrections that change existing conclusions, then independent reproduction, then new allocation evidence, and only afterward high-exposure opinion. Reposts that do not change understanding update the radar rather than repeatedly expanding the prose.

## 5. Limitations of This Round

This is a purposive seed search concentrated on English-speaking communities, language models, and selected turning points. Search visibility, channel size, community population, emotionally framed headlines, and accumulated attention all affect counts. X login restrictions and missing YouTube comments make platform coverage uneven. Chinese and other non-English discussions, negative results, smaller research groups, and work outside social media may be underrepresented. The table supports decisions about what to verify next, not a ranking of the most popular papers across the field or a claim of community consensus.

## 6. Observation Added on 2026-09-21: The Boundary of Zero-Shot Transfer in Robotics

This search covered September 2–21, 2026. The observation below is a separate addition; the preceding September 16 sample and counts retain their original meaning. No newly verified high-attention item was added this round. One discussion below the screening threshold is included for its value in clarifying technical claims.

| ID | Discussion and associated primary source | Publication-date evidence | Visible attention and classification |
|---|---|---|---|
| RD-09 | [The Birth of the Robotics Scaling Law (Helix 2.5)](https://www.reddit.com/r/accelerate/comments/1wj3owl/the_birth_of_the_robotics_scaling_law_helix_25/); [Figure's official report](https://www.figure.ai/news/helix-2-5-zero-shot-30-home-generalization) | This round's indexed snapshot explicitly displayed September 17, 2026 | Indexed score of 52, below the editorial Reddit threshold of 100; counter measurement time unknown |

The record preserves two distinct observations. During retrieval on September 21, the lead researcher saw an indexed result with an explicit date and a score of 52. Directly opening the page exposed only the relative time “5h ago,” with no readable counter. Its reference time was unavailable, so it cannot revise the publication date or be combined with the indexed result to infer live engagement changes. Replies were not read comprehensively, and no community consensus is inferred.

The headline raises a research question: **which distribution shift do the gains from more robot data actually cross?** The official report defines zero-shot in terms of unseen environments and objects; tasks are fine-tuned using data collected elsewhere. Its control uses random initialization under the same downstream settings, so this experiment does not directly establish superiority over general-purpose VLM pretraining. The data-scaling curve measures action-prediction loss, which cannot simply be equated with a power law for closed-loop task success. These qualifications come from [the report itself](https://www.figure.ai/news/helix-2-5-zero-shot-30-home-generalization); independent replication remains necessary.

Related X and YouTube URLs were corroborated through public cross-links, but this round did not obtain verifiable platform publication dates or engagement metrics. They remain search-log candidates rather than high-attention evidence. See the [weekly search log](../../sources/weekly-2026-09-21-community.json) for queries, access limitations, and excluded candidates, and the [maintained community records](../../sources/community.json) for both RD-09 observations.

## 7. Observation Added on 2026-09-28: Separate Current Evaluation Failures from Long-Term Extrapolation

The indexed result for [RD-10: RSI discussion](https://www.reddit.com/r/MachineLearning/comments/1wgazy4/rsi_is_not_happening_r/) explicitly gives September 14, 2026 and a score of 288, meeting this radar's editorial Reddit threshold. It was retrieved on September 28; the counter's measurement time is unknown. The title is the poster's interpretation. Only the abstract and version history of the [linked study v2](https://arxiv.org/abs/2607.27191v2) were checked this round: observations from two cases cannot establish that RSI is impossible. The disagreement motivates recording models, tasks, budgets, and human intervention before extrapolating; comments are not technical evidence. Direct page reading exposed no counter, and no new verifiable X or YouTube attention metrics were obtained. Historical counts remain unchanged.

## 8. October 12, 2026 Addition: Small Parameter Counts Do Not Establish Low System Cost

The search window runs from September 21 through October 12, 2026.

| ID | Discussion and primary sources | Publication-date evidence | Visible attention and classification |
|---|---|---|---|
| RD-11 | [FrogNano 4B release discussion](https://www.reddit.com/r/LocalLLaMA/comments/1ww40o2/microsoftfrognano4b2609_hugging_face/); [paper v5](https://arxiv.org/abs/2609.07925v5), [official model card](https://huggingface.co/microsoft/FrogNano-4B-2609) | Index explicitly shows 2026-10-02 | Indexed score 223; observed October 12, measurement time unknown; meets the Reddit editorial screening threshold |

The discussion connects local deployment of a small model with task curricula and tool interfaces. The [official model card](https://huggingface.co/microsoft/FrogNano-4B-2609) distinguishes not imitating stronger-model solver trajectories from still using AI-generated tasks, reference patches and hidden tests. This motivates tracking generation, training and verification costs alongside interface conditions; small parameter count does not establish compute optimality. This round checked the abstract, version history, model card and selected method passages, without reproduction. Version 1 appeared September 7 and v5 was revised October 5; a complete revision diff was not performed. The October 2 post predates v5 and cannot be interpreted as feedback on that revision. The direct page exposed no counters, and selected replies do not establish community consensus. The item is included only in the radar and source index.

X post identities, dates, or labeled counters remain unverified. This round obtained no qualifying new YouTube sample, and the tested prior candidate failed to open directly. These access limits do not establish an absence of new discussion. See the [complete weekly log](../../sources/weekly-2026-10-12-community.json).

## 9. Search on 2026-10-19: No New Qualifying Observation

The 2026-09-28 to 2026-10-19 window yielded no formally eligible addition across 32 queries covering the three platforms. All 21 existing records and historical counters remain unchanged. Goodfire discussion stays a candidate: the Reddit original lacked a verifiable absolute date and score, the X original returned 403, and third-party view claims were not adopted as platform metrics. A YouTube transcript date does not establish the upload date; missing counters remain empty. These access and verification limits do not establish an absence of discussion or warrant changes to technical conclusions about superposition or scaling. See the [complete search record](../../sources/weekly-2026-10-19-community.json).

## 10. October 26 Addition: Do Readable Labels Explain Computation?

The October 5–26 window produced one adopted addition from 24 queries across the three platforms. The previously unverified [Goodfire thread](https://www.reddit.com/r/singularity/comments/1x6pc0o/interpretability_might_have_been_solved_by_an/) now has an explicit October 15 date and indexed score of 887. This is not a live count; the existing 21 historical observations remain unchanged. The [author's essay](https://already-clean.goodfire.com/) presents a working hypothesis, makes readability proportions threshold-dependent, and still describes its technical companion as forthcoming. [Leo Gao's October 17 response](https://www.lesswrong.com/posts/Dkh7pXKjoNWkkxQDz/neural-networks-are-not-already-clean) argues for testing explanations through downstream behavior after replacing activations, and distinguishes explaining neurons from understanding computation between them. This dispute over evidence does not establish that interpretability is solved or prove a universal scaling mechanism. The X original still returned 403; the previously identified YouTube candidate returned Cache miss. Missing metrics do not mean zero attention. See the [complete search record](../../sources/weekly-2026-10-26-community.json).

## 11. November 9, 2026: What do extrapolated scale and R&D acceleration measure?

This round used 32 queries for October 19–November 9 and adds two observations. The 22 historical records keep their original dates and counters; the new counts are also indexed snapshots observed on November 9, with unknown measurement times.

[RD-13: Q Labs](https://www.reddit.com/r/accelerate/comments/1xmfv2j/q_labs_research_presents_quadrillionparameter/) has an indexed November 3 date and score 192. The [authors' blog](https://qlabs.sh/research/parameters/) describes an extrapolated ensemble parameter total, not a trained individual model; the [paper](https://arxiv.org/abs/2610.37842v1) first appeared on October 27. Clarify the data-constrained objective and parameter definition before interpreting the biological analogy.

[RD-14: METR](https://www.reddit.com/r/agi/comments/1xpboa1/metrs_ryan_greenblatt_estimates_ai_is_now/) has an indexed November 6 date and score 132. The [report's](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/) 1.9x estimate (95% interval 1.5–2.8) compares growth slopes of the benchmark-derived AECI index; alternative link functions yield 1.1–2.9x. The reported 95% interval excludes uncertainty over which models enter the fit. Attribution to AI relies on judgment and extensively redacted evidence, not a publicly reproduced causal multiplier.

Original X posts still returned 403 and the prior YouTube candidate returned Cache miss; missing metrics do not establish no new discussion. Neither comment tree was fully read. At that observation, Goodfire still labeled its companion forthcoming; a new response remains a follow-up candidate. See this week's log. [Search and review log](../../sources/weekly-2026-11-09-community.json)

## 12. November 16, 2026: From a pending claim to testable neuron experiments

Goodfire’s [technical companion](https://www.goodfire.com/research/neurons-as-an-interpretable-basis/) is now public, with a November 10 date on the original site, resolving the pending-companion status. A [November 13 Reddit discussion](https://www.reddit.com/r/singularity/comments/1xvb8kj/neurons_as_an_interpretable_basis/) has indexed score 53 in this search, below the 100-point threshold. It follows the existing RD-12 conversation; it neither creates an independent high-attention event nor refreshes historical counters.

The report moves from labels to sparsification and held-out replacement experiments, but reasoning recovery adds 91M SFT and 9M RL tokens. Approximately 73% refers to strong-tail simulation across 486 neuron poles with fixed original routing, relative to a ten-level oracle’s recoverable-damage ceiling; it is not a whole-model explanation rate.

The X announcement returned 403. The [author interview’s own site](https://www.cognitiverevolution.ai/the-neuron-basis-goodfire-s-curt-tigges-on-agentic-interp-monosemanticity-reverse-engineering/) establishes the episode’s identity; YouTube returned Cache miss, leaving view counts unknown. The counter is an indexed snapshot obtained this round, with unknown measurement time; all 24 existing observations remain unchanged. An author discussion of Unbundling was found, but its original lacked an absolute date and counters and remains queued. [This week’s search and reading scope](../../sources/weekly-2026-11-16-community.json).

## 13. December 2: loss-curve revisions and budget controls for weight editing

The new search retains two research events through three platform observations: a Reddit LoopRes post and Reddit/YouTube coverage of self-rewriting. Indexed metrics show scores of 138 and 377, and 169,258 views with 7,700 likes; their counter measurement times are unknown, so these are not a live December 2 ranking. X originals remain inaccessible; mirror and author press-page counters are not promoted to direct platform measurements. Access failure does not establish absence. [LoopRes](https://www.reddit.com/r/LocalLLaMA/comments/1y53dpq/unlocking_the_power_of_loops_in_pretrained_llms/) · [Self-rewriting](https://www.reddit.com/r/Futurology/comments/1y1r33c/261121885_language_models_can_rewrite_their_own/) · [Video](https://www.youtube.com/watch?v=VyzoltTI_NA)

OpenAI's November 22 disclosure reports pretraining loss on held-out internal code. METR's November 24 discussion was revised on November 30: about 7× became a fit-dependent 4–10×, with accumulated research deployment added as an explanation. This is a calendar-time loss slope, not a capability or AI-productivity multiplier. Other corpora, training completion dates and resource inputs remain necessary; METR has no consensus forecast interpretation. [METR, updated November 30](https://metr.org/blog/2026-11-24-interpreting-a-recent-acceleration-in-pretraining-loss/)

On December 2, the self-rewriting paper and a November 29 independent experiment remained queued for deeper reading. The latter reports a local gain at 16k tokens and zero observed difference at 32k; the thinking-off comparison also changes sampling parameters. It uses a separate DeepScaleR sample, so it is not an exact replay and does not refute all weight editing. The replication protocol had not yet been fully reviewed, so no general conclusion was drawn. [Fan et al.](https://arxiv.org/abs/2611.21885v2) · [Independent experiment](https://morethanamachine.com/posts/can-a-model-edit-its-own-weights/)

Search cutoff: December 2; version and bilingual review continued after that date. Indexed metrics retain their original observation dates.

## 14. December 7: one loss disclosure, two discussion samples

Two December 4 Reddit posts about Anthropic's loss disclosure show indexed scores of 385 and 284 in this search. They are two observations of one research event, not independent confirmation. Original pages omit numeric counters and provide unanchored relative times; the index's counter measurement time is unknown. The existing 27 observations remain unchanged. [r/Anthropic](https://www.reddit.com/r/Anthropic/comments/1ycx9b4/anthropic_publishes_its_pretraining_loss_curve/) · [r/ClaudeCode](https://www.reddit.com/r/ClaudeCode/comments/1ycxosq/anthropic_reveals_their_training_loss_showing_how/)

METR's December 4 update adds Anthropic's loss series while preserving the November 30 correction. Different corpora prevent direct level comparisons. The new discussion moves the question from which curve is lower to which stage and evaluation regime a metric measures; the preliminary December 5 note remains an explanation to test. X originals could not be read, and the YouTube searches produced no verified eligible new video. Neither access limits nor empty searches establish absence. [METR, December 4 update](https://metr.org/blog/2026-11-24-interpreting-a-recent-acceleration-in-pretraining-loss/) · [December 5 note](https://metr.org/notes/2026-12-05-possible-explanation-for-trend-break-discrepancies/)

The December 7 targeted review resolves the earlier self-editing queue. Fan et al.’s frozen editor tests modified copies; second-protocol sessions restart from the base model. The reported 6.6-point gain at 16,384 tokens follows practice screening and a 200-problem gate before a distinct 490-problem final evaluation, with a prespecified sequential-look rule for session 8. Reddy’s separately sampled experiment finds a 4.5-point gain at 16k, but a 0.0-point difference at 32k (95% interval −2.8 to 2.8); this is not an equivalence test. Edited runs use descriptively about 8% fewer generated tokens at 32k. Thinking-off also changes decoding parameters. These findings qualify a budget-dependent editing effect; they establish neither exact replication nor cumulative recursive improvement. Both records enter the evidence index and radar. [Fan et al., v3](https://arxiv.org/html/2611.21885v3) · [Reddy, November 29](https://morethanamachine.com/posts/can-a-model-edit-its-own-weights/)

## 15. December 14: an interview is a discovery lead, not a scaling experiment

The December 6 a16z interview with Sam Altman, Ben Horowitz and Erik Torenberg is a new discovery observation: the original YouTube index shows 759,448 views, with an unknown measurement time. The publisher description identifies an agent-swarm discussion, but no transcript or experimental scaling result was reviewed. It therefore supplies a reading lead rather than evidence for a capability or productivity multiplier. The direct video reader exposes no counters and uses a different title alias. The previous 29 observations remain unchanged. [Video](https://www.youtube.com/watch?v=oXqDllZfe5g) · [Publisher](https://a16z.com/podcast/openai-ceo-on-where-ai-takes-us-next/)

X and Reddit searches yielded no newly verified eligible observation; sparse or inaccessible results do not establish absence of discussion. Rechecking the original Anthropic and METR pages found no later dated correction to the December 4/5 materials. [Search and access record](../../sources/weekly-2026-12-14-community.json)
