# Resolving Rotational Ambiguity in JEPA World Models with Anisotropic Predictors

## Basic info

* Title: Resolving Rotational Ambiguity in JEPA World Models with Anisotropic Predictors
* Authors: Carmen Wang; Xin Gao
* Year: 2026
* Venue / source: arXiv preprint, 2612.24874v1; submitted December 15, announced December 16
* Link: https://arxiv.org/abs/2612.24874
* Date surfaced: 2026-12-16
* Why selected in one sentence: A diagonal closed-form predictor separates predictive information from coordinate readability, with explicit conditions under which temporal structure does and does not identify factors.

## Quick verdict

* Highly relevant

Preserve the subspace–basis decomposition and its controls. This is a useful mechanism paper, not proof that arbitrary JEPA features become causal or that diagonal dynamics can replace a general world model. The frozen-feature solver coincides with classical AMUSE; the more interesting contribution connects that spectral criterion to learned predictive representations and the regularizer needed to exclude spurious slow features.

**Access:** Full primary PDF. Read the main text, selected derivations in B.7–B.8, training/probe protocols and selected pair-law, stride, planning and cost controls. Not a complete proof audit, implementation reproduction or inspection of every supplementary experiment.

## One-paragraph overview

A representation can preserve every useful variable while spreading each across many coordinates. Dense latent prediction and isotropic anti-collapse losses do not distinguish such rotations. AP-JEPA instead predicts each coordinate from itself with a fitted scalar coefficient. Under whitened reversible dynamics, its loss separates into the best dense linear prediction error and cross-coordinate lag-covariance energy: select useful information, then arrange it into temporally distinct axes. This still leaves a nonlinear trap: a harmonic of a slow factor may be easier to predict than a genuine fast factor. PairSIGReg constrains consecutive embeddings to a joint Gaussian, ruling out that substitution under strong population assumptions. Experiments test training from scratch, a whitening-plus-spectral transform of frozen features, and auxiliary losses inside an unchanged action-conditioned world-model architecture. Coordinate readability improves convincingly in controlled settings; natural, coupled, non-reversible dynamics remain the important gap.

## Model definition

### Inputs

For the core encoder, two observations x and x′ of the same process at a chosen temporal gap. Pixel experiments use 64×64 images; OU-Spiral uses a two-dimensional nonlinear observation of two latent Gaussian factors. Three static-image families use constructed transitions that step selected factors and hold or redraw scene variables.

Frozen-backbone experiments use released I-JEPA/V-JEPA features and separately constructed MPI3D walk pairs. In the planning branch, LeWM retains its observation/action-conditioned prediction stack and receives a start observation and goal image for planning; AP penalties are applied to embedding pairs at a fixed gap.

### Outputs

The learned encoder produces y=f(x) and y′=f(x′), normally 32-dimensional in pixel experiments and two-dimensional for OU-Spiral. The AP predictor emits diag(r)y, one scalar regression per coordinate. A post-hoc mode emits a full-dimensional invertible reparameterization of a frozen feature vector. LeWM's original action-conditioned predictor still emits future embeddings used by its planner.

There is no language decoder, symbolic state machine, explicit object memory or intrinsically labelled “shoulder” neuron. Semantic coordinate matching and readout calibration are separate evaluation operations.

### Training objective (loss)

For a diagonal predictor P=diag(r₁,…,r_d), minimize expected squared latent prediction error plus anti-collapse regularization:

`L_AP = min_diagonal P E[||y′ − Py||²]`, with `r_j = E[y_j y′_j] / E[y_j²]`.

Minibatch moments give the coefficients directly. By the envelope argument, differentiating through their optimum agrees with holding that optimum fixed when differentiating the minimized loss. Prediction alone still admits collapse.

For zero-mean, identity-covariance embeddings and reversible pair dynamics, let K=E[yy′ᵀ], which is symmetric. Then:

`L_AP = (d − ||K||_F²) + sum_(j≠l) K_jl² = L_dense + cross-talk`.

An orthogonal rotation changes cross-talk without changing the selected span or the best dense-predictor loss. This is an exact population identity under the stated conditions, not a blanket finite-batch guarantee.

PairSIGReg adds mean/covariance constraints for each time slice and a sliced characteristic-function match for the stacked pair [y;y′] against a Gaussian **with fitted covariance**. It does not force the two times to be independent or prescribe their temporal correlations. Ordinary SIGReg matches marginal Gaussianity only.

In LeWM, keep its native prediction/SIGReg objective and add weighted AP prediction and joint-Gaussian terms. Do not substitute the diagonal predictor for the expressive action-conditioned dynamics.

### Architecture / parameterization

Pixel studies share an approximately 1.1M-parameter CNN encoder; OU-Spiral uses a 2→128→128→2 GELU MLP. AP itself adds no learned predictor parameters; its moment calculation costs O(batch×dimension). Pixel runs use AdamW, batch 256 and 100 epochs with shared encoders/pairs across methods. Frozen features come from I-JEPA ViT-H/14 and V-JEPA ViT-L/16. The world-model experiment retains LeWM's transformer predictor and cross-entropy-method planner.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Distinguish **containing** physical information from exposing it in individually readable coordinates. A full linear probe can undo a rotation using labels, hiding how entangled the native basis is. The secondary problem is selecting the actual factor subspace instead of convenient nonlinear functions of slow variables.

### 2. What is the method?

Fit one regression coefficient per coordinate rather than permitting arbitrary cross-coordinate prediction. Mixing factors with different temporal correlations now incurs cross-talk. Add PairSIGReg when training to constrain the admissible feature family, not just its variance.

For frozen features e, estimate their mean/covariance, whiten, and diagonalize the symmetrized whitened lag covariance. The resulting eigenbasis minimizes the AP criterion over whitening linear maps. It can rearrange linearly available information but cannot manufacture a missing variable. This is the AMUSE/linear-slow-feature spectral step under a predictive-loss derivation.

For planning, train with the auxiliary terms; a frozen rotation alone cannot improve a Euclidean embedding-distance planner because that distance is rotation invariant.

### 3. What is the method motivation?

Dense predictors can absorb a rotation through conjugation, while isotropic regularizers are unchanged by it. Unequal temporal correlations provide an asymmetry already present in the data. A shared scalar predictor remains rotation invariant; merely reducing parameter count is not the explanation.

The nonlinear counterexample matters: with correlations .9 and .5, the squared slow factor has correlation .81 and can replace the fast factor. Whitening admits it. Marginal Gaussianity excludes the bare square but can admit Gaussian-preserving nonlinear deformations. Basis selection and feature-family selection are different jobs.

### 4. What data does it use?

Six benchmark families: OU-Spiral, DeepMind Control Reacher-hard and Cartpole, MPI3D, Falcor3D and Isaac3D. MPI3D's photographed/toy/realistic variants are averaged as one family, not counted as independent sources. Ground-truth factors support scoring and constructed-pair design; they are not direct encoder regression targets.

Reacher uses 850 training episodes, 32 development episodes and separately generated tests; its default frame gap is 56, versus 16 for Cartpole. Static-image splits hold out scene/lighting/categorical groups. The frozen transform uses 8,784 walk pairs from 366 training scenes and is evaluated on 102 sealed test scenes. Pair construction deliberately gives the two arm axes different motion laws and redraws the scene with probability .5.

### 5. How is it evaluated?

MCC matches individual coordinates to factors via Hungarian assignment on absolute correlations. Full R² uses all coordinates in a ridge probe; single-coordinate R² tests one matched coordinate. Angles are represented through cosine/sine columns, averaged back to one physical factor. Coordinate matching uses labels even when the transform itself is fitted without them.

Compare identity, scalar, dense, diagonal and block-diagonal predictors; SIGReg versus PairSIGReg; whitening-only versus temporal rotation; timescale and frame-gap changes; and downstream LeWM goal-image planning. Main representation tables report five seeds. Planning uses fifty official evaluation episodes, two training seeds for Reacher/Two-Room and three for Cube; selected expanded evaluations also appear in the appendix.

### 6. What are the main results?

- Reacher-hard: dense+SIGReg MCC .562, full R² .959; AP+PairSIGReg MCC .947, full R² .957. With PairSIGReg held fixed, dense MCC is .555. The gain is predominantly coordinate arrangement, not extra linear information.
- Frozen I-JEPA on MPI3D: single-coordinate R² .084→.826, MCC .283→.909, full R² .915→.913. Whitening alone reaches MCC .383. Frozen V-JEPA shows the same pattern: MCC .323→.893 and single-coordinate R² .107→.798.
- LeWM: Two-Room success 85%→100%, Cube 72.7%→78.0%; Reacher's 82%→86% is within noise. Cube full R² falls .973→.927 despite improved success.
- When a long frame gap destroys predictability, AP can become worse than dense controls. Small representation eigengaps also damage frozen-feature recovery.
- Timed Reacher epochs: LeJEPA control 2.89 s, AP+SIGReg 3.07 s, AP+PairSIGReg 3.76 s. No extra learned predictor weights does not mean no training overhead.

All numbers are author-reported and unreplicated here.

### 7. What is actually novel?

The useful package is the predictive-loss decomposition, the distinction between basis and subspace identification, the regularizer hierarchy against nonlinear harmonics, and a compatible auxiliary objective for learned world models. A fixed diagonal restriction is not independently new disentanglement magic, and whitening/lag eigendecomposition predates this paper.

The exact factor-recovery result assumes independent stationary Gaussian AR(1)-style factors, injective observations, information-preserving encoders, exact joint-Gaussian constraints and distinct correlations. Under those conditions, recovery is up to signed permutation; tied correlations leave a freely rotating block. Approximate recovery additionally depends on linear-readout deficit and separation from **all** competing representation directions, not just the other named factors.

### 8. What are the strengths?

A minimal intervention with an algebraically testable mechanism. Scalar and block-diagonal controls probe the invariance group, not merely network size. The harmonic counterexample prevents conflating anti-collapse with factor recovery. Pair-law and frame-gap failures connect the strongest empirical result to its operating assumptions. Reporting full versus coordinate readout makes apparent interpretability gains inspectable.

### 9. What are the weaknesses, limitations, or red flags?

The theory's independent Gaussian reversible process is far from general action-conditioned dynamics. Static-image transitions are designed using factor structure; the spectacular frozen-backbone result is not spontaneous recovery from arbitrary Internet video. Correlation-aligned axes are not automatically causal, compositional or semantically unique.

Internal regularizer weights are selected on development settings, while external baselines retain published loss weights. The “LeJEPA” comparator is its alignment/SIGReg core without a projection head, not an exhaustive tuning of the complete reference pipeline. Frozen-coordinate alignment preserves the population linear span, but fitted regularized probes and action-recognition accuracy can move; reported top-1 changes include drops up to 1.9 points. Small planning-seed counts and Cube's readout loss limit any claim of uniformly preserved information or general control improvement.

### 10. What challenges or open problems remain?

Natural dynamics can couple factors, reverse poorly, change speed or hide velocities. Nearly tied timescales leave the basis unstable. Overcomplete features add nuisance eigenvalues and harmonics; the relevant margin is in the learned representation's lag spectrum. A finite-batch regularizer does not satisfy a population distributional constraint exactly. The exact guarantee assumes information preservation rather than ensuring a real bottleneck achieves it.

### 11. What future work naturally follows?

Use natural videos and action-conditioned, non-reversible transitions; sweep temporal gaps without selecting away failure cases. Test multiple lags and block/subspace recovery when scalar axes are not identifiable. Match baseline tuning and compute, then evaluate out-of-distribution dynamics, longer planning horizons and coordinate-specific interventions. Determine whether PairSIGReg helps beyond controlled Gaussian-like factors without discarding task-relevant fast information.

### 12. Why does this matter for cabbageland?

It supplies a concrete test before calling a world-model representation legible: is the variable absent, present but rotated, or confounded with a slow nonlinear surrogate? These cases need different fixes. Explicit coordinates can lower readout/calibration cost, but only if the learned subspace and temporal evidence support them. This is representation structure, not an object-centric state inventory or a neurosymbolic memory system.

### 13. What ideas are steal-worthy?

- Report full-probe information and coordinate readability together; never substitute one for the other.
- Start with a frozen AMUSE/slow-feature baseline before redesigning an encoder.
- Use scalar/dense/block-diagonal controls to vary allowed mixing while keeping other components fixed.
- Include the slow-harmonic counterexample and inspect worst-factor readout, not only average prediction loss.
- Sweep pair construction, temporal gap and representation eigengap. Failure at the predicted boundary is evidence about the mechanism.
- Add auxiliary representation constraints to an expressive world model before forcing its action dynamics into an unjustified diagonal form.

### 14. Final decision

Preserve as a mechanism and experiment-design reference. Prioritize a small matched-encoder reproduction with full/MCC/worst-factor readouts, whitening-only and AMUSE controls, and deliberately small eigengaps. Do not promote it to a general causal-disentanglement or robotics result until the natural-dynamics and intervention gaps are closed.
