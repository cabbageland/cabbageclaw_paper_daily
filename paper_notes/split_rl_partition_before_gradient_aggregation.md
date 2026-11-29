# Split-RL: Local Conflict Resolution in Reinforcement Learning

## Basic info

* Title: Split-RL: Local Conflict Resolution in Reinforcement Learning
* Authors: Benjamin Fuhrer, Chen Tessler, Gal Dalal
* Year: 2026
* Venue / source: arXiv:2611.34799v1; manuscript identifies NeurIPS 2026
* Link: https://arxiv.org/abs/2611.34799
* Date surfaced: 2026-11-29
* Why selected in one sentence: It preserves objective disagreement until a tree has decided which states should share an update, with same-label and same-backbone controls.

Primary full text acquired. Read main formulation, proposition statements, experiments, results, and limitations; selected appendix data, hyperparameter, normalization, and seed protocols. Not a complete proof, raw-table, or implementation audit. [PDF](https://arxiv.org/pdf/2611.34799); [author-linked code](https://github.com/NVlabs/split_rl), not executed.

## Quick verdict

* Highly relevant

A real structural intervention, not another scalar loss-balancing rule. The interesting order is **partition first, aggregate second**. Constrained-control evidence is broad within structured simulations; offline improvements deserve a narrower reading because each game/budget has only one training run and the data deliberately carry expert/random provenance.

## One-paragraph overview

When task and cost gradients disagree only in identifiable parts of the state space, averaging them before fitting a function can erase the split signal that would have separated those regions. Split-RL changes gradient-boosted policy fitting: score each objective separately, favor label-pure candidate partitions where gradients conflict, and combine the updates only inside the resulting leaves. Guidance labels are supplied during training, but inference traverses the learned trees from ordinary observations. The same mechanism handles reward versus cost in PPO and expert imitation versus advantage-weighted improvement in offline Atari RAM. Its contribution is control over update sharing, not certified safety or a new general RL objective.

## Model definition

### Inputs

Structured observable states: grid/task context, traffic-control features, building/battery state, or 128-byte Atari RAM. Training additionally supplies per-objective gradient targets and a binary guidance label derived from a fixed observable-state rule or transition provenance. Labels need not be available at deployment; relevant context must nevertheless be inferable from deployed features.

### Outputs

An additive tree ensemble emits policy action logits or distribution parameters. Associated value estimation supplies advantages; constrained PPO adds a cost critic. Leaves also retain training-label proportions for the routing-density diagnostic, not as an inference-time oracle.

### Training objective (loss)

Online experiments use PPO with distinct task and cost policy-update signals. Offline experiments use behavior-cloning targets on expert data and advantage-weighted regression targets on non-expert data: AWR weights action regression by exponentiated advantage. Split selection, rather than a new scalarized Bellman objective, is the contribution.

For candidate split `psi`, compute objective scores separately, then take their guidance-prevalence-weighted mean `Sbar`. Let `H` be the normalized categorical label SSE remaining in the children and `rho` measure cancellation among node-mean objective gradients. The score is:

`S_split = Sbar * (1 - clip(lambda0 * rho * H, 0, 1))`.

After selecting topology, average objective updates using each leaf's label proportions. Offline objective gradients are divided by their standard deviation before aggregation. The paper analyzes an L2 score; experiments use the cosine split criterion and oblivious trees. Critic-loss implementation was not independently audited.

### Architecture / parameterization

`F_T(s) = F_0(s) + sum_t eta_t f_t(s)`: boosted decision trees with vector-valued leaves. Guidance changes tree construction; no separately learned router is required. The studied neural constrained baselines generally use 64–64 tanh MLPs. Atari GBT methods use depth-five trees. This is not a vision encoder, transformer policy, or symbolic safety shield.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Localized incompatible feedback: progress versus hazard avoidance, traffic throughput versus a priority vehicle, electricity cost versus reserve windows, or improving exploratory behavior without diluting expert imitation. A globally shared update can cancel useful signals or wash out a rare critical region.

### 2. What is the method?

Keep objective-specific split evidence separate. Weight candidate split scores by local guidance prevalence, then penalize label mixing in proportion to measured gradient conflict. Assign final leaf updates only after topology is fixed. Training rules say where a preference should apply; trees learn how to recognize and act in those regions.

### 3. What is the method motivation?

For L2 split scores, the weighted mean of separate squared norms exceeds the squared norm of the weighted aggregate by exactly a weighted pairwise-disagreement term. This explains information loss from early averaging. It does not prove that every such disagreement is useful or that a suitable feature split exists.

### 4. What data does it use?

Three MiniGrid tasks, nine SUMO network/priority-event combinations, and three CityLearn reserve-control scenarios. CityLearn uses three solar/battery buildings and a month of hourly data. Online runs train for one million environment steps.

Offline data cover 11 Atari games and six budgets from 10K to approximately 500K transitions. Each dataset is an equal expert/random mixture; expert policies observe pixels during collection, but the learner receives RAM. Sticky actions are disabled. Provenance is unusually clean compared with many real mixed-quality datasets.

### 5. How is it evaluated?

Constrained results use 15 seeds/configuration and final reward/cost averages from the last 100 training episodes. Hyperparameters are searched on one seed, then fixed within a domain. Feasibility means mean episodic cost meets the scenario's limit, not every run or episode is safe.

Offline algorithms share datasets but differ in training steps: CQL/BCQ 500K, DT 250K, AWR-family methods 50K. Each method trains once per game/budget, then receives deterministic-action evaluation on five environment seeds, ten episodes each. Main cross-game standard deviations are not independent training-seed uncertainty.

### 6. What are the main results?

- Feasible in all 15 constrained cases, versus 10/15 for the strongest baseline feasibility count, CUP; best feasible reward in 11/15.
- The plain GBT PPO-Lagrangian reaches 6/15. Merely giving baselines labels as observations or masks does not recover Split-RL's count; masked CPO reaches 11/15.
- Six-budget average expert-normalized Atari return is 0.93 versus DT's 0.65 and GBT AWR's 0.50. At 50K transitions, Split-RL reaches 0.93; at 100K, 1.02.
- The stronger full-data expert-only-BC GBT control reaches 0.88 versus Split-RL's 0.99, substantially narrowing the comparison with ordinary AWR.
- Removing/weakening purity regularization loses reserve feasibility in the CityLearn ablation. MiniGrid cost is stable through label-redraw probability 0.25, then worsens at 0.5 and above.

These are author-reported results, not reproduced measurements.

### 7. What is actually novel?

Guidance changes the partition that determines gradient sharing, not just the gradient applied to a preexisting shared model. The conflict-dependent purity penalty avoids indiscriminately separating labels when objectives agree. Boosted RL, BC/AWR, label supervision, and conflict mitigation themselves are not new.

### 8. What are the strengths?

The proposed structure has an explicit computational role. Same-tree, same-label, masking, and expert-only-imitation controls challenge the obvious alternate explanations. Traffic and energy scenarios broaden the evidence beyond grid navigation. The train/inference label boundary is explicit, and routing-density maps expose where rules are being represented.

### 9. What are the weaknesses, limitations, or red flags?

Rules are extra supervision and can be wrong or omit hidden context. The supplied conflicts and thresholds are engineered; no guarantee follows under unseen hazards or changed priorities. Label noise is synthetic and independent, not systematic semantic error. Offline expert/random separation is cleaner than ambiguous human demonstrations.

Only two objectives and structured observations are tested. Tree depth and ensemble growth can complicate scaling; local leaves do not make a complete policy automatically interpretable. No wall-clock-equivalent universal neural-versus-tree comparison is established. In particular, averaging costs can conceal dangerous tails.

### 10. What challenges or open problems remain?

Learning reliable guidance from incomplete evidence; handling nonseparable or global conflict; adapting labels under shift; and extending to high-dimensional learned representations without reintroducing interference upstream. Theorems characterize score/update properties, not policy convergence, sample complexity, exploration safety, or deployment robustness.

### 11. What future work naturally follows?

Compare learned labels with rules at matched annotation cost. Test systematic label errors, missing context, and changing hazard rules. Report cost quantiles, worst-seed violations, wall-clock work, and multiple offline training seeds. Compare hierarchical neural routing and a frozen-encoder/tree hybrid while measuring interference in both the encoder and policy.

### 12. Why does this matter for cabbageland?

It is an unusually concrete hybrid-systems lesson: explicit structure decides where information may be combined. That principle transfers to modular continual learners, reward decompositions, and model-based controllers, but the present paper validates it only in its tree-policy settings.

### 13. What ideas are steal-worthy?

- Preserve per-objective evidence until the update-sharing structure is chosen.
- Make separation pressure depend on conflict, not label purity alone.
- Test label access, loss masking, and structural routing as separate interventions.
- Log local update composition alongside end-task scores.
- Treat a supplied rule as training supervision, not a safety theorem.

### 14. Final decision

Preserve as a high-priority RL/control mechanism and experimental-design reference. First reproduction target: one CityLearn reserve case with matched tree policies, purity ablation, cost tails, and timing. Do not sell the existing result as certified safe RL or established pixel-policy scalability.
