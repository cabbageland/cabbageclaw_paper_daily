# Reward Fine-tuning of One-step Generators via Backward Drifting

## Basic info

* Title: Reward Fine-tuning of One-step Generators via Backward Drifting
* Authors: Jiwoo Yoon, Hyunsoo Song, Hoseong Hwang, Jaehoon Hahm, Kyumin Choi, Minjung Gim, Jaewoong Choi
* Year: 2026
* Venue / source: arXiv preprint, submitted December 2, 2026
* Link: https://arxiv.org/abs/2612.03760
* Date surfaced: 2026-12-03
* Why selected in one sentence: Turn black-box reward fine-tuning into an implicit transport update followed by regression while exposing the difference between ideal distribution-level stability and approximate neural training.

## Quick verdict

* Highly relevant

Preserve the transport construction and the offline/online distinction. It gives a concrete alternative to likelihood-based or reward-gradient-based optimization of one-step generators. Do not promote exact JKO descent into an unconditional stability guarantee for entropic mini-batch feature-space transport and incomplete neural regression.

## One-paragraph overview

Forward drifting constructs a target by explicitly shifting generated samples along a field; overly aggressive updates can be unstable. This paper instead uses an implicit Wasserstein/JKO update toward a reward-tilted distribution, rewrites it as source-fixed unbalanced optimal transport, and places reward directly in the pairwise transport cost. A Sinkhorn approximation supplies barycentric targets for regression of the existing generator, so inference remains one-step. Image experiments use pretrained feature extractors and an online variant that repeatedly tilts the current distribution rather than retaining a fixed reference. Primary full text was read: main formulation, propositions, methods and principal results, plus selected appendix proof, implementation, prompts, hyperparameters and cost sections. This is not an exhaustive proof, visual, code or reproduction audit.

## Model definition

### Inputs

The generator f_theta receives sampling noise and either an ImageNet class label or a text prompt. Training additionally uses batches of generated candidates, scalar reward evaluations, a transport step size h, reward scale alpha and a pretrained feature extractor. The offline target candidates come from the initial generator; the online variant uses the current outer-step generator. These reference choices change the objective.

### Outputs

A single generator evaluation produces an image. During training, the transport solver produces a source-to-target plan and its barycentric projection; these are regression targets, not extra inference-time outputs or a learned policy likelihood.

### Training objective (loss)

For the fixed-reference idealization, optimize expected reward minus alpha times KL(rho || rho_0). Its optimum is rho_r proportional to exp(r/alpha) rho_0. A JKO step minimizes W2(rho,rho_k)^2/(2h) + KL(rho || rho_r).

Equivalently, optimize a plan pi whose source marginal is rho_k, with objective E_pi[||x-y||^2/(2h) - r(y)/alpha] + KL(pi_1 || rho_0). The source is fixed; the target marginal is relaxed. Reward enters through evaluations at y, not through its derivative.

The ideal generator regression is L_k(theta)=E_epsilon ||f_theta(epsilon)-stopgrad(g_k(f_theta_k(epsilon)))||^2, with g_k(x)=E_pi[y|x]. In practice, entropically regularized mini-batch Sinkhorn approximates the plan, barycenters approximate the target, and image transport is implemented in pretrained feature space. The offline fixed-reference theorem does not automatically cover these approximations. The online variant replaces the initial reference by rho_k at each outer step, repeatedly re-tilting the current distribution; step count becomes part of the reward-pressure control.

### Architecture / parameterization

The contribution is a training rule, not a new generator backbone. Experiments fully fine-tune MeanFlow SiT-XL/2 at 256x256, use LoRA rank 16 for SD-Turbo at 512x512, and rank 32 for SANA-Sprint 1.6B at 1024x1024. Transport uses a latent MAE for MeanFlow and DINOv2 for the text-to-image models. The pretrained representation is a substantive dependency even though no reward gradient or adversarial critic is required. Reported image settings use 10 or 15 Sinkhorn iterations and finite inner neural updates.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Reward-optimize a one-step implicit generator without a tractable policy density, a multi-step denoising trajectory or differentiable reward. Improve stability relative to explicit drifting rather than paying for adversarial optimization of every implicit step.

### 2. What is the method?

Freeze an outer-step generator, draw conditioned source/target candidates, evaluate target rewards, form a reward-adjusted squared-distance transport cost, solve an approximate unbalanced transport problem, and regress toward its barycenters. Repeat with either the original or current generator supplying the reference distribution. Deployment retains only the resulting one-step generator.

### 3. What is the method motivation?

Explicit Euler steps have step-size restrictions; the exact implicit JKO minimizer decreases its energy for any h by comparison with the previous distribution. Reward can be moved from the KL target into a transport cost, avoiding reward gradients. Barycentric regression avoids sampling variance from the conditional transport plan. These facts motivate the implementation; they do not eliminate finite-sample, representation or fitting error.

### 4. What data does it use?

ImageNet for class-conditioned MeanFlow experiments. SD-Turbo trains/evaluates on disjoint Pick-a-Pic v2 prompt splits. SANA-Sprint/HPSv2 trains on Pick-a-Pic prompts and evaluates on 1,632 PartiPrompts. SANA-Sprint/GenEval uses 800 training prompts disjoint from 553 official evaluation prompts. Scalar rewards include JPEG compressibility, CLIP-red, PickScore, HPSv2 and GenEval. This is image-generator post-training, not new physical-world data or a robot-control demonstration.

### 5. How is it evaluated?

A 2D particle experiment varies step size and reward scale without a neural generator, isolating the discretization. Image experiments span three resolutions and multiple rewards, with target and held-out reward metrics, FID, compositional GenEval, transport-step/batch ablations and online/offline comparison. Baselines include DPO, RJKO, DrPO, RWTD and gradient-based methods where available. The appendix reports SD-Turbo training GPU-hours. Some comparisons reuse earlier reported results rather than reproducing every baseline under one complete budget.

### 6. What are the main results?

- One-NFE SANA-Sprint GenEval improves from 0.73 to 0.86; RWTD scores 0.80. Position/counting/attribution improve, but not every submetric does: colors drops from 0.89 to 0.88.
- With HPSv2 as the SANA target, target reward improves 30.31 to 32.74 and held-out GenEval 0.73 to 0.75. DRaFT gets target reward 37.02 but GenEval 0.62. Better target score and better generalization are not interchangeable.
- SD-Turbo/HPSv2 rises from 27.26 to 28.49. Gradient-free DPO and RJKO achieve higher target rewards in that comparison; the proposed method has useful held-out-reward trade-offs instead of universal dominance.
- SD-Turbo/HPSv2 training takes 24 A100 GPU-hours versus RWTD's 21 and DrPO's 64. One-step generation does not mean the training loop is cheap.
- In the 2D study, implicit particle updates remain stable over tested step sizes where the explicit comparator diverges. This is not a direct neural-network stability experiment.

All figures are author-reported. The inspected tables do not establish multi-seed uncertainty for these differences.

### 7. What is actually novel?

A drifting-style regression construction for reward-cost unbalanced transport implementing backward rather than forward Wasserstein steps. JKO, unbalanced transport, Sinkhorn, feature-space distances and reward tilting are existing ingredients. The useful combination avoids the adversarial JKO solver and does not require reward gradients; it is not the invention of implicit optimization or a new image architecture.

### 8. What are the strengths?

A legible mathematical target; explicit offline/online separation; black-box reward support; unchanged inference cost; tests that isolate discretization; meaningful held-out metrics; disjoint GenEval prompts; and appendix disclosure of feature, sampling and compute requirements. The failure mode and the replacement update can be independently investigated.

### 9. What are the weaknesses, limitations, or red flags?

Exact measure-level minimization is not entropic finite-plan barycentric projection plus a few neural gradient steps. A barycenter need not preserve the plan's target marginal for a diffuse plan; transport-map assumptions matter. The main fixed-reference improvement proposition explicitly assumes an appropriate minimizer induced by a transport map. Finite-batch feature geometry and entropy introduce additional discrepancies.

The image experiments primarily use a moving reference, so their reward pressure cannot be explained as staying close to the initial generator under one fixed KL penalty. Online re-tilting may concentrate the distribution over repeated steps. DINOv2/latent-MAE similarity can miss task-relevant differences, and candidate generation may not cover useful modes. Some target-reward improvements coexist with worse other metrics. Gradient-based methods outperform it on some differentiable rewards. Neither diversity preservation nor broad human-preference improvement follows from optimized GenEval alone.

### 10. What challenges or open problems remain?

Quantify errors from transport entropy, mini-batch support, feature choice, finite Sinkhorn iterations and approximate generator fitting. Establish whether the online method has useful diversity/calibration behavior across much longer training. Clarify equal-budget performance against same-batch DiffusionPOND and other few-step methods. Separate ideal monotonicity from empirically observed stability and report uncertainty.

### 11. What future work naturally follows?

Compare offline and online versions under matched rewards, sample budgets and wall time. Vary representation and entropy independently. Measure whether the generator actually realizes the intended transport marginal. Evaluate seed diversity, prompt-shift generalization, reward misspecification and intervention-specific correctness. Try adaptive transport radii or conservative reference refreshes, but treat them as experiments, not guaranteed consequences of this paper.

### 12. Why does this matter for cabbageland?

It is a concrete generative-model optimization mechanism rather than another agent wrapper. The reusable decomposition is to define a controlled distribution update first, then train a parameterized system to realize it. That applies conceptually to generative policies too, but this paper does not demonstrate robot transfer or closed-loop control, and that extension needs its own evaluation.

### 13. What ideas are steal-worthy?

- Put non-differentiable utility in a transport cost instead of forcing it through a learned reward gradient.
- Treat transport construction and neural realization as separate modules with separate diagnostics.
- Make initial-reference versus current-reference regularization an explicit experimental axis.
- Use a low-dimensional particle study to isolate an optimizer mechanism before adding the neural approximation.
- Report reward, held-out composition, diversity and full training cost separately.
- Keep the representation metric visible: a frozen feature extractor is an assumption about which differences count.

### 14. Final decision

Preserve as a highly relevant one-step reward-optimization note. Prototype only with strong RWTD/DrPO and DiffusionPOND baselines, explicit feature/entropy controls, and fixed-versus-moving-reference comparisons. Borrow the update design; do not borrow an unconditional claim that approximate neural training is stable for any step size.
