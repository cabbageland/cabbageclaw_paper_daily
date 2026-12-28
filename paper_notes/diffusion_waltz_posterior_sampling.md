# Diffusion Waltz: MCMC Posterior Sampling with Diffusion Priors in Three Steps

## Basic info

* Title: Diffusion Waltz: MCMC Posterior Sampling with Diffusion Priors in Three Steps
* Authors: So Takao, Gregory David Bellchambers, Daniel Owen-Lloyd, Luke Ye, Sanmitra Ghosh and Michalis Michaelides
* Year: 2026
* Venue / source: arXiv preprint, v1; not independently verified as an accepted venue paper
* Link: https://arxiv.org/abs/2612.40150
* Date surfaced: 2026-12-28
* Why selected in one sentence: It turns conditional diffusion denoising into a prior-reversible MCMC proposal while making the gap between ideal exactness, approximate kernels and finite-budget mixing unusually explicit.

## Quick verdict

* Highly relevant

Preserve the proposal/correction interface and its assumption ledger. The important result is not that any diffusion edit becomes an exact posterior sampler: the denoising operation must implement the right conditional law. Conditional noising improves practical exploration, but the strong derivative-free ensemble version breaks exact reversibility, and no asymptotic theorem proves that the short practical chains have mixed.

## One-paragraph overview

Given a learned prior and an observation likelihood, Diffusion Waltz repeatedly noises a current clean sample, denoises it into a proposed clean sample, and applies a Metropolis–Hastings accept/reject step. With exact conditional denoising, the proposal is reversible with respect to the prior, so its unknown density cancels from the acceptance ratio. An observation-directed noising kernel accelerates likelihood improvement while retaining a tractable correction. The paper connects the basic construction to preconditioned Crank–Nicolson, specifies why an ordinary deterministic flow denoiser is not a valid drop-in replacement, and evaluates idealized posterior tests, image inversion, PDE inversion and two-stage 3D mass-conditioned generation. Strong practical results coexist with approximate denoisers, ensemble-induced bias and slow mixing.

Read basis: full main text and selected training-objective, stability-assumption and Navier–Stokes protocol/timing appendices from the [PDF](https://arxiv.org/pdf/2612.40150). Mathematical statements were inspected for mechanism and scope, not independently proved. No implementation replication or independent posterior audit.

## Model definition

### Inputs

The inference wrapper receives observation `y`, an evaluable likelihood `p(y | x)`, a current clean state `x`, a noise/interpolation level `t`, a tractable forward noising distribution and a conditional denoiser. A learned velocity/score model consumes the noisy state and time; the observation does not require retraining that prior. Gradient-based conditional noising also needs derivatives of the forward observation model. The derivative-free ensemble variant uses current clean particles and their predicted observations to estimate a Kalman-style update.

### Outputs

A proposed clean state and an accept/reject decision per cycle; repeated cycles produce an empirical collection of posterior candidates. Depending on the application, states are points, images, physical fields or a two-stage geometry generator's latent/geometry variables. Uncertainty is estimated from the resulting ensemble, not emitted as a separately trained calibrated confidence head.

### Training objective (loss)

Waltz itself is an inference algorithm, not a new end-to-end posterior-training loss. Appendix A describes learned prior velocities fitted by squared flow-matching error against the interpolant derivative, and scores fitted by squared error against the conditional noising score. For `x_t = alpha_t x_0 + beta_t x_1`, the velocity target is `alpha_dot_t x_0 + beta_dot_t x_1`.

Experiments reuse pretrained diffusion priors, train/fine-tune a functional-flow prior for fluid fields, and fine-tune TRELLIS.2 on bracket geometry. A stochastic flow-map denoiser is another possible learned conditional sampler, not a license to substitute an arbitrary one-step predictor. Prior-training, denoiser approximation and inference tuning remain separate sources of cost and error.

### Architecture / parameterization

A sampling wrapper around existing generative models rather than one universal network. The basic proposal uses a noising/conditional-denoising pair. Conditional noising uses either a Levenberg–Marquardt/adjoint-derived update or an ensemble Kalman update before denoising. Functional-flow and image priors supply different state parameterizations; the geometry experiment uses the two-stage TRELLIS.2 generator. “Three steps” means noise, denoise and correct in each repeated MCMC cycle, not three neural evaluations for a finished sample.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Sample plausible states consistent with observations when the prior is accessible through a generative model but its density is unavailable. Point-estimate quality is insufficient for scientific inversion: a method can reconstruct well while putting the wrong mass on alternatives. Standard likelihood-guided diffusion approximates a noisy-state likelihood score and can retain bias even with very accurate numerical integration.

### 2. What is the method?

**Basic random-walk cycle.** Sample a noisy auxiliary state `z` from the known noising distribution given current clean `x`. Sample `x'` from the corresponding clean-state conditional given `z`. Accept with probability `min(1, p(y | x') / p(y | x))`; otherwise retain `x`.

The two conditional draws form a prior-reversible proposal, which cancels the unknown prior density in Metropolis–Hastings. In the mirror-Gaussian setting, the construction recovers pCN rather than merely resembling it.

**Use the correct denoiser.** Matching the interpolant's time marginals is weaker than sampling the conditional clean state given a particular noisy state. The paper identifies the required diffusion coefficient within its SDE family. Ordinary deterministic DDIM/flow-ODE denoising does not inherit the conditional-sampling guarantee. Other specially learned conditional samplers can qualify, but their kernel error still matters.

**Condition the noising leg.** Replace ordinary noising with an evaluable observation-dependent kernel `q(z | x, y)`. Retain unconditional conditional-denoising from `z`. The correction then includes the reverse/forward `q` ratio and the ordinary noising-density ratio in addition to the likelihood ratio. Observation guidance is in the proposal; it is not silently substituted for the target distribution.

**Practical guidance.** A gradient-based update uses the clean-state observation residual, with Levenberg–Marquardt or an adjoint-derived direction. EKCN estimates the analogous update from an ensemble's state/observation covariances. Its current-particle coupling violates the independent proposal reversibility used by the exact construction. The paper explicitly labels this practical variant inexact.

### 3. What is the method motivation?

Place the observation-directed approximation where it can be accounted for: the proposal. This avoids an intractable prior-density evaluation and avoids approximating the likelihood score at noisy states. The prior provides on-manifold mutations; the likelihood supplies the accept/reject contract. The proposal can still be a poor explorer, so target correctness and useful finite-compute inference must be evaluated separately.

### 4. What data does it use?

A 4-by-4 checkerboard prior with a known observation process; Gaussian regression/mixture checks in the appendices; 100 FFHQ 256-by-256 test images for super-resolution, inpainting and phase retrieval; Navier–Stokes vorticity fields; a non-Gaussian Darcy permeability dataset; and SimJEB jet-engine bracket geometry for TRELLIS.2 fine-tuning. The 3D task targets beam-bracket mass 0.3 kg with likelihood noise scale 0.01 kg. These are controlled inverse problems, not a field-deployed uncertainty study.

### 5. How is it evaluated?

- Compare posterior samples against rejection-sampling references where feasible; use MMD rather than relying only on visual reconstruction.
- Swap SDE, ODE and learned one-step denoisers on the checkerboard problem to expose the conditional-kernel distinction.
- Evaluate PDE inversion with relative L2 error, continuous ranked probability score and spread–skill ratio. Ten held-out examples support the main PDE tables.
- Test acceptance-rate stability across 64-, 96- and 128-resolution Navier–Stokes models; each resolution uses a trained/fine-tuned prior.
- Compare 3D mass distributions and geometry-feature distances against a reference posterior, with 96 parallel chains and 250 likelihood evaluations for the MCMC comparison.
- Report wall-clock costs and the contrast between one long chain and many short chains. Equal likelihood budgets do not imply equal denoising or total-compute budgets.

### 6. What are the main results?

On the checkerboard, conditional-SDE denoising gives slightly better posterior discrepancy and effective sample size than the ODE replacement despite lower acceptance. The learned one-step map is much faster but less accurate. A higher acceptance rate alone is not evidence of better sampling.

For high-nonlinearity/low-noise Navier–Stokes inversion, DW-EKCN reports relative L2 0.193, CRPS 0.108 and spread–skill ratio 1.078, versus Blade's 0.320, 0.182 and 2.486. Basic DW-RWMH has CRPS 0.461 in that setting: an asymptotically correct construction can be practically poor. In the low-nonlinearity/low-noise setting, Blade beats DW-EKCN on reconstruction and CRPS.

On Darcy inversion, gradient-based DW-AdCN reports relative L2 0.766, CRPS 0.388 and spread–skill ratio 0.996, compared with DPS's 0.811, 0.415 and 0.925. DW-EKCN is less well calibrated there, with spread–skill ratio 0.723.

For 3D mass conditioning, DW-RWMH's reported mass-spread/noise ratio is 1.03 versus ESS-Flow's 3.22. Not every geometry metric wins: Inception-feature Fréchet distance is 14.50 for DW versus ESS-Flow's 13.46. A slightly negative unbiased MMD estimate is estimator noise, not a negative population discrepancy.

### 7. What is actually novel?

Not Metropolis–Hastings, pCN, SDEdit or the general idea of sampling with learned priors. The paper acknowledges concurrent SDEdit-MCMC proposals. Its more specific package is observation-conditioned noising with an explicit correction, the concrete pCN reduction, a stability analysis for approximate kernels and tests spanning nondifferentiable physical forward maps and a two-stage generator. The conditional-versus-marginal distinction is central to making that package coherent.

### 8. What are the strengths?

The target distribution, proposal and approximation points are distinguishable. The paper tests probabilistic quantities and includes idealized cases with reference posteriors. It reports that the practical derivative-free variant loses exactness, that the exact random walk can be slow, and that image inversion is not a universal win. Different forward models can use one prior without task-specific posterior retraining. Physical forward evaluation on clean states is an intelligible alternative to evaluating it on noisy diffusion states.

### 9. What are the weaknesses, limitations, or red flags?

- Exactness assumes the right conditional kernel. A learned/discretized denoiser does not automatically remain reversible for either the true data prior or an identifiable learned prior. The outer likelihood correction alone does not remove this bias.
- The stability theorem needs positive full-support densities, moment/growth bounds, conditional-covariance control and a rejection-rate condition outside a large ball. Uniformly small denoising error is demanding; these conditions are not certified for the benchmark networks.
- The practical EKCN ensemble introduces dependence. A split-ensemble modification intended to restore exactness did not improve the reported results. Better performance is not a proof that its bias is harmless.
- Small accepted moves and nearly zero acceptance under sharp likelihoods can leave poor mode coverage. Many short chains help empirically but do not certify convergence.
- Main PDE tables cover ten examples. Spread–skill ratio near one and pointwise CRPS do not establish joint spatial calibration, tail coverage or correctness under prior/likelihood misspecification.
- Tuning protocols differ: some expensive baselines use a surrogate for validation tuning, and Waltz is hand-tuned. Include tuning and forward/denoising costs in an adoption comparison.
- Resolution tests involve separately fine-tuned priors. Stable acceptance is not unchanged mixing or proof of mesh-independent practical inference.
- The 3D constraint is mass. It does not establish stiffness, manufacturability, contact validity or multi-constraint design reliability. Feature distances only probe selected aspects of geometry.

### 10. What challenges or open problems remain?

Certify or diagnose conditional-kernel error without evaluating the prior density; get useful mixing under informative likelihoods; reduce ensemble bias without losing exploration; and characterize sensitivity to forward-model and prior mismatch. A prior can exclude the real explanation regardless of how carefully the sampler targets the resulting posterior. Reliable diagnostics for multimodal high-dimensional posteriors remain more important than attractive individual samples.

### 11. What future work naturally follows?

Compare exact conditional samplers, approximate stochastic denoisers and ODE replacements using reference posteriors, multiple seeds and matched total compute. Compare basic, observation-guided, coupled-ensemble and split-ensemble proposals separately. Freeze tuning before held-out forward models; measure mode occupancy, effective sample size, multivariate calibration and coverage in addition to CRPS. Add sharper/misspecified likelihoods and multi-constraint geometry tasks. Count prior training, any map distillation, validation tuning, forward evaluations and denoising calls separately.

### 12. Why does this matter for cabbageland?

World models, flow policies and generative scientific models often get reused as proposals or uncertainty engines. Reuse is justified only if the consuming algorithm's conditional contract is met; correct marginal samples do not supply that contract. This paper offers a concrete way to structure the interface and a useful warning that the best practical variant can sit outside the cleanest theorem. Preserve that distinction in architecture choices and related-work claims.

### 13. What ideas are steal-worthy?

1. Keep a contract ledger: target, proposal, denoising conditional, approximation source and convergence diagnostic.
2. Put a heuristic into an evaluable proposal rather than silently changing the target; apply the corresponding correction when its assumptions hold.
3. Test a marginally valid generator and a conditionally valid sampler as different components.
4. Use a small problem with an accessible reference posterior before trusting uncertainty on a visually impressive task.
5. Report acceptance, effective sample size, mode coverage and wall-clock separately; none substitutes for the others.
6. Separate ideal, approximate-kernel and interacting-ensemble variants in both tables and claims.
7. Test the physically meaningful constraint directly while retaining geometry/diversity metrics; a good scalar constraint match is not full design validity.

### 14. Final decision

Preserve as a highly relevant generative-inference and uncertainty-interface note. First reproduce a controlled posterior test, then establish conditional-denoiser fidelity and finite-budget exploration for the actual checkpoint/likelihood. Do not adopt it as a generic “exact in three calls” wrapper, and do not transfer the basic random walk's theorem to the practical coupled ensemble.
