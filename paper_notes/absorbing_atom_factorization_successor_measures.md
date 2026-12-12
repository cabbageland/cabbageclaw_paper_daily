# Goal-Conditioned Successor-Measure Estimation via Absorbing-Atom Factorization

## Basic info

* Title: Goal-Conditioned Successor-Measure Estimation via Absorbing-Atom Factorization
* Authors: JeHwan Ryu, Minsu Lee, Byoung-Tak Zhang
* Year: 2026
* Venue / source: arXiv:2612.16991; extended version of the AAAI-27 paper, according to arXiv metadata
* Link: https://arxiv.org/abs/2612.16991
* Date surfaced: 2026-12-12
* Why selected in one sentence: Separate discounted success probability from pre-success occupancy, then derive a survival-corrected generative target instead of asking one model to implicitly learn both.

## Quick verdict

* Highly relevant

A clean mechanism with useful error-isolation controls: expose the absorbing goal mass as a scalar, and learn the conditional distribution of what happens before reaching it. The representation split really changes the bootstrap target; it is not decorative modularity. Evidence supports improved successor-measure estimation in the tested tasks, not general planning, equal-compute dominance or open-ended robot competence.

## One-paragraph overview

A goal-conditioned successor measure is a distribution of future states under a specified policy, sampled at a geometrically distributed time. If reaching the goal makes it absorbing, some mass is exactly at that goal and the rest describes states visited beforehand. AAF learns the first quantity with a bounded scalar TD estimator and the second with a conditional flow trained using survival-weighted bootstrapping. It analytically recombines the factors at the requested discount, allowing new state-based rewards and hazards to rescore predicted visitation without relearning the policy. The main empirical lesson is that an apparently sensible generated distribution can allocate dramatically too little mass to success.

## Model definition

### Inputs

Both components condition on current state s, initial action a and goal g, at the configured discount gamma. The flow additionally takes interpolation time and a noisy/interpolated predicted-state sample. Maze predictions are spatial coordinates; AntMaze conditions on a 29-D observation and xy goal, while Cube conditions on a 28-D observation and a 3-D object goal. Future actions follow a declared, fixed goal-conditioned target policy; the estimator is not itself that policy.

### Outputs

A scalar W(s,a,g) in [0,1] estimates E[gamma^tau], where tau is first hitting time and non-hitting paths contribute zero. A conditional generative model produces samples of the normalized pre-absorption successor measure. The full prediction is M = (1-W) M_pre + W delta_g. This is discounted goal mass, not undiscounted eventual success probability. Once already at the goal, W=1 and no pre-absorption generator is needed.

### Training objective (loss)

Stage 1 uses squared TD error for W, with targets 1 at the goal, gamma when the next state reaches it, and gamma times the target-network estimate otherwise. Freeze W before Stage 2.

The exact pre-absorption recursion is:

`M_pre(z) = [(1-gamma) delta_s + gamma E[m(z') M_pre(z')]] / (1-W(z))`,

where z=(s,a,g), z' follows the dynamics and target policy, and `m(z') = 1[s' not in G_g] (1-W(z'))`. Thus the next-state kernel is reweighted by survival mass. A terminal mask alone is insufficient.

The implementation uses TD conditional flow matching / EMA velocity distillation. A current-state Gaussian-to-state branch receives weight 1-gamma; a branch bootstrapping an EMA-generated successor and EMA velocity receives weight gamma*m(z'). Both losses are squared velocity errors. The paper uses the unscaled weighted loss, omitting the per-input divisor 1-W(z): with exact fixed weights this preserves each conditional optimum, but changes how conditioning tuples compete in a finite shared network. A floored plug-in normalization ablation does not improve the reported controlled setting. Generated bootstrap endpoints and target velocities are stop-gradient.

### Architecture / parameterization

The flow is an MLP velocity field with three 256-unit hidden layers and LayerNorm; direct and factorized flow estimators share this architecture. The additional W head has two 256-unit hidden layers and sigmoid output, approximately 77k–84k parameters versus the flow's 153k–160k. Adam uses learning rate 3e-4; EMA rates are 0.005 for the flow and 0.01 for W. Each model receives 30k gradient steps in the reported configuration. Bootstrap rollouts use 25 integration steps; reported sampling uses 100-step Euler integration. AAF therefore does not get an equal-total-compute comparison merely by matching the flow backbone.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

At high discount, an absorbing goal can contain most of the normalized future-visitation mass. A single continuous generative estimator must represent both that concentrated component and the distributed route to it. Misallocating the goal mass corrupts return estimates even when generated routes look plausible, while long-horizon TD errors propagate through the joint model.

### 2. What is the method?

Factor the measure by whether the geometric sampling clock stops before or after first goal hitting. Fit the after-hitting mass explicitly; learn the before-hitting conditional distribution with its derived survival correction. For non-goal states, the normalized recursion has effective coefficient `gamma'=(gamma-W)/(1-W)`, together with a survival-reweighted transition kernel. Both changes matter under stochastic transitions. This is not permission to replace gamma arbitrarily in an ordinary Bellman update.

### 3. What is the method motivation?

Align the parameterization with a mixed distribution's actual structure. A scalar directly supervises an important atom that would otherwise be an implicit side effect of density generation. Conditioning on not yet reaching the goal can shorten the residual bootstrap horizon when W is appreciable; if W is near zero, gamma' remains close to gamma and little horizon benefit should be expected.

### 4. What data does it use?

Public OGBench offline datasets for PointMaze-Large, PointMaze-Giant, AntMaze and Cube. Controlled PointMaze uses a scripted waypoint policy; learned-policy studies use released QRL, HIQL or GCIQL checkpoints as appropriate. Estimators learn from transitions, potentially collected under another policy. Cube uses carry-goal rows for both flows but a broader goal mixture for its scalar head.

### 5. How is it evaluated?

Monte-Carlo target-policy rollouts supply evaluation labels, with explicit rollout caps and non-hitting conventions. Measure goal-region mass MAE separately from full/pre-absorption energy distance. Controlled comparisons include absorbing and non-absorbing direct models, a hybrid that corrects only direct-model goal mass, an MC-supervised generator and a distance-derived W diagnostic. The latter uses held-out label fitting and is not the same unsupervised-data comparison as scalar TD. Six estimator seeds are used for the main estimation comparisons; downstream goal selection/composition uses eight.

### 6. What are the main results?

In controlled PointMaze, increasing gamma from .99 to .995 to .998 raises ground-truth goal mass from 0.38 to 0.59 to 0.80, while the absorbing direct generator assigns only 0.11/0.15/0.19. AAF scalar-TD mass error stays around 0.06–0.07. At .998 the mass-corrected hybrid explains 92% of the direct-to-AAF full-measure error reduction; AAF also improves the conditional pre-goal distribution.

Across all four learned-policy tasks and displayed discounts, AAF has lower mean goal-mass and pre-absorption error. Reward/hazard goal-selection accuracy is 0.77/0.79/0.87 versus direct's 0.66/0.57/0.44; hazard-only selection is 0.72/0.72/0.70 versus 0.67/0.67/0.65. Reward-only wins the high-discount reward-weighted case, 0.89 versus 0.87, where hazard matters less.

With a supplied on-path subgoal, far-band AAF energy error at gamma=.995 decreases from 1.01 to 0.38; direct error increases from 2.56 to 4.44. These are author-reported estimator results, not reproduced measurements or complete planning benchmarks.

### 7. What is actually novel?

Not successor measures, scalar discounted first-hitting estimates, flow matching or goal-conditioned policies by themselves. The substantive combination is explicit atom/pre-absorption factorization, its survival-corrected generative recursion, and diagnostics identifying the atom's contribution to prediction error. The decomposition earns its structure claim because it defines a different conditional learning problem while preserving the full requested measure.

### 8. What are the strengths?

The factorized objects are interpretable and independently measurable. A goal-mass-only hybrid separates mass error from conditional-generation error, and MC supervision tests whether self-bootstrapping alone explains failure. The paper distinguishes enforcing absorption from estimating the same absorbed target more accurately. It also exposes limitations in the distance proxy, which breaks down in Cube when learned distance fails to track the fixed policy's hitting time.

### 9. What are the weaknesses, limitations, or red flags?

- AAF adds a separately optimized head and training stage; it is not equal total updates or parameters. Cube gives that head 32k rows versus 2k flow rows, so it is a complete-recipe comparison, not an equal-data isolation.
- Learned-policy uncertainty intervals vary estimator training, not target-policy checkpoints. PointMaze is in-pool rather than a clean out-of-distribution generalization test. AntMaze holds out goal cells; Cube splits nonterminal transitions and uses episode-separated evaluation subsets.
- The boundary is explicit by construction: goal regions have tolerances and collapse to a representative atom. This is not discovery of semantic success from raw observations.
- W errors affect both the bootstrap weights and final mixture. A high-W state can make normalized targets sensitive; finite shared networks do not inherit exact-population guarantees automatically.
- Composition uses privileged on-path subgoals and twice the one-shot inference. Near-band AAF error can worsen, for example 0.10 to 0.14 at gamma=.99.
- No image-based, real-hardware, policy-learning or long-lived deployment result is established by these tests. The supplementary code was not executed here.

### 10. What challenges or open problems remain?

Stochastic hitting-time uncertainty, rare success, poor offline policy coverage, high-dimensional observations and unreliable learned W. The approach requires a defined absorbing goal event; partial achievement and goal-free continuing tasks are outside the presented construction. It is unclear what predicts the size of the benefit across policies and environments.

### 11. What future work naturally follows?

Match total data, optimization updates and inference budget; compare explicit atom heads with alternative mixture-aware generators. Test held-out environments and target-policy seeds, calibrated W under stochastic failures, raw-image observations and truly learned subgoal selection. Evaluate resulting decisions and regret under changing reward maps rather than only sample geometry. Measure whether gain survives an equal-inference multi-sample or two-stage direct baseline.

### 12. Why does this matter for cabbageland?

It is an explicit-state design lesson for predictive representations: preserve a decision-critical scalar analytically rather than trusting a general generator to represent it incidentally. It is not a full dynamics world model, because it summarizes occupancy under a fixed policy rather than modeling arbitrary action-conditioned transitions. Its compositional result is also conditional: exact two-leg composition describes the switched subgoal policy, not every one-shot goal policy.

### 13. What ideas are steal-worthy?

- Factor mixed discrete/continuous predictive targets into event mass and conditional content.
- Make the high-impact scalar separately calibratable before enlarging the generator.
- Derive conditional bootstrap weights after conditioning; do not substitute terminal masking by intuition.
- Use mass-corrected hybrid controls to identify where a structured method's gain actually comes from.
- Score probability allocation and conditional geometry separately. Plausible samples are not calibrated decisions.

### 14. Final decision

Preserve as a mechanism and evaluation reference for structured predictive state and non-agent RL. Revisit for experiments involving success/failure mass or terminal events. Do not cite it as equal-compute superiority, learned hierarchical planning, or validated real-world robot control.

## Sources and reading scope

Read from the accessible [primary PDF](https://arxiv.org/pdf/2612.16991): full main text and selected appendices on the exact survival recursion, estimator implementation, configuration, data separation and downstream protocols. ArXiv metadata was checked for authors, submission date and AAAI-27 status. This is not abstract-only inspection; all acquisition needed for the note succeeded through the direct PDF path. Full supplementary proofs were not independently verified, implementation was not run, and numerical results remain author-reported.
