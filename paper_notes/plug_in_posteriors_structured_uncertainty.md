# Plug-in Posteriors: From Point Estimates to Structured and Interpretable Uncertainty

## Basic info

* Title: Plug-in Posteriors: From Point Estimates to Structured and Interpretable Uncertainty
* Authors: Teo Deveney, Ivor Simpson, Neill Campbell
* Year: 2026
* Venue / source: arXiv preprint, 2612.39430v1
* Link: https://arxiv.org/abs/2612.39430
* Date surfaced: 2026-12-24
* Why selected in one sentence: It separates reconstruction, learned spatial error geometry and analytic observation conditioning, with a matched-variance ablation that tests whether correlations actually matter.

## Quick verdict

Highly relevant

Preserve the uncertainty interface and the evaluation, not the implication of a universal Bayesian wrapper. A learned sparse precision makes coherent reconstruction errors explicit and leaves measurement conditioning legible. The evidence is broad across reconstruction methods but narrow in data domains, sensing assumptions and test-set size; exact conditioning of a surrogate does not certify the true posterior.

## One-paragraph overview

Start with a reconstruction from any compatible inverse-problem solver. Noise a copy of that image and ask a separately trained network for a local covariance, represented through a sparse Cholesky factor of precision. Center the local Gaussian on the original reconstruction, not on the denoiser's output, and condition it on the actual measurements. This produces a corrected mean and an operator-defined correlated Gaussian that supports sampling and covariance queries. Several baseline samples give a mixture of these components. Training learns local image geometry from clean data using residual flow-velocity likelihood; the measurement operator is introduced at inference. The important output is not merely a variance heat map but the possible spatial size, location and amplitude of correlated errors.

## Model definition

### Inputs

Training uses clean images from one domain, independent Gaussian noise and a randomly sampled flow time. A velocity network sees the interpolated image and time; a second covariance network sees the same inputs and is trained around the frozen velocity prediction.

Inference takes a baseline reconstruction `x_hat`, a noised copy at locality level `tau`, measurements `y`, a known linear forward operator `A` and its adjoint, and Gaussian observation-noise scale `sigma_y`. The standard experiments use one component and `tau = 0.5`. A stochastic baseline can supply multiple reconstructions; a deterministic baseline can instead receive different auxiliary noise draws.

### Outputs

The covariance network predicts a sparse Cholesky factor `L` defining prior precision `P = L L^T`. For one component:

- Posterior precision: `Q = P + A^T A / sigma_y^2`.
- Posterior mean: solve `Q mu = P x_hat + A^T y / sigma_y^2`.
- Posterior covariance: the implicit operator `Q^-1`, not a cheaply materialized dense matrix.
- Samples and covariance columns: additional linear solves with appropriate random or basis-vector right-hand sides.

For multiple components, return an equal-weight Gaussian mixture; its covariance includes both within-component uncertainty and disagreement between component means. A mixture is not itself a single Gaussian.

### Training objective (loss)

First fit the velocity network by conditional flow matching: mean squared error between predicted velocity and the interpolation target. Experiments use `x_t = (1-t) x_0 + t x_1`, with Gaussian `x_1`, so target velocity is `x_1 - x_0`.

Then freeze this network and minimize the negative log-likelihood of target velocities under a Gaussian whose mean is the frozen prediction and whose covariance is predicted by the second network. The paper calls this conditional flow likelihood, or CFL. It includes a precision-weighted residual term and a log-determinant term, rather than treating residual size as an unnormalized confidence score. A known schedule-dependent scale converts velocity covariance to clean-image denoising covariance. With the experimental linear schedule, that scale is `t^2`.

This is maximum-likelihood learning of a restricted local Gaussian approximation. It is not supervised directly on the error of each downstream reconstruction method, and a biased frozen velocity mean can affect the learned residual covariance.

### Architecture / parameterization

The velocity and covariance predictors are U-Nets, trained separately for CelebA, AFHQ-cat and FastMRI. A Gaussian Markov random field uses a local 5-by-5 sparse-factor parameterization and cross-channel terms. Positive diagonal factor entries ensure positive-definite precision. Sparse local conditional structure can induce dense, longer-range marginal covariance; it does not mean that uncertainty stops after two pixels.

Conditioning uses matrix-vector products and diagonally preconditioned conjugate gradients, not a learned posterior decoder or a stored full inverse. Appendix E uses a solver residual tolerance below `1e-6`. Sparse precision and linear observations are what make this interface computationally workable.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Deterministic reconstructions provide no usable uncertainty, while a small sample ensemble often has too little spread. Independent pixel variances miss the difference between scattered noise and an uncertain but coherent anatomical edge or image feature. Posterior samplers can also violate measurement consistency. The target is structured uncertainty that remains compatible with the known sensing model and can be attached to an existing estimator.

### 2. What is the method?

1. Produce one or more baseline reconstructions.
2. Estimate local covariance from noised versions of those reconstructions, using the covariance network learned on clean-domain images.
3. Center a Gaussian on each baseline reconstruction.
4. Analytically condition each Gaussian on the measurements.
5. Solve for corrected means, draw correlated errors, or query covariance directions; average components where multiple reconstructions are available.

For sampling, draw `b = L z_1 + A^T z_2 / sigma_y` from independent standard Gaussians and solve `Q xi = b`; then `mu + xi` has the component's covariance, up to numerical solver error. This avoids computing a dense covariance square root.

### 3. What is the method motivation?

A useful local approximation need not model the whole image distribution. A reasonably plausible reconstruction supplies the neighborhood; the learned prior supplies local variability; the observation likelihood restricts that variability. A second-order denoising identity links conditional covariance to a shifted Hessian of noised log-density, motivating the target geometry without requiring explicit Jacobians at inference.

The identity concerns the ideal denoising distribution. It does not establish that a finite U-Net covariance, recentered on an arbitrary reconstruction, equals its true conditional error law.

### 4. What data does it use?

- **CelebA:** faces at 128-by-128; official train/validation/test partition, with 100 test images evaluated.
- **AFHQ-cat:** 256-by-256 RGB; 5,153/32/399 training/validation/test images, with 50 test images evaluated.
- **FastMRI:** complex knee slices represented as two real channels at 128-by-128; 9,044/200/100 slices in the reported splits, with 100 test slices evaluated.

Each domain has its own learned prior. Test problems are synthetic measurement operators and noise on held-out images, not prospective scanner acquisition or clinical endpoint validation. The inspected protocol specifies slice counts; it does not establish a patient-level generalization claim here.

### 5. How is it evaluated?

Four natural-image problems—deblurring, random inpainting, box inpainting and 4-times super-resolution—and three MRI k-space patterns give eleven dataset/problem combinations. Eight baselines include zero-shot flow solvers, an inverse-problem foundation model with and without fine-tuning, a supervised U-Net, an ensemble and a supervised conditional flow sampler: 88 settings total.

Images share the same observations across compared methods. Main experiments fix `sigma_y = 0.01`, `tau = 0.5` and one mixture component. Metrics include PSNR, SSIM, LPIPS, CRPS, posterior coverage, standardized errors, likelihood and spatial autocorrelation. An IID prior with matched pixelwise variances tests the added value of correlations. Separate experiments vary sample/component count and sensing coarseness.

This is broader baseline coverage than the number of independent domains. The 88 cells are not 88 independent replications.

### 6. What are the main results?

Author-reported, not reproduced:

- One-component mean matches or improves PSNR in **72/88** settings and LPIPS in **86/88**. Worst reported PSNR decrease is **0.28 dB**; strongest deterministic natural-image baselines change little.
- FastMRI Cartesian E2E improves **39.64 to 41.97 dB**; its LPIPS changes **0.040 to 0.014**. The strongest fine-tuned baseline gains much less in PSNR, **41.50 to 41.67 dB**.
- Compared with an IID prior of matched variances, the correlated posterior improves accuracy in **79/88** settings and assigns higher ground-truth likelihood in **all 88**. This is the central structural control.
- For several strong FastMRI estimators, two-standard-deviation coverage lies around **0.942–0.964**, near the Gaussian nominal **0.954**. Natural-image coverage still shows non-Gaussian residual mismatch.
- More components improve distributional scores but smooth the mean: with stochastic baselines, LPIPS worsens in **40/44** five-component comparisons against one component.
- Mean added posterior-mean computation is approximately **0.20 seconds** on CelebA, **0.23** on AFHQ-cat and **0.06** on FastMRI, on an RTX 4090. These include covariance-network evaluation but exclude generating the baseline reconstruction.

The main text says timing is below 0.3 seconds in all cases; Table 6 contradicts that blanket statement, with box-inpainting entries reaching **0.433 seconds**. Do not repeat it as a universal latency guarantee.

### 7. What is actually novel?

Gaussian conditioning, Gaussian Markov random fields, flow matching and the second-order denoising identity are established ingredients. The contribution is their combination into a baseline-centered uncertainty interface: learn local covariance in velocity space, preserve tractable precision structure, and introduce the measurement constraint at inference without retraining for each operator.

The strongest novelty evidence is that matched-variance decorrelation loses accuracy and likelihood. “Any reconstruction method” should remain scoped to plausible estimates in the trained domain with compatible linear-Gaussian sensing.

### 8. What are the strengths?

- Modules have identifiable jobs and can be tested separately.
- The covariance can describe coherent error structure rather than only pixelwise scale.
- A known operator determines measured and weakly constrained directions explicitly.
- Matched-variance and spatial-correlation tests address the claimed mechanism.
- Strong deterministic baselines, several sampler families and supervised alternatives prevent a sampler-only comparison.
- No dense matrix inversion or backpropagation through a reconstruction trajectory is needed at inference.

This earns the label **structured uncertainty** more clearly than a colored variance map alone. It is not an action-conditioned world model or a memory/planning method.

### 9. What are the weaknesses, limitations, or red flags?

- **Surrogate versus original posterior:** conditioning is exact only after fixing the learned reconstruction-dependent Gaussian prior. Data-dependent centering and local approximation do not provide an exact-posterior or finite-sample calibration theorem.
- **Domain dependence:** two trained networks per domain are real training cost; the plug-in stage is lightweight, not training-free.
- **Sensing assumptions:** known linear `A` and Gaussian noise. Unknown forward physics, nonlinear measurements and misspecified noise remain outside the demonstrated guarantee.
- **Baseline locality:** an off-manifold reconstruction can fall outside learned covariance geometry. The unadapted MRI foundation-model artifacts improve little.
- **Missing regions:** large holes far from observed pixels leave limited room for correlation-mediated correction. Gaussian local variation cannot conjure arbitrary missing semantic modes.
- **Comparison tuning:** the up-to-100-sample comparison chooses `tau` by method and sample count for best CRPS. Keep this distinct from fixed-configuration main results; it is not an entirely untuned few-versus-many-samples claim.
- **Calibration and realism:** better mean accuracy, marginal CRPS and selected autocorrelations do not prove joint calibration, anatomical truth or clinical usefulness.
- **Cost accounting:** one linear solve yields one mean/sample/query, not an explicit complete covariance matrix. High-resolution covariance maps, many mixture components and difficult operators can add substantial work.

### 10. What challenges or open problems remain?

Determine when the baseline is too far from the training manifold; select locality without test-outcome tuning; represent multimodal semantic uncertainty; and assess distribution shift and sensing-model error. Joint feature-level coverage is particularly important: a clinically consequential coherent structure is not adequately evaluated by average pixel intervals.

### 11. What future work naturally follows?

Use measured scanner noise and subject/site-held-out evaluation; test calibrated feature or region functionals; compare low-rank-plus-sparse and multiscale precision models; and expose solver error and conditioning cost as image resolution grows. A clean study would separately vary baseline bias, covariance quality and operator misspecification rather than changing them together.

### 12. Why does this matter for cabbageland?

It is an example of explicit structure doing measurable work at an interface. A generator or reconstructor proposes a state; a separate model describes local uncertainty; the observation model constrains it. That division is reusable in scientific imaging and state estimation, though transfer beyond linear imaging remains an architectural hypothesis, not this paper's result.

### 13. What ideas are steal-worthy?

- Compare **identical marginal variances with and without correlations** before claiming structured uncertainty helps.
- Query error directions or region functionals, not only a standard-deviation image.
- Separate the expensive estimator from a lightweight, operator-aware correction interface.
- Use sparse precision when local conditional structure is plausible; distinguish sparsity of precision from sparsity of covariance.
- Track mean fidelity, proper probabilistic scores, perceptual quality and spatial calibration separately; mixtures can improve one and harm another.
- Treat distance from the learned local geometry as a failure-monitoring problem, not something analytic conditioning automatically repairs.

### 14. Final decision

**Preserve as highly relevant.** Best next experiment: choose one imaging task with a trusted linear forward model and compare the original reconstruction, matched-variance IID conditioning and correlated conditioning on held-out subjects. Predeclare locality and evaluate coherent region/edge errors alongside marginal coverage. Do not deploy it as a generic hallucination detector or assume a closed-form surrogate makes uncertainty correct.

## Source and access notes

Based on the accessible [primary PDF](https://arxiv.org/pdf/2612.39430): full main text, selected second-order geometry discussion, covariance parameterization, analytic-inference and experimental-protocol appendices, and the runtime table. Proofs, every appendix result and implementation were not audited; no experiments were reproduced. The paper describes anonymized code and example weights, but an independently verified public code download was not established in this read. No abstract-only fallback was needed. No listening audio was generated or required.
