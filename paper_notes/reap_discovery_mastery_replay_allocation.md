# From Discovery to Mastery: Reallocating the Replay Budget in Massively Parallel Reinforcement Learning

## Basic info

* Title: From Discovery to Mastery: Reallocating the Replay Budget in Massively Parallel Reinforcement Learning
* Authors: Guozheng Ma, Qi Zhao, Lu Li, Zilin Wang, Pierre-Luc Bacon, Dacheng Tao
* Year: 2026
* Venue / source: arXiv preprint, v1, December 18, 2026; peer-reviewed venue not established
* Link: https://arxiv.org/abs/2612.29924
* Date surfaced: 2026-12-21
* Why selected in one sentence: It isolates a discovery-to-learning bottleneck with matched-checkpoint replay interventions and a simple, explicit allocation mechanism.

## Quick verdict

* Highly relevant

Preserve the diagnosis and experimental controls, not a claim that return-prioritized replay is new. A parallel collector can discover successful behavior without exposing the learner to enough of it. REAP makes that distinction measurable and improves simulated control under fixed collection/update budgets, but intentionally changes the update distribution and establishes neither general convergence nor real-world transfer.

## One-paragraph overview

REAP changes which stored transitions train an off-policy learner. At episode completion it computes discounted return-to-go after subtracting a fixed reward reference estimated during random warmup. Positive scores receive a normalized sampling branch; a second branch continues sampling the full buffer uniformly or by recency. The default is a half-and-half mixture, with no reward relabeling, new policy head or importance correction. The stronger contribution is the preceding diagnostic: restore identical learner/buffer checkpoints and preferentially replay successful trajectories without adding interactions or updates. Learning resumes or accelerates, separating underexposure to discovered behavior from a purely exploratory failure.

## Model definition

### Inputs

The replay mechanism receives stored transitions, original rewards, episode boundaries, discount gamma, a fixed warmup reward mean r_ref and a base sampling distribution. The underlying SAC/TD3 learner receives environment observations and replay tuples containing action, reward, next observation and termination information. Episode history is used to score replay, not introduced as a new recurrent policy input.

### Outputs

REAP outputs transition-sampling probabilities and minibatch indices. The underlying actor outputs continuous actions or an action distribution; critics estimate action values. REAP itself is not a learned predictor or world model.

### Training objective (loss)

REAP leaves the base off-policy update rule and original rewards unchanged: SAC uses its critic regression and entropy-regularized actor updates; the secondary TD3 study uses its corresponding actor-critic updates. The manuscript's contribution does not specify a new learned loss or standalone network architecture.

For a transition i with L_i observed steps left in the episode, define:

`G'_i = sum[k=0..L_i-1] gamma^k * (r_(i+k) - r_ref)`

`s_i = max(G'_i, 0)`

For scored transitions C and base distribution p_base over the retained buffer:

`p_i = lambda * s_i / sum[j in C] s_j + (1 - lambda) * p_base_i`

Unscored entries have zero return-branch weight. If the score sum is zero, fall back to the base distribution. Default lambda is .5. Updates deliberately omit importance correction: the changed sampling distribution changes which errors/actions the learner emphasizes. Calling this an unbiased estimator of uniform-replay training would be wrong.

### Architecture / parameterization

A nonparametric replay rule wraps the existing FlashSAC actor-critic training stack, with a smaller TD3 study. A sum-tree stores completed-episode priorities and supports proportional sampling; a uniform or truncated-geometric sampler supplies the base branch. Scores are computed once from rewards, not refreshed from changing critic predictions. Exact base-network widths are not established by this note; no new backbone is proposed.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

High-throughput RL can find rare successful episodes long before a deterministic policy reliably reproduces them. Under a fixed policy and independent attempts, N parallel episodes raise discovery probability to `1-(1-p)^N`, but leave the expected success fraction at p. A replay buffer can therefore contain the needed experience while scarcely presenting it to updates.

### 2. What is the method?

First track stochastic-policy success, successful episodes represented in replay and deterministic-policy success separately. Then restore saved actor/critic/target/optimizer/buffer states and change replay to half successful-trajectory transitions and half full-buffer transitions. This success-label intervention motivates REAP's more general reward-only scoring rule above.

New and overwritten slots have zero return weight but remain base-sampleable. On termination or time-limit truncation, score the observed episode using a backward reward sum, without bootstrapping. Sampling uses replacement; original training rewards stay unchanged. This is explicit separation of collection, score availability and update exposure.

### 3. What is the method motivation?

Recency is only an indirect proxy for useful outcomes. TD-error priorities require repeated learner-dependent updates and may emphasize mistakes rather than progress. Observed returns are cheap, fixed and temporally credit earlier steps with later reward. Centering against random warmup permits favorable outcomes to receive priority even in negative-reward tasks. The base branch retains coverage that pure positive-return sampling would discard.

### 4. What data does it use?

Online simulated experience from 48 manipulation and locomotion/control tasks: eight sparse ManiSkill tasks and 40 additional tasks across dense ManiSkill, Genesis, Isaac Lab and MuJoCo Playground. No expert demonstrations are required by REAP, and no real-robot transfer study is established. The four-task budget/ablation setting uses 1,024 environments, batch 2,048, two updates per collection step and capacity 10,240,000 transitions by default.

### 5. How is it evaluated?

Compare Uniform, recency-based TGS, PER, and REAP with either base sampler under matched per-task learner settings, exploration and interaction/update budgets. Main settings use five independent training seeds and 95% bootstrap confidence intervals. Report success/return curves against environment steps and wall time, plus horizon-normalized AUC with fixed task-specific references and equal task weighting.

The strongest causal control switches replay at five saved checkpoints on each of three diagnostic tasks. Additional checks vary scoring, importance weighting, positive versus absolute scores, mixture strength, replay volume and parallelism. TD3 is checked on four sparse and four dense tasks, not the complete 48-task suite.

### 6. What are the main results?

- REAP enables substantial success on four sparse tasks where Uniform/TGS remain near zero and accelerates the four sparse tasks they already learn.
- Across 40 additional tasks, Uniform-base REAP improves mean normalized AUC about .14 over Uniform; TGS-base REAP improves about .11 over TGS. These are absolute normalized-AUC increments, not percentage success gains.
- Training overhead is roughly 6-8% versus Uniform, compared with PER's approximately 23% in the reported setup.
- In one diagnostic buffer, 2.4% positive-return transitions receive 51.2% of sampling mass under the .5 uniform-base mixture: the allocation change is directly inspectable.
- Four-task budget tests retain an advantage with half the batch or half the updates. AUC drops 4.5% and 20.6%, respectively, relative to full-budget REAP. This does not mean every task tolerates halving its budget.
- Intermediate mixtures outperform both endpoints in the selected ablations; importance correction toward the base distribution reduces performance. Uniform sampling within the positive-score set already retains much of the gain.

All results are author-reported and unreplicated here.

### 7. What is actually novel?

The useful increment is a focused discovery-mastery diagnosis in high-throughput off-policy RL, matched-checkpoint interventions and a practical fixed-score allocation study across several simulators. Successful-experience replay, return-based priorities and self-imitation are established predecessors, acknowledged in the paper. REAP's formula is a useful implementation choice, not a newly discovered principle of credit assignment.

### 8. What are the strengths?

Explicit state and scoring make the mechanism legible. The success-guided intervention holds starting learner/buffer state fixed, and the main comparisons hold collection/update budgets fixed. Recency and PER are stronger comparators than Uniform alone. Score, coverage-mixture and importance-weighting ablations distinguish several plausible explanations. Reporting wall-clock overhead prevents “same updates” from masquerading as “same computation.”

### 9. What are the weaknesses, limitations, or red flags?

The results are entirely simulation and mostly one learner stack. A fixed-budget online intervention changes the policy and therefore subsequent collected data; it is not a frozen-dataset causal study. Deterministic versus stochastic evaluation also changes the action rule, so the gap is operational, not proof that replay alone explains every failure.

No importance correction means distribution bias is part of the intervention. Favorable realized returns need not identify causally better actions under stochastic rewards; reward exploits could be amplified. Fixed warmup centering and unbootstrapped truncated returns depend on reward/episode conventions. Long episodes delay scoring, and scores can become stale as the policy changes. Without positive-score experience the method falls back to its base sampler; it does not solve an undiscovered-success problem.

The appendix notes 4,096 evaluation episodes for some Franka scoring/mixture variants versus 1,024 for reused baselines/default runs. Main five-seed evidence is useful, but four-task ablations do not establish universal robustness. Code execution, full-stack overhead and individual seed trajectories were not independently audited.

### 10. What challenges or open problems remain?

How should exposure respond to noisy outcomes, reward hacking, changing goals or nonstationary dynamics? Can priority aging or uncertainty reduce stale/lucky-success amplification without recreating expensive PER maintenance? How does delayed scoring interact with very long episodes and buffer eviction? What performance survives outside massive simulation and the tested SAC/TD3 implementations?

### 11. What future work naturally follows?

Test a fixed-dataset checkpoint fork before resuming collection, to separate immediate learning effects from policy-induced collection changes. Measure per-transition replay count and effective sample concentration, not just success fraction in storage. Stress-test stochastic rewards, horizon/truncation conventions, reward offsets and distribution shifts. Compare positive-set uniform replay as a cheap strong baseline, and report task-level intervals as well as aggregate AUC.

### 12. Why does this matter for cabbageland?

It is a transferable learning-system diagnostic: useful events can exist in memory without reaching the component that needs to learn from them. Before increasing simulator throughput, memory capacity or model scale, measure the path from discovery to storage to actual training exposure to reproducible behavior. Transfer to other systems is an analogy to test, not evidence that REAP already works for world-model training or language-agent memory.

### 13. What ideas are steal-worthy?

1. Log discovery, buffer availability, sampled exposure and reliable execution as separate observables.
2. Restore identical learner/buffer/optimizer checkpoints before allocation interventions.
3. Give a rare useful subset an explicit normalized budget while retaining full-support base coverage.
4. Freeze a cheap observed-outcome score when learner-dependent priority refresh is expensive.
5. Separate interaction, update, sampled-transition and wall-clock budgets.
6. Compare outcome weighting against uniform replay within the same selected subset before attributing gains to fine-grained priorities.

### 14. Final decision

**Keep one canonical note.** REAP is a practical replay baseline and a sharper diagnostic than “collect more data.” Revisit before building another high-throughput RL or simulation pipeline, but retain reward-noise, update-distribution and coverage controls.

**Access:** Full main text and selected diagnostic, implementation, normalization, scoring and budget appendix sections of the accessible primary PDF. No abstract-only fallback; no proof of general convergence is claimed. Experiments and executable artifacts were not reproduced. No listening audio was generated.
