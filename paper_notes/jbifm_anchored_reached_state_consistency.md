# There and Back Again: Higher-Order Bidirectional Consistency for Few-Step Flow Matching

## Basic info

* Title: There and Back Again: Higher-Order Bidirectional Consistency for Few-Step Flow Matching
* Authors: Krishna Srikar Durbha, Shashank Gupta, Alan C. Bovik
* Year: 2026
* Venue / source: arXiv preprint, under review; arXiv:2612.18933v1
* Link: https://arxiv.org/abs/2612.18933
* Date surfaced: 2026-12-14
* Why selected in one sentence: It isolates an inversion-time state-distribution mismatch and adds a teacher-anchored local-velocity constraint, while exposing failures of unanchored self-consistency and sensitive loss balancing.

## Quick verdict

* Highly relevant

Preserve as a concrete flow-model training idea and an unusually instructive ablation read, not as a universal few-step generation winner. The strongest result is improved inversion/reconstruction without extra inference evaluations; image quality, editing strength and training cost must be evaluated separately. Based on the full main text and selected appendices B, E and F plus related editing tables; no code execution, exhaustive proof audit or result reproduction.

## One-paragraph overview

MeanFlow learns average velocity over a time interval, allowing a single network evaluation to take a large generative step. BiFM ties forward and backward predictions at analytically constructed endpoints, enabling inversion, but the next inverse step is evaluated at a model-reached state that training never queried. JBiFM constructs such a state with one backward step from a true cleaner interpolant and asks its instantaneous velocity to agree with a detached prediction at the corresponding true noisier interpolant. The analytical state anchors the comparison, while gradients update both the landing and the field around it. This helps reconstruction substantially at several budgets, but purely self-forced agreement can degrade generation, and the benefit changes with model capacity and relative loss strength.

## Model definition

### Inputs

The network receives an image latent z, current time t, signed interval h=t-r, and class or text conditioning. The diagonal h=0 represents instantaneous velocity. ImageNet uses SD-VAE latents at 256×256 image resolution; SD3 students operate at 512×512 and additionally embed guidance. There is no retrieved memory, symbolic state or long-horizon action history.

Training draws an image latent x and Gaussian noise epsilon, with linear interpolants z_t=(1-t)x+t epsilon and z_r=(1-r)x+r epsilon. Here t=0 is data and t=1 is noise. These interpolants share x and epsilon but generally are not two points on the same marginal ODE trajectory.

### Outputs

u_theta(z,t,h) predicts the latent-shaped average velocity for a finite interval. Generation advances by z_r=z_t-h u_theta(z_t,t,h); inversion uses a negative interval. v_theta(z,t)=u_theta(z,t,0) is the model's instantaneous-velocity prediction. The model emits neither a new solver schedule nor an uncertainty certificate.

### Training objective (loss)

The full objective is MeanFlow regression plus a warm-started sum of bidirectional and higher-order consistency losses:

`L = L_MF + lambda(k) * (L_BiFM + L_HO)`.

- **MeanFlow:** Regress u_theta against a stop-gradient target consisting of the conditional velocity epsilon-x minus an interval-scaled total derivative/JVP. The h=0 case becomes ordinary flow matching. SD3 distillation substitutes teacher-model velocity for the analytic conditional velocity in the distillation construction.
- **BiFM:** Match u_bwd=u_theta(z_r,r,-h) to the detached forward average velocity u_fwd=u_theta(z_t,t,h), excluding h=0.
- **JBiFM addition:** Form `z_hat_t = z_r + h*u_bwd`. Penalize `D(stopgrad(v_theta(z_t,t)) - v_theta(z_hat_t,t))`, where D is a coordinate-averaged pseudo-Huber distance. Backpropagation passes through the reached state and its velocity evaluation, not through the target branch.

The target velocity is a learned, detached prediction at a data-anchored state, not an independent ground-truth velocity oracle or permanently frozen second network. The retained MeanFlow objective supplies the primary data supervision. Loss weights are one in the reported recipe, but adaptive weighting of L_MF changes effective gradient balance: SD3 generation uses p=0.75 and editing p=1. These are different trained students.

### Architecture / parameterization

ImageNet uses class-conditioned SiT-B/2, L/2 and XL/2 transformers; XL/2 has 677M parameters. SD3-Medium uses rank-256 LoRA on image-stream attention/MLP and other specified projections, with added trainable interval/guidance embeddings; text-stream attention projections stay frozen. A width-512 MLP supplies the 2D objective-family experiments. JBiFM adds a training objective, not a separate inverse network. Each training iteration has five counted evaluations, including the existing MeanFlow JVP machinery, versus three for BiFM; the new terms require no additional JVPs.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

A few-step model can generate plausible samples yet invert and reconstruct poorly. Training at analytic interpolants does not teach the field how to behave at the imperfect states produced by its own large inverse steps. Endpoint agreement alone leaves this local behavior weakly constrained.

### 2. What is the method?

Retain MeanFlow and BiFM, reconstruct a noisier state from an analytic cleaner endpoint, then match its instantaneous velocity to the detached velocity at the true noisier endpoint. Unlike a fully self-forced round trip, the backward input is not itself a model-generated forward landing.

For a small landing error delta=h(u_bwd-v_star), the velocity discrepancy is approximately J_v(z_t)delta. Under squared distance, the leading penalty is proportional to h² times the squared norm of J_v(z_t)(u_bwd-v_star). This describes a Jacobian-weighted error signal, not an explicit extra Jacobian loss computed during training. Insensitive directions can remain weakly constrained.

### 3. What is the method motivation?

If both directions can change together, a model may become self-consistent without remaining faithful to the data. Teacher-anchored reconstruction limits this escape route. The chosen constraint also targets the less directly supervised backward branch: the forward branch already receives MeanFlow differential supervision.

The price is bias. Because paired analytic interpolants need not share a marginal flow trajectory, the proposed higher-order term need not vanish even for the exact flow map. This is an empirically useful regularizer, not an exact characterization of the desired solution.

### 4. What data does it use?

Sampled 2D distributions test alternative objectives. ImageNet training uses the standard training images, SD-VAE latents, 400K iterations and batch 256, without classifier-free guidance. SD3 adaptation uses one million Recap-DataComp-1B images for 32K iterations at batch 32. Generation evaluation uses ImageNet and COCO-5K; real-image editing uses PIE-Bench. These are image experiments, not video, physical-time dynamics or embodied deployment.

### 5. How is it evaluated?

Generation measures FID, sFID, Inception Score, precision and recall. ImageNet inversion/reconstruction uses PSNR, SSIM and LPIPS across 50K validation images, conditioned on the original class. The reconstruction table's four steps means four inversion and four regeneration steps, not four total network calls. SD3 editing uses a common adapted RF-Inversion protocol, background-preservation metrics and CLIP edit alignment. Models are compared at matched training iterations, not matched training wall time.

The alternative self-/teacher-forcing objective ladder is evaluated on 2D targets. Only the selected JBiFM variant receives the full image-scale comparison.

### 6. What are the main results?

- **Reconstruction:** SiT-XL/2 at four steps per direction improves SSIM from BiFM's 0.447 to 0.616, PSNR from 14.84 to 20.10 dB, and LPIPS from 0.460 to 0.244. At eight steps, SSIM is 0.665 versus 0.598. The VAE-only SSIM reference is 0.709, so remaining error is not negligible.
- **Generation:** XL/2 one-step FID improves from 22.58 to 21.74; four-step FID from 15.89 to 15.76. This is a much smaller effect than the reconstruction improvement. At 50 steps, SiT-B/2 worsens from 29.88 to 31.10.
- **SD3 generation:** With p=0.75, one-step FID is 49.50 versus BiFM's 57.02. Two-step FID is 28.32 versus MeanFlow's 32.80 and BiFM's 33.00. One-step quality remains poor relative to the higher-budget teacher.
- **Editing trade-off:** At eight steps and p=1, background LPIPS improves from BiFM's 0.170 to 0.150 and PSNR from 19.04 to 19.67 dB, but CLIP falls from 22.70 to 22.54. Better preservation is not uniformly stronger editing.
- **Sensitivity:** At p=0.5, MeanFlow beats JBiFM on most generation step counts. At p=1, JBiFM's one-step COCO FID is worse than both baselines. A favorable weighting is part of the result.
- **Cost:** Reported training-step cost is 1.25–1.29× BiFM; inference has no extra evaluations. No independent replication was performed here.

### 7. What is actually novel?

The incremental contribution is teacher-anchored instantaneous-field matching at a backward-reached state within a bidirectional average-velocity model, with first-order analysis and an explicit comparison against self-forced alternatives. It does not introduce exposure bias, bidirectionality, self-generated-state training or consistency objectives in general. “Higher-order” refers to local flow behavior beyond endpoint position; inference remains a finite-step average-velocity sampler, not a newly higher-order numerical solver.

### 8. What are the strengths?

A precise train/inference mismatch, a small objective change, a useful negative-control family, evaluation of generation and inversion separately, and candid appendix evidence that loss balancing changes the ranking. The method retains the sampling architecture and pays its overhead during training rather than silently increasing inference compute.

### 9. What are the weaknesses, limitations, or red flags?

The self-forcing collapse evidence is limited to 2D toys; it is not a theorem that self-forcing fails in general. BiFM is reimplemented because official code was unavailable, with discrepancies against published numbers. Matching training iterations still gives JBiFM more training compute. Image-scale comparisons do not cover the complete objective ladder, and the tables inspected do not establish training-seed robustness.

Generation/edited-background gains are sensitive to p, capacity and budget; distinct generation/editing students prevent a blanket one-checkpoint claim. Better reconstruction need not mean better semantic editing, and no global invertibility, stability or long-horizon guarantee follows from a local Taylor expansion. The paper does not establish video, 3D or physical-world transfer.

### 10. What challenges or open problems remain?

Explain which state-error directions the field Jacobian fails to penalize, how the introduced bias interacts with accurate flow learning, and whether a longer inverse chain visits states outside the one-step training neighborhood. Determine whether objective weights can be selected without task-specific favorable metrics, and separate preservation from reluctance to edit.

### 11. What future work naturally follows?

Run the complete teacher-/self-forcing ladder at image scale with multiple seeds and matched wall time. Match gradient norms rather than nominal coefficients, sweep edit strength, and evaluate a common checkpoint on both generation and editing. Test longer schedules, full text-to-image training and video only after the image mechanism survives these controls. A joint instantaneous/average-velocity head could reduce the extra training passes.

### 12. Why does this matter for cabbageland?

It is a mechanism-rich diffusion/flow result with a cheap inference footprint and a useful warning about self-referential objectives. For controllable generative models, accurate endpoints and small cycle residuals are incomplete diagnostics: inspect the local field at the actual reached state and identify what anchors it. This lesson transfers as an experimental design principle, not as established empirical transfer to a world model.

### 13. What ideas are steal-worthy?

- Train on one-step reached states while retaining an analytic/data-grounded input anchor.
- Compare local behavior at true and reached states, not only their endpoint distance.
- Measure gradients of each loss; equal scalar weights can conceal orders-of-magnitude imbalance.
- Include a deliberately unanchored self-consistency control to expose collusion between learned branches.
- Report generation, reconstruction, edit strength and total training cost as different axes.

### 14. Final decision

Preserve as **directly relevant, highly relevant**, especially for inversion-aware flow training and experimental controls. The first experiment to steal is a matched-compute comparison of endpoint-only BiFM versus teacher-anchored reached-state field matching, including the full weighting sweep and separate edit-strength evaluation. Do not present it as a universal few-step quality improvement, a proof against self-forcing, or an invertibility guarantee.
