# Anisotropic Stochasticity for Inference-Time Scaling of Flow Models

## Basic info

* Title: Anisotropic Stochasticity for Inference-Time Scaling of Flow Models
* Authors: Yeonwoo Cha, Yunseo Park, Seunghoon Hong
* Year: 2026
* Venue / source: arXiv preprint, submitted December 1, 2026
* Link: https://arxiv.org/abs/2612.01677
* Date surfaced: 2026-12-02
* Why selected in one sentence: Shape branching noise through a flow's endpoint geometry and derive the drift correction instead of treating test-time exploration as isotropic jitter.

## Quick verdict

* Highly relevant

Preserve the covariance-shaped transition and the derivative-aware accounting, not a claim that arbitrary flow policies now have exact or safe search. The local endpoint-variance argument is clean, and the method transfers between image generation and offline control. Learned Jacobians, approximate matrix-square-root sampling and reward selection limit what carries over from the exact continuous-time derivation.

## One-paragraph overview

Particle search duplicates promising intermediate flow states, but duplicated trajectories need noise to separate. Ordinary isotropic noise spends much of its variance in directions that barely alter the predicted endpoint. The paper uses posterior endpoint covariance to orient that noise, derives a marginal-preserving drift adjustment that reduces to flow acceleration, and approximates the required covariance-square-root product with Lanczos iterations. The pretrained generator need not be updated; the expensive transition is inserted only when particles branch. Primary full text was read: main method/theorem statements, experiments/analysis, and selected appendix derivation, cost, Lanczos, control and approximation sections. This is not a complete proof, visual, implementation or reproduction audit.

## Model definition

### Inputs

A pretrained time-dependent velocity field receives intermediate state x_t, time t and its ordinary conditioning. Image experiments use text-conditioned FLUX.1-dev at 512x512. Control uses a QGF flow-policy backbone and IQL critic in OGBench. Search additionally maintains particles, weights, a reward/alignment strength and a noise schedule; the critic supplies control selection scores.

### Outputs

The learned network outputs velocity, not covariance directly. For the independent Gaussian linear interpolant x_t=(1-t)x_0+t x_1, endpoint prediction is m_t=x_t+(1-t)u_t. Its derivatives define an estimated covariance and new stochastic particle states. Final outputs are selected images or five-action chunks: 10 dimensions for pointmaze-giant and 25 for cube-triple.

### Training objective (loss)

The theoretical base is conditional flow matching: regress the interpolant velocity x_1-x_0 with squared error. This contribution modifies inference, not FLUX training. The offline-control backbone is reproduced from QGF with an IQL critic; the inspected setup does not justify presenting a newly derived policy-training loss as part of this contribution. Search targets a reward tilt proportional to p_1(x) exp(beta r(x)); intermediate endpoint rewards are proxies for terminal rewards.

### Architecture / parameterization

FLUX.1-dev and QGF remain the learned backbones. For the exact Gaussian linear flow, Sigma_t=((1-t)^2/t)[I+(1-t)J_x u_t]. Use Sigma_t as the noise covariance. The drift becomes u_t minus (g_t^2/2)(1-t)^2 times acceleration a_t=partial_t u_t+J_x u_t u_t. A JVP evaluates acceleration; two Lanczos iterations use covariance-vector products, implemented by VJPs under approximate Jacobian symmetry. No dense covariance is formed.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Make particle branching produce genuinely different endpoint candidates per unit compute. Intermediate-state dispersion alone can be wasted when the generator contracts those directions.

### 2. What is the method?

Replace isotropic transitions at branching with posterior-covariance-shaped noise and its matching drift. Retain the ordinary particle weighting/resampling procedure. Reuse the velocity computation graph for derivative passes.

### 3. What is the method motivation?

For a small step, endpoint variance is approximately h g_t^2 tr(J_m A J_m^T). The exact Gaussian-interpolant identity makes covariance proportional to J_m. At equal total noise variance, this allocation cannot reduce the leading-order endpoint-variance expression relative to isotropic noise. This is a local diversity statement, not a reward-improvement theorem.

### 4. What data does it use?

Pretrained FLUX.1-dev; 45 animal prompts for aesthetic alignment and 553 GenEval prompts for ImageReward alignment. Control uses OGBench pointmaze-giant and cube-triple with reproduced QGF backbones trained for 500k steps. No new universal world-state dataset or physical-system identification is introduced.

### 5. How is it evaluated?

Against best-of-N and isotropic SMC, counting derivative/noise-sampling costs in NFEs. Image results average five runs and include unoptimized PickScore/GenEval metrics. Control covers five tasks per environment with 30 evaluation seeds and reports success plus execution steps. Additional tests match noise magnitude, vary Lanczos iterations, and compare JVP/VJP implementations; important ablations use one fixed seed.

### 6. What are the main results?

An eight-prompt norm-matched diagnostic gives leading-order endpoint variance 124.76 versus 1.32, about 94.4x—not a comparable reward multiplier. Table 5 reports aesthetic reward 6.544 to 6.591 with 41.72 to 44.25 seconds/image, and pointmaze success 0.200 to 0.267 with 13.34 to 14.35 seconds/returned action. Main scaling plots favor the proposed reward–compute trade-off in both domains; no precise plot values are inferred here.

### 7. What is actually novel?

The combination of endpoint-sensitivity analysis, posterior-covariance branching and an acceleration-form marginal-preserving correction. Covariance identities, SMC and Lanczos are prior tools. The contribution is a transition kernel usable inside search, not a new backbone, reward model or globally optimal explorer.

### 8. What are the strengths?

A concrete failure mechanism and a computable fix; noise-norm controls; held-out reward metrics; explicit derivative, wall-time and memory accounting; image and non-robotic control evidence. The implementation URL responds at https://github.com/yeonwoo378/aniso-sde-scaling, but was not audited.

### 9. What are the weaknesses, limitations, or red flags?

Exact identities require the true marginal velocity; learned derivatives need not be symmetric or define an exact PSD covariance. Two-step Lanczos and finite time steps are approximations. Exact base-marginal preservation does not survive as an unconditional guarantee for reward-selected outputs. A FLUX transition is 3.41x slower and uses 47.6 rather than 38.6 GiB; a control transition is 2.05x slower. Whole-search overhead depends on branching frequency. Small prompt sets, two control environments and one-seed ablations limit breadth; held-out metrics do not eliminate reward hacking.

### 10. What challenges or open problems remain?

Quantify covariance/derivative error, bias after discretization and selection, and behavior near interpolant endpoints. Establish whether greater predicted endpoint spread remains useful under distribution shift, imperfect critics and longer control horizons.

### 11. What future work naturally follows?

Compare symmetric/PSD-corrected approximations and JVP/VJP variants at matched wall time and memory. Sweep branching frequency and particle count; evaluate rare reward failures and longer action horizons. Separate covariance orientation from scale and drift correction in repeated-seed ablations.

### 12. Why does this matter for cabbageland?

It is a reusable design for generative search and control: ask which latent perturbations change a consequential endpoint, then pay for those directions explicitly. It does not recover physical state or make a policy calibrated; the uncertainty is a model-conditional endpoint covariance, not certified decision uncertainty.

### 13. What ideas are steal-worthy?

Measure endpoint effects, not latent displacement. Allocate noise using an existing predictor's local geometry. Derive compensating drift when changing stochasticity. Cache derivative computation, but report its memory bill. Keep optimized reward, held-out utility and actual execution behavior separate.

### 14. Final decision

Keep as a high-priority mechanism note and sampler baseline. Prototype first on a small non-robotic flow-control problem with norm-matched noise and explicit JVP/VJP checks. Treat exact-model marginal claims and empirical reward gains as separate evidence.
