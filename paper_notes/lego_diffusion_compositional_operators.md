# Lego-Diffusion: Compositional Structure-Preserving Generative Operators for Multiphysics PDEs from Sparse Observations

## Basic info

* Title: Lego-Diffusion: Compositional Structure-Preserving Generative Operators for Multiphysics PDEs from Sparse Observations
* Authors: Bongseok Kim, Jiahao Zhang, Yueqi Wang, Guang Lin
* Year: 2026
* Venue / source: arXiv preprint, submitted December 2, 2026
* Link: https://arxiv.org/abs/2612.04622
* Date surfaced: 2026-12-04
* Why selected in one sentence: Generate uncertain physical operator blocks behind algebraically enforced interfaces, then compose and integrate them instead of generating an entire solution afresh.

## Quick verdict

* Highly relevant

The structure does real work: the decoder enforces dissipative or conservative matrix classes, and the shared Galerkin state space makes block addition meaningful. The strongest contribution is a reusable inference interface for partly observed physics, not discovery of governing laws. Preserve the decomposition, but do not promote reduced-space numerical evidence, a protocol-specific baseline gap or conformal rank coverage into a general-purpose world-model guarantee.

## One-paragraph overview

Lego-Diffusion takes sparse noisy measurements of physical coefficient fields and samples the corresponding reduced PDE operators. A separate conditional diffusion model learns each mechanism's block from exactly assembled operator targets, without needing solution trajectories for generator training. Its decoder builds dissipative blocks from Cholesky factors and conservative blocks from antisymmetrized matrices. Known and generated blocks are added in one supplied trial space, and an ordinary numerical solver propagates each assembled sample from an initial condition. This moves uncertainty into a reusable dynamics object rather than a different generated answer for each time. Across synthetic periodic PDE tasks, the authors report lower reduced-space errors than their DiffusionPDE implementation and narrower calibrated bands. Important qualifications: the PDE decomposition and solver are supplied, nonlinear terms can remain exact, some blocks are known, and optional calibration still requires held-out solution data.

**Reading basis:** Primary [PDF](https://arxiv.org/pdf/2612.04622), main Sections 2-5 and principal result tables; Appendix A energy/perturbation arguments and Appendix B data, baseline and basis-transfer details. This is a full-text-based note with selective appendix inspection, not an independent proof check, implementation audit or reproduction. Figure text/captions were inspected where used; no exhaustive visual audit was performed. Code is stated to be available upon request in Appendix B.1; a public release was not verified. [Daily context](../daily_papers/2026-12-04.md).

## Model definition

### Inputs

For block j, conditioning is `c_j=(y_j,m_j)`: noisy coefficient values on observed grid sites, plus a binary sensor mask. Vector-valued fields are observed componentwise. The denoiser also receives a noisy standardized vector of structural block coordinates and the diffusion noise level sigma. This diffusion noise is distinct from physical observation noise and physical rollout time.

At downstream simulation time, additional supplied inputs include the common trial basis and mass matrix M, known operator blocks, nonlinear terms, an initial reduced state, forcing, mechanism weights and a numerical integration schedule. These are not all learned by the diffusion model.

### Outputs

The conditional EDM denoises operator coordinates. After sampling and undoing standardization, a deterministic decoder produces:

- **Dissipation:** `A_j=L_j L_j^T`, where L is triangular with exponential diagonal entries. This assumes a trial space in which the intended block is positive definite; diffusion experiments omit the constant mode.
- **Conservation:** `A_j=K_j-K_j^T`, with K strictly triangular.
- **Unstructured drift:** unconstrained nonzero matrix entries.
- **Forcing:** a reduced load encoded as `M^-1 F`.

Each sample is an operator/load, not an action or full solution trajectory. The solver evolves `M a_dot + sum_j gamma_j A_j a + N_r(a)=F`; spatial reconstruction gives `u_r=sum_i a_i phi_i`. Independent samples yield a solution ensemble, its mean and optional predictive intervals.

### Training objective (loss)

Equation 7 is conditional EDM denoising regression: expected sigma-weighted squared error between the denoised coordinate vector and clean structural coordinates. Equation 19 adds a relative decoded-block Frobenius error because a small coordinate error need not stay small through the nonlinear Cholesky decoder:

`L_total = L_cEDM + lambda_task * E[omega(sigma) * ||G(denoised coordinates)-A_true||_F^2 / ||A_true||_F^2]`.

The decoded comparison uses unstandardized coordinates. The weight emphasizes lower diffusion noise. Appendix B.1 uses `lambda_task=50`, AdamW at learning rate 0.0002 and EMA weights; validation selects checkpoints by generated-block error. Exact target blocks are assembled from synthetic coefficient fields and a known discretization. No PDE-solution trajectories enter this generator loss, but this is not unsupervised discovery of operators from raw observations.

### Architecture / parameterization

One conditional matrix U-Net EDM per unknown block, approximately 4.3 million parameters each. Inputs/outputs use block-coordinate encodings rather than full video/image solution fields. Sampling uses 24 Heun steps; the Section 2 convention implies 47 denoiser evaluations per block sample, not one-step generation. Point predictions use eight solution samples, while reported uncertainty studies use 64. Linear systems reuse a factorization across rollout steps.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

How can one predict dynamics when physical coefficients are only sparsely observed, while reusing learned components across initial conditions, forcing and combinations of mechanisms? Direct solution generators can entangle the coefficients, dynamics and target time. They need not preserve dissipation/conservation, and a new PDE combination can require new trajectory data and training.

The paper addresses uncertainty about coefficients under a known PDE family and discretization. It does not infer arbitrary governing equations or physical component boundaries from unstructured observations.

### 2. What is the method?

1. Choose a Galerkin trial space and derive blocks for each physical mechanism.
2. Sample coefficient fields from specified priors, construct exact blocks and simulate sparse noisy measurements.
3. Train an observation-conditioned diffusion generator for each block's structural coordinates.
4. For a new instance, generate unknown blocks and combine them with known blocks in the same state space. Dissipative weights must be nonnegative to preserve the sign argument.
5. Integrate each assembled system using an appropriate conventional solver; aggregate the resulting trajectories.
6. Optionally conformalize solution bands with separate solution-bearing calibration instances.

The assembly rule is meaningful because all matrices act on the same reduced state with the same mass matrix. It is not arbitrary latent-vector addition.

For suitable unforced linear assemblies, the symmetric part of the operator is positive semidefinite. Backward Euler is contractive in the mass norm; for a purely skew operator, implicit midpoint preserves the associated quadratic energy. Backward Euler adds numerical damping, so it should not be used as evidence of exact conservation.

### 3. What is the method motivation?

Separate uncertain physical coefficients from evolving state. An operator can serve many initial conditions and output times; a generated endpoint cannot automatically do that. Constrain the decoder so that a bad sample is still in the intended algebraic class, then use standard analysis to expose what remains guaranteed.

This is a defensible form of compositionality: reusable, independently learned physical blocks have an explicit shared interface. The interface and decomposition are supplied, not discovered.

### 4. What data does it use?

Synthetic random coefficient/forcing fields on periodic domains: 64x64 grids in 2D and 32x32x32 in 3D. Each unknown field is observed at 5% of grid sites, with Gaussian noise at 5% of its spatial standard deviation: 205 sites in 2D and 1,638 in 3D.

Most generators use 20,000 training fields with 2,000 validation and 2,000 test fields; the forcing generator uses 100,000 training fields. Random fields include exponentiated smooth Fourier fields, divergence-free velocities from curls and forcing with decaying Fourier variance. Typical reduced dimensions are 80 in 2D and 124 in 3D; porous medium retains a constant mode and uses 81.

This is structured synthetic inference, not sparse real-world system identification. Independent block sampling represents a joint posterior only under the stated conditional-independence assumptions, met by the experimental field priors and observation model.

### 5. How is it evaluated?

Six 2D and three 3D problems span diffusion, advection, their composition, reaction, porous-medium dynamics and forced Navier-Stokes. Relative spatial L2 errors are averaged over 200 test instances. The reference uses exact coefficients in the **same reduced trial space with the same integrator**; this isolates operator inference error but removes discretization mismatch from the headline score.

DiffusionPDE is the main learned baseline. The authors' implementation uses separate solution-field models for output times in 2D and only the final time in 3D. It uses observation and initial-state guidance, not PDE-residual guidance. Timings sum the output-specific models. Thus this tests a particular solver-free baseline implementation against an operator-plus-solver system, not every possible neural PDE approach at matched compute/prior information.

Uncertainty evaluation measures whole-grid coverage at a fixed time and band width relative to the reference field RMS. This is simultaneous spatial coverage, not a guarantee over every future time or every distribution shift.

### 6. What are the main results?

- **2D block composition:** Advection-diffusion at t=0.5 reaches 2.71% relative error versus DiffusionPDE's 13.46%, without training a new generator for the combined equation. Reported inference for all output times is 0.58 versus 7.30 seconds per instance.
- **Reaction composition:** 2D ADR reaches 3.41% versus 18.58%; adding the reaction generator is new training, while existing blocks are reused.
- **3D:** Diffusion, advection-diffusion and ADR final-time errors are 3.49%, 3.48% and 7.24%, versus 9.47%, 22.82% and 32.97%. The advection block is exact in both methods; this is not three learned 3D mechanisms.
- **Nonlinear examples:** Porous-medium final-time error is 0.72% versus 1.60%; forced Navier-Stokes is 6.96% versus 75.90%. For the latter, the learned output is a forcing load; viscosity and state-dependent convection remain supplied. Navier-Stokes uses explicit RK4, not the linear energy-contractivity theorem's integrator.
- **UQ:** The 2D advection-diffusion 64-sample mean has 2.50% error. Raw whole-field coverage is 97.5%; calibrated coverage is 99.5%, with relative width 0.317 versus 5.865 for DiffusionPDE. In 3D ADR, widths are 0.837 versus 6.741.
- **Sparsity sensitivity:** Reducing sensors from 5% to 1% increases 2D advection-diffusion error from 2.71% to 16.04%. The observation problem remains hard; admissibility does not recover absent information.

All numbers are author-reported. No independent runs were performed.

### 7. What is actually novel?

The useful contribution is learning conditional distributions over separately reusable, structure-constrained Galerkin blocks, then composing and propagating those samples. This differs from learning a distribution over full coefficient/solution images for a particular target time.

Cholesky parameterization, antisymmetrization, Galerkin assembly, EDM denoising, stable integrators and conformal ranks are established ingredients. Novelty should be framed around their operator-inference interface and reuse protocol, not as invention of conservation, modular physics or uncertainty quantification.

### 8. What are the strengths?

- **Legible learned object:** A generated block has a concrete action on physical state.
- **Real modularity:** Same-space blocks can be combined without retraining a whole solution generator.
- **Decoder-level control:** Dissipative/skew structure holds regardless of the denoiser's accuracy, within the stated parameterization.
- **Inspectably limited theory:** For admissible unforced linear systems, the mass-norm rollout error is bounded by time times the sum of weighted mass-scaled block errors. The bound is not a vague claim about neural forecasting stability.
- **Uncertainty follows dynamics:** One operator sample persists through a rollout, rather than resampling unrelated fields at each endpoint.
- **Useful disclosure:** The text explicitly notes calibration data reuse, conditional independence and the linear scope of guarantees.

### 9. What are the weaknesses, limitations, or red flags?

**Supplied structure is substantial.** Basis, PDE terms, coefficient semantics and some dynamics are known. The model is a conditional inverse solver component, not an autonomous physics learner.

**Reduced-space target.** Low reported error excludes truncation/discretization error. High-frequency failures or new geometry can be invisible to this metric.

**Thin baseline set.** A coefficient estimator plus the same solver, deterministic block regression, operator-learning baselines and correlated joint block models would better isolate what diffusion buys. Output-specific DiffusionPDE training, different sampling schedules, epoch counts and absent residual guidance all matter to cost/accuracy claims. Wall-clock measurements were made on an RTX 4090 shared by runs and are described as order-of-magnitude estimates.

**Calibration headline is weak evidence by itself.** Some 64 validation instances were used for checkpoint selection. Pooling validation/test cases and repeatedly splitting 200/200 makes coverage at the largest calibration score about 200/201 by rank construction. The clean exchangeability/fixed-generator theorem is therefore not literally established by that empirical procedure. Narrower width and raw coverage are useful comparisons; 99.5% alone does not establish calibrated posterior fidelity or OOD reliability.

**Composition can lose dependence.** Independent per-block samples ignore cross-mechanism posterior correlation outside the supplied independent-prior setting.

**Admissibility is not physical correctness.** A matrix can dissipate energy while implementing the wrong transport, coefficients or spatial coupling. Nonlinear drift, forcing and time-varying effects are outside the simplest theorem.

**Basis transfer weakens the clean story.** Appendix B.3 maps reaction blocks into the porous-medium trial space through a supplied linear transfer. Positive definiteness is observed for 1,600 transferred samples but not proved to be preserved by that transfer.

**Reproduction friction.** Code is available upon request; no public implementation was verified. Tables do not establish across-training-seed robustness or confidence intervals for all headline errors.

### 10. What challenges or open problems remain?

Correlated coefficients, time-dependent blocks, changing topology/boundaries, adaptive bases and genuinely uncertain nonlinear terms. Low-dimensional matrices are tractable here; dense block generation/storage grows quadratically with reduced dimension. Distribution shift can preserve algebraic admissibility while destroying accuracy and conformal coverage.

There is also an identification question: sparse observations plus an assumed prior can yield plausible operators without uniquely determining the true one. A good posterior interface must expose this ambiguity rather than hide it behind a stable mean rollout.

### 11. What future work naturally follows?

Use a truly untouched calibration set after all checkpoint/hyperparameter selection, and test spatial coverage and width under changed sensor density, noise, coefficient correlation and field priors. Compare conditional diffusion against deterministic block regression and coefficient reconstruction with exactly the same numerical solver and compute accounting.

Then test a known withheld operator combination with intervention controls: change one mechanism weight, vary the initial state and move to later times without retraining. Report reduced-space error, full-resolution discretization error and energy-law residuals separately. A larger block benchmark with time-dependent coefficients would reveal whether the reuse advantage survives beyond fixed small Fourier spaces.

### 12. Why does this matter for cabbageland?

It offers a concrete design pattern for compositional world models: put uncertainty in a typed dynamics component, not an undifferentiated latent; define how components act on shared state; enforce local contracts; and audit which global properties survive composition and numerical execution.

For embodied transfer, this is adjacent inspiration rather than direct validation. The study does not reconstruct robots or perform real2sim2real experiments. The transferable claim is about model interfaces and uncertainty propagation, not hardware readiness.

### 13. What ideas are steal-worthy?

- **Typed generative outputs:** Decode into an admissible class instead of asking a soft loss to learn the class.
- **Shared-state component contracts:** Make a block's input/output semantics and units explicit before composing it with anything.
- **Persistent sampled dynamics:** Draw one uncertain world parameterization and keep it throughout a rollout; distinguish epistemic alternatives from fresh process noise.
- **Loss after decoding:** Supervise both latent coordinates and the actual object used downstream when a nonlinear parameterization distorts errors.
- **Three separate scorecards:** Admissibility, predictive accuracy and uncertainty calibration. Success on one cannot substitute for the others.
- **Cheap falsification first:** Compare generated-block dynamics with coefficient reconstruction plus the same solver before claiming diffusion is essential.

### 14. Final decision

**Preserve as highly relevant.** The algebraic interface earns the compositional/structure-preserving description in its stated regime. Borrow that architecture and its explicit scope; do not borrow the broadest interpretation of the benchmark gap or calibration headline. The most valuable follow-up is a matched-solver, correlated-coefficient experiment with untouched calibration and a full-resolution error check.
