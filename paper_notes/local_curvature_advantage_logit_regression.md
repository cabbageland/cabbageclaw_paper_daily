# LOCAL: Local-Curvature Advantage Logit Regression for Scalable Policy Optimization

## Basic info

* Title: LOCAL: Local-Curvature Advantage Logit Regression for Scalable Policy Optimization
* Authors: Yingxiao Huo, Yihe Zhou, Adrian Mircea Nenu, Wendelin Böhmer, Mingfei Sun
* Year: 2026
* Venue / source: arXiv preprint, submitted December 2, 2026
* Link: https://arxiv.org/abs/2612.04462
* Date surfaced: 2026-12-06
* Why selected in one sentence: Remove prediction-invariant logit shifts before fitting a policy-improvement target, recovering the right local geometry without explicitly inverting a Fisher matrix.

## Quick verdict

* Highly relevant

Preserve the mechanism: the state-dependent offset is genuinely irrelevant to softmax behavior but consequential when fitting a restricted neural logit class. Profiling it out produces a legible Fisher-weighted regression objective, and the offset ablations directly test that choice. Evidence is strongest in discrete visual control; language-model results show a viable actor-loss alternative, not a decisive replacement for PPO or GRPO.

## One-paragraph overview

Policy mirror descent improves a categorical policy by multiplying its old probabilities by exponentiated scaled advantages. In logit space this specifies a family of targets, all differing by an action-independent scalar at each state. LOCAL fits that family rather than arbitrarily fixing one representative: subtract the old-policy-weighted mean of the current-minus-old logits, then regress the centered displacement against scaled advantages. This makes fitting errors live in the behaviorally meaningful quotient of logit space. A first-order optimizer trains the same CNN or language-model actor, while the existing critic, rollout machinery and advantage estimator remain. Top-K old-policy probabilities approximate the centering operation for large vocabularies. The theoretical connection is exact in a locally linearized/population setting; finite noisy training remains an approximation whose quality must be measured.

**Reading basis:** Primary [PDF](https://arxiv.org/pdf/2612.04462), main Sections 2-4 and 6, offset identities and theorem statements, principal and component results; Appendix B.2 architectures, shared actor-critic algorithm and experiment budgets. This is a full-text-based note with selective appendix inspection, not an independent proof audit, implementation review or reproduction. No exhaustive plot/visual audit was performed. [Daily context](../daily_papers/2026-12-06.md).

## Model definition

### Inputs

The actor receives an MDP observation or an autoregressive token prefix. Atari uses four stacked grayscale 84x84 frames; Procgen uses four stacked RGB 64x64 frames. LLM inputs are prompt/response prefixes, and each next token is an action.

An update also needs on-policy state/action samples, fixed old-policy logits and probabilities, estimated advantages and a target scale eta. Visual control uses GAE and value targets. LLM comparisons pair LOCAL with the same GAE or group-relative advantages as its baseline. The old policy for one update is distinct from the fixed reference policy used for LLM KL regularization.

### Outputs

The actor emits one logit per discrete action/token; softmax defines the policy and sampling produces the action. A separate critic head in the shared visual actor-critic emits a scalar value. Neither the centering offset nor a target logit vector is an extra environment action or learned memory state.

### Training objective (loss)

Let `delta_z(s,a)=z_theta(s,a)-z_old(s,a)`. The practical offset is

`c_theta(s) = sum_a pi_old(a|s) * delta_z(s,a)`.

The minibatch actor objective is

`L_actor = mean_t (delta_z(s_t,a_t) - c_theta(s_t) - eta*A_hat_t)^2 / 2`.

Old logits, old probabilities and advantages remain fixed within an update; the offset is recomputed for the candidate model. In the exact population derivation, the advantage has zero old-policy mean. With noisy estimated advantages, that premise need not hold exactly.

Visual actor-critic training adds value-target MSE and subtracts an entropy bonus: `L_actor + c_v*L_value - c_ent*H`. LLM experiments change the actor objective inside existing post-training pipelines; they do not abolish rollout, reward, reference-model or critic costs.

### Architecture / parameterization

The method is an objective, not a new backbone. Atari uses a Nature-style three-layer CNN with a 512-dimensional shared representation and actor/value heads. Procgen uses an IMPALA-style residual CNN with a 256-dimensional shared representation. LLM experiments use Llama and Qwen families at 3B-8B parameters.

For large vocabularies, retain the old policy's K most likely tokens, renormalize their old probabilities and compute the weighted mean displacement on that support. The sampled action's regression term still concerns that sampled action; Top-K approximates the offset, not the entire environment action space.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

How should a shared neural actor approximate the ideal state-wise policy-improvement update? A unique target distribution has infinitely many equivalent logits. Fixing the redundant shift can change the best approximation in a restricted function class even though it cannot change an exactly represented softmax distribution.

This is not merely a large parameter step versus small parameter step problem. It is a mismatch between prediction invariance and the metric used to fit predictions.

### 2. What is the method?

The ideal update solves `max_q <q,A_old> - KL(q||pi_old)/eta`, giving `q(a|s) proportional to pi_old(a|s)*exp(eta*A_old(s,a))`. Its logits are `z_old + eta*A_old + c(s)*1`.

Jointly fit a candidate logit function and the scalar c(s) using old-policy-weighted squared error. The optimal scalar is the weighted mean residual; exact advantages have zero weighted mean, leaving the formula above. Profiling it out yields

`L_s = r_s^T [diag(pi_old)-pi_old*pi_old^T] r_s / 2`,

where `r=delta_z-eta*A_old`. The matrix is the categorical Fisher in logit coordinates. A zero offset adds the positive-semidefinite term `pi_old*pi_old^T`; uniform centering generally adds another nonzero term. Those extra penalties distinguish representatives that the policy itself cannot distinguish.

Linearize the neural logit map locally and pull this quadratic back through its Jacobian: the parameter-space Fisher appears, and the minimum-norm minimizer recovers an NPG direction. LOCAL fits finite displacements by minibatch optimization rather than explicitly performing that inverse solve.

### 3. What is the method motivation?

Do not spend fitting capacity on a direction that cannot affect behavior. The right centering depends on old-policy mass, not the uniform average over actions. This matters especially when neural parameters couple states/actions and cannot fit every arbitrary target representative independently.

The modularity is clean but limited: keep the backbone, critic and advantage machinery, replace the actor fitting loss. It is not an explicit-state planner, a world model or a new memory architecture.

### 4. What data does it use?

On-policy experience from 57 Atari games and 16 Procgen games. Reported budgets are 30 million and 25 million environment steps per run, respectively, with five seeds. Procgen uses 100 training levels and 100 evaluation levels. These are discrete-action visual-control benchmarks, not robot manipulation or real-world deployment logs.

LLM work covers RLHF and math-oriented RLVR with Llama-3.2-3B, Llama-3.1-8B, Qwen2.5-3B and Qwen2.5-7B. Selected experiments also use a Llama-3.2-3B-Instruct configuration for Top-K/offset sensitivity. This note did not independently audit the complete LLM training-data, contamination or reward-model provenance.

### 5. How is it evaluated?

Visual control compares PPO, MDPO, ACKTR and V-MPO with shared within-domain architecture, collection and evaluation protocols. Reported aggregates are IQM, mean and median of normalized environment scores. Atari uses human-normalized returns; Procgen uses min-max normalization. Bootstrap standard errors for IQM/median resample observed seeds within fixed environments, not a newly sampled universe of tasks.

LLM comparisons keep model initialization, rollout, reward, advantage estimator, optimizer and budget fixed, changing the actor objective. RLVR reports Average@8 over math sets plus general-capability averages over GPQA, MMLU-Pro and HotpotQA, with three training seeds. RLHF training reward, KL and entropy are diagnostics, not equivalent to blinded human preference.

Ablations compare optimal, zero and uniform offsets at several eta values, and K=16 through 256 for approximate centering.

### 6. What are the main results?

- **Atari:** IQM 151.39 versus MDPO 105.12 and PPO 104.19. LOCAL's mean is 812.96, but its seed SD is 177.62; VideoPinball and Gopher dominate much of that variability. Prefer the robust aggregates over a mean-only victory lap.
- **Procgen:** IQM 42.48 versus PPO 26.00, with mean 43.56 versus 34.25.
- **RLVR:** Across eight paired comparisons, math-average differences range from 0.00 to +2.09 points; general averages range from -0.11 to +1.16. This is broadly comparable performance with some gains, not uniform task-level dominance.
- **Offset intervention:** At eta=0.1 all three variants remain near base performance. At eta=1 or 10, only optimal-offset runs avoid the displayed accuracy collapses; zero/uniform variants exhibit different KL/entropy/length pathologies.
- **Top-K:** In the tested Llama setup, K=16 retains about 99.6% of old probability mass. Final accuracy does not rise consistently with K. Additional peak memory is 0.01 GB at K=16 and 0.47 GB at K=256; these are overhead figures, not total model memory.

Numbers are author-reported and not independently reproduced.

### 7. What is actually novel?

The useful contribution is profiling out the state-dependent logit offset in mirror-descent target regression, tying the resulting fitting metric to categorical Fisher geometry, and making that objective practical for large action spaces.

Natural gradients, mirror descent, softmax shift invariance and logit regression are established ingredients. The distinction from sampled-pair regression is an analytically computed probability-weighted offset, with no extra rollout action pairs needed for that calculation. Do not frame it as inventing curvature-aware RL or making first-order optimization exactly second-order at finite steps.

### 8. What are the strengths?

- The nuisance direction and its removal are mathematically explicit.
- Offset ablations test the advertised mechanism rather than only downstream score changes.
- Within-pipeline LLM comparisons are more informative than changing the optimizer, reward and data simultaneously.
- The exact offset exposes a cheap implementation target for modest action spaces.
- Theory makes the approximation-error term visible, including the cost of Top-K centering.
- It spans visual control and token policies without changing the conceptual interface.

### 9. What are the weaknesses, limitations, or red flags?

**Population versus practice.** Exact advantages, sufficient concentrability and favorable fitting are not supplied by ordinary noisy rollouts and finite neural optimization. The regret bound contains realized population error; it is not a certificate that the deployed actor improved.

**Local versus finite.** The NPG equivalence follows a local linearization and quadratic minimization. Running a few Adam updates on a nonlinear network is a different operation.

**Tail dependence.** Top-K error depends on omitted probability mass multiplied by the range of logit displacements. Small tail mass can still matter if tail logits move sharply. High-entropy policies can invalidate the empirical low-K convenience.

**No blanket training-rule dominance.** The optimal offset minimizes the bound's representative-dependent error on a fixed realized sequence. Comparing separately trained rules requires additional assumptions and optimization quality; it does not prove every finite LOCAL run beats every alternative.

**Scope and statistics.** Strong game results are not continuous-control evidence. LLM gains are modest and partly within seed variability. Atari means are outlier-sensitive, and the reported bootstrap does not capture uncertainty over new environments. The full hyperparameter-search and implementation audit remains undone.

### 10. What challenges or open problems remain?

Noisy/biased advantages, distribution shift in visited states, tails under high-entropy vocabularies and actual finite fitting quality. A new policy can enter poorly covered state-action regions even when old-policy-weighted regression is small. This objective does not by itself guarantee calibration, physical safety, interpretability or sustained long-horizon retention.

### 11. What future work naturally follows?

Test advantage noise systematically; measure true versus sampled fitting residuals on small solvable MDPs; adapt K to both tail mass and displacement statistics; compare wall-clock training and memory at matched performance; and investigate continuous-action analogues without pretending a categorical logit derivation transfers unchanged.

For post-training, design a pipeline around the objective rather than only inserting it into PPO/GRPO. Preserve matched-pipeline experiments as a control while doing so.

### 12. Why does this matter for cabbageland?

It is a compact example of explicit structure doing real work: a known invariance tells us which errors not to optimize. The same question applies to normalized scores, contrastive embeddings, latent coordinate systems and policy distillation. Representation constraints and loss coordinates belong in architecture reasoning, not in an afterthought labeled implementation detail.

The direct use is an RL actor-loss baseline. The broader inspiration is gauge-aware fitting, not another agent wrapper or a claim that logit centering solves reasoning.

### 13. What ideas are steal-worthy?

1. Identify prediction-invariant directions before choosing a regression target.
2. Profile simple nuisance parameters analytically instead of learning them.
3. Weight a projection by the reference distribution that defines the intended geometry.
4. Separate an exact interface identity from the approximate optimizer used to realize it.
5. Audit approximation tails with both probability mass and the magnitude of what was omitted.
6. Make component ablations intervene on the claimed invariance, not just remove arbitrary layers.

### 14. Final decision

Preserve as a highly relevant mechanism note and a concrete discrete-policy baseline. Reproduce a small, controlled offset comparison before investing in an LLM-scale port. Keep the claims narrow: correct local fitting geometry plus promising empirical optimization, not an exact neural natural-gradient solver or a universally superior RL algorithm.
