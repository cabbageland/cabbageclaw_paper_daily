# S²-JEPA: Self-Indexed Slots for Reconstruction-Free Structured World Models

## Basic info

* Title: S²-JEPA: Self-Indexed Slots for Reconstruction-Free Structured World Models
* Authors: Zeqiang Zhang, Zhao Yang, Julian Zeitler, Fabian Wurzberger, Maximilian Otte, Xinrui Zu, Jacob Eeuwe Kooi, Lincen Yang, Shujian Yu, Daniel Alexander Braun
* Year: 2026
* Venue / source: arXiv preprint, v1 submitted December 30, 2026; not independently verified as a conference publication
* Link: https://arxiv.org/abs/2612.48468
* Date surfaced: 2026-12-31
* Why selected in one sentence: Index-aligned prediction plus joint slot regularization creates a compact geometric planning interface, with unusually useful evidence of exactly where its identity claim fails.

## Quick verdict

* Highly relevant

Preserve the interface and the controlled ablations, not an unconditional object-identity claim. A small decoder-free model makes persistent keypoint indices usable directly by a planner, but identical appearances and multi-scene training break the recipe. Its strongest contribution is a concrete, falsifiable account of the conditions under which explicit structure does work.

**Read basis:** Full main text from the [accessible PDF](https://arxiv.org/pdf/2612.48468), architecture/objective/planner appendix, dataset and baseline protocol, benchmark/recoloring tables, identical-object controls, feature-cost ablation and BridgeData failure analysis. Not every occlusion/sensitivity result was audited; figures were assessed through extracted text/captions, not a visual reproduction. No code execution or independent replication. Numerical results below are author-reported.

## One-paragraph overview

A conventional JEPA world model compresses a frame into one vector, predicts its future latent, and plans by reducing latent distance to a goal image. S²-JEPA instead exposes an ordered collection of keypoints and local features. Each frame is encoded independently, but training penalizes predicted slot n against target slot n, making stable assignments useful. Joint batch regularization discourages trivial frozen or redundant slots, and a relational predictor models their interactions. The planner can then compare corresponding coordinates without solving a fresh assignment problem. The important boundary is that the learned index is largely an appearance-conditioned channel, not an identity variable that survives every ambiguity or environment change.

## Model definition

### Inputs

The encoder receives a single RGB frame, resized to 224×224. A training clip contains six consecutive frames; overlapping windows supply two context frames and three autoregressively predicted future steps, together with intervening actions. The predictor receives each slot's current/previous features, position and position difference, plus an action token. Goal-conditioned planning receives a current image and a separately encoded goal image.

### Outputs

Each frame becomes 16 ordered slots. Slot n contains position p_n in normalized 2D image coordinates and a 64-dimensional glimpse feature f_n. The dynamics model predicts residual updates to all positions and features. It does not decode an image, emit a segmentation mask or learn a reward. CEM searches over action sequences using those predictions.

### Training objective (loss)

Train encoder and predictor jointly with three-step index-matched latent MSE plus Stacked SIGReg. In the appendix implementation, position and feature MSE terms are weighted 10 and 4, respectively, after coordinate averaging. For each frame, concatenate all positions into a 32-dimensional vector and all features into a 1,024-dimensional vector; apply the SIGReg Gaussianity statistic across the batch separately to each vector. Positions are scaled by sigma_p = 0.55, and both regularizer weights are 0.2. SIGReg uses 1,024 random projection directions and 17 integration knots. Gradients flow through predictions and encoded targets: no EMA teacher, stop-gradient, contrastive negatives or reconstruction loss.

The loss rewards predictable, noncollapsed ordered state. It does **not** mathematically guarantee one slot per physical object or prove that only useful motion can satisfy the distributional target.

### Architecture / parameterization

A small CNN produces a 28×28 feature grid and one spatial heatmap per slot. Spatial soft-argmax gives the keypoint; a 36×36-pixel glimpse, resampled to 16×16 and passed through a shared CNN/MLP, gives its local descriptor. Learned spatial bias maps break initial symmetry but are not necessary for binding in the reported colored-disc ablation. A six-layer, width-192, eight-head relational transformer attends over slots and an action token, with relative-displacement attention biases and zero-initialized residual output heads. Total size is 3.42M parameters, including 2.75M in the predictor.

Default planning cost is mean squared distance between predicted terminal and goal positions at matching indices; appearance features are excluded. CEM uses 300 samples, 30 iterations, 30 elites and five action blocks. The current latent is duplicated initially, implying zero initial velocity. Each block repeats an action for five environment steps, and the **whole five-block plan is executed before replanning**; this is not observation feedback after every primitive step. Balls2D uses shorter repeats.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Make decoder-free world-model state spatially usable. A monolithic vector entangles entity positions and appearance; an unordered set still leaves a correspondence problem between an imagined future and a separately encoded goal. The desired interface is a small set of coordinates whose indices mean the same thing across those images.

### 2. What is the method?

Use an ordered keypoint encoder, a cross-slot dynamics predictor, index-aligned three-step prediction, and joint rather than pooled slot regularization. Plan by comparing equal indices. Stacking matters because treating every slot as an independent regularizer sample can permit many slots to move together while the aggregate distribution looks diverse.

### 3. What is the method motivation?

Persistent assignments make future prediction cheaper than arbitrary index swapping, while variance/normality pressure makes static collapse costly. Relational prediction matters for passive entities whose motion depends on another entity's action. This is an inductive bias supported by controls, not a proof that the objective discovers universal object semantics.

### 4. What data does it use?

Offline reward-free trajectories for Two-Room, Reacher, PushT and OGBench Cube follow LeWM's data pipeline. Balls2D adds controlled bouncing/colliding or pushed discs, with 500 scripted 64-frame training episodes per setting and 60 held-out prediction clips; simulator positions are evaluation-only. Real-video studies use 136 real PushT episodes and 997 Berkeley UR5 episodes in a single scene. A 5,000-episode multi-kitchen BridgeData V2 subset tests the harder multi-scene regime and exposes a failure. The paper does not train a general multi-environment visual foundation model.

### 5. How is it evaluated?

Goal-conditioned simulation control, open-loop disc-position prediction, best-slot affine identity R², linear state probes, recolored goals and objective/planning-cost ablations. The four-task benchmark uses 500 paired episodes per training seed; S²-JEPA and retrained LeWM use three seeds. DINO-WM uses only 200 episodes, and released checkpoints or single-seed C-JEPA runs enter some comparisons. Shift tests use 200 paired episodes per seed. Planning times for the main from-scratch comparisons are measured back-to-back on one H100 node.

The identity score selects the best slot per known entity; it is not an exhaustive multi-object identity-switch or segmentation metric. Fixed CEM settings help comparison but do not equalize every architecture, preprocessing choice or training budget.

### 6. What are the main results?

- Four-task mean success: **83.5%** versus retrained LeWM **82.6%**; released Delta-JEPA is stronger at **88.8%**. S²-JEPA uses 3.42M versus about 18M parameters and 435 versus 583 ms per CEM solve in the reported timing comparison.
- PushT succeeds at **82.6%**, below retrained LeWM's **92.0%**. Pooling slots for SIGReg lowers the former to **13.3%**; no regularizer gives **3.2%**; Chamfer prediction gives **7.2%**; replacing the relational predictor with per-slot MLPs gives **48.4%**.
- On the same trained PushT model, Chamfer planning gives **63.2%**, Hungarian **72.8%**, and permuted goal indices **7.5%**. The planner really uses the index contract, although that does not alone establish globally semantic identity.
- Adding a feature term at planning time raises mean four-task success to **87.0%**, exposing a position-only cost limitation rather than requiring new training.
- Whole-goal recoloring leaves Two-Room at **99.5%**, but Reacher falls to **7.8%**; pretrained DINO-WM gets **80.0%** on recolored Reacher.
- Distinct-color discs achieve near-perfect binding in the reported low-count settings. Identical-color free-moving discs have identity R² around **0.21–0.27**, with slots tending toward their centroid. All four tested BridgeData variants produce static slots instead of tracking the moving gripper.

### 7. What is actually novel?

The combination of decoder-free from-scratch learning, explicit keypoint/local-feature slots, index-aligned prediction, joint slot-set regularization and direct index-matched latent planning. Keypoints, ordered channels, particle dynamics, slot models and latent MPC are established ingredients. The novelty is a particular predictive interface and its training recipe, not the invention of object-centric learning or a generally solved tracking problem.

### 8. What are the strengths?

The structure is directly consumed: the planner's objective reads coordinates rather than merely visualizing attractive slots after training. Fixed-encoder loss ablations and same-model cost interventions make the mechanism more legible. Size-matched and pooled-vector controls help test whether a small CNN alone explains the result. Explicit identical-object and BridgeData failures are especially valuable boundaries on the abstract's broad binding language.

### 9. What are the weaknesses, limitations, or red flags?

The per-frame encoder mainly distinguishes entities by appearance; identical heatmap responses collapse to an average position. Multiple slots can bind one rigid body while spare slots stay on background, so this is not one-object/one-slot discovery. A position-only cost ignores orientation/contact information stored in features. Color robustness is task dependent, not invariant in general.

Cross-scene appearance/layout variation can satisfy a batch-distribution objective without representing within-scene motion. The authors connect this shortcut to the BridgeData failure; the failed variants do not establish that all multi-scene solutions are impossible. Real-video tracking is not real-robot control or demonstrated sim-to-real transfer.

The LeWM comparison changes encoder, predictor, two-versus-three-frame history, rollout objective, regularizer weighting and optimizer settings. Three-seed controls are useful, but not every baseline has matched retraining or episode counts. No blanket state-of-the-art success claim is justified.

### 10. What challenges or open problems remain?

Maintain identity through indistinguishable objects, crossings, occlusion, new object counts and genuine scene changes. Prevent cross-scene statistics from substituting for dynamic state. Represent uncertainty over correspondence and dynamics instead of committing to one soft-argmax point. Decide which physical variables are required by a task-specific planner.

### 11. What future work naturally follows?

Compare within-scene/temporally conditioned regularization with the existing mixed-batch statistic while holding scene diversity fixed. Add multi-frame evidence or explicit identity uncertainty, testing visually identical entities rather than only distinct colors. Evaluate feature-aware costs under appearance shifts, not just clean goals. Separate loss, encoder, history and optimizer changes against a consistently retrained baseline; then test closed-loop real-world control.

### 12. Why does this matter for cabbageland?

It operationalizes explicit state: ordered coordinates are a reusable contract between perception, dynamics and planning. The more general lesson is about anti-collapse design. “Diverse across the batch” is not synonymous with “captures the state that changes within this world.” That distinction transfers to compositional representations, continual learning and memory systems whose training batches mix many environments.

### 13. What ideas are steal-worthy?

1. Make correspondence an explicit learned interface, then test whether the consumer actually depends on it by permuting indices.
2. Separate geometry used for coarse planning from local features used for pose/contact refinement; measure the trade-off rather than declaring one universally sufficient.
3. Diagnose joint collapse, not only per-component marginal variance. Also test whether environmental diversity lets the regularizer pass for the wrong reason.
4. Pair every identity claim with identical-object and multi-scene controls. Nice colored trajectories are not enough.
5. Report fixed-backend representation controls alongside full closed-loop results, with planner execution frequency and total solve latency visible.

### 14. Final decision

**Preserve as a highly relevant, bounded mechanism paper.** Reproduce the index/regularizer/cost interventions before borrowing the architecture. The next decisive experiment is within-scene anti-collapse regularization on diverse scenes with identical objects—not another aggregate success improvement on the same fixed-camera tasks.
