# FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows

## Basic info

* Title: FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows
* Authors: Guy Levy, Dana Cohen-Bar, Dor Verbin, Or Patashnik, Daniel Cohen-Or
* Year: 2026
* Venue / source: arXiv preprint, submitted November 30, 2026; no peer-review status verified
* Link: https://arxiv.org/abs/2611.41893
* Date surfaced: 2026-12-01
* Why selected in one sentence: Learn a continuous scene-conditioned allocation density so Gaussian count becomes a controllable inference budget rather than a fixed architectural constraint.

## Quick verdict

* Highly relevant

Preserve the allocation mechanism, not a claim of free speed or recovered physics. Main experiments and matched component ablations support learned placement, but a biased gradient modification is decisive and the attribute network makes reconstruction slower than several cheaper baselines. Based on primary PDF full text: main method/results/limitations plus selected appendix estimator, geometry and runtime protocols; not a visual, code, or reproduction audit.

## One-paragraph overview

Feed-forward Gaussian reconstruction usually ties primitives to input pixels or a fixed query bank. FlowSplat instead predicts a continuous probability density over 3D positions, draws as many positions as the user budgets, and assigns each an opacity, shape and appearance using a point Transformer. An autoregressive normalizing flow supplies both sampling and exact density evaluation; a rendering-derived score-function estimator tells it where extra primitives would help. The expensive spline-conditioning network is evaluated on reusable grids, not independently for every primitive. The result is a practical separation between global allocation and local attributes, trained from target-view images while relying on strong pretrained visual/geometry features.

## Model definition

### Inputs

Sparse posed RGB context images, their camera parameters, and a chosen primitive budget N. A frozen VGGT extracts multiscale geometry features and predicted 3D points, aligned to the supplied camera frame. A frozen FLUX.2 VAE supplies appearance features for attribute prediction. Independent uniform samples in a contracted unit-cube domain seed the flow. The local network also receives projected RGB patches, viewing direction and neighboring primitive positions.

### Outputs

A scene-conditioned position density `p_theta(mu | C)` and N sampled Gaussian means. The attribute network predicts opacity, scale, rotation and degree-1 spherical-harmonic coefficients for each primitive. A rasterizer renders novel views. This is a renderable static scene, not a dynamics model or a distribution over mutually consistent alternative worlds.

### Training objective (loss)

Target-view reconstruction is `L = L1 + 0.5 * L_VGG_perceptual`. Attribute prediction receives ordinary differentiable-rasterization gradients. Allocation uses the EGS-derived score-function update, approximately `sum_i opacity_i * (dL/dopacity_i) * grad_theta log p_theta(mu_i | C)`.

In the actual recipe, replace the opacity derivative by `min(0, dL/dopacity_i)`: reward positions where more opacity helps without the corresponding negative-allocation signal. This is a biased estimator, not exact maximum likelihood or an unbiased rendering gradient. Twenty percent of training positions are sampled uniformly for defensive exploration. Primitive budgets are sampled log-uniformly from 32K to 262K during training.

### Architecture / parameterization

Five invertible autoregressive rational-quadratic spline blocks, with three coordinate tokens and rotated coordinate order across blocks. Each uses two Transformer layers, width 1024, attending to scene features. Prefix coordinates are quantized at resolutions 2, 4, 8, 16 and 32; interpolated features preserve continuous spline parameters while sharing expensive computation.

A 12-layer, width-256 point Transformer assigns attributes. It combines per-view feature attention with serialized local attention over 256-primitive windows using Morton/Hilbert orders, avoiding explicit k-nearest-neighbor construction. Invertibility gives exact change-of-variables density evaluation for the represented flow; it does not make inferred geometry exact.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Where should a limited Gaussian budget go? Pixel-aligned outputs overallocate to repeatedly observed surfaces and bind count to image resolution; learned queries make count architectural and can waste primitives. Rasterization gradients refine existing primitives but do not by themselves allocate new ones globally.

### 2. What is the method?

Condition an invertible continuous density on the scene, sample positions, infer local attributes and train against rendered images. Amortize flow conditioning on progressive prefix grids. At test time vary N without retraining; selected primitives can also be inverted to base coordinates and locally resampled for refinement.

### 3. What is the method motivation?

A distribution is a better allocation interface than a fixed list when the desired output budget is variable. Global density learning and local attribute prediction require different information and computational structures. Likelihood access enables a rendering-derived allocation update; a generic sampler alone would not provide that interface.

### 4. What data does it use?

DL3DV-10K, excluding evaluation scenes used by the referenced DepthSplat protocol. Training uses 256x448 images, 150K iterations and global batch 48. VGGT points/cameras are aligned and scene scale normalized. The claim is no direct target-geometry supervision for this reconstruction training, not absence of geometric priors or pretrained supervision.

### 5. How is it evaluated?

Novel-view PSNR, SSIM and LPIPS on DL3DV-Evaluation across 2/4/12 context views and interpolation-window splits. Main baselines use released checkpoints; ReSplat is its feed-forward initialization, not its refined output. Ablations use a smaller 30K-iteration setup, not the final main model.

Geometry is compared against meshes reconstructed from all scene frames using Gaussian Wrapping. Appendix evaluation uses 28,672 positions per method; larger baseline outputs are randomly subsampled, then both point sets voxelized. Runtime/peak memory are measured on one B200 with four context views, excluding rasterization.

### 6. What are the main results?

- Four-view interpolation: 66K FlowSplat primitives give 25.38 PSNR / 0.814 SSIM / 0.187 LPIPS. LocusGS with 262K gives 23.65 / 0.774 / 0.278. At 262K, FlowSplat reaches 26.31 / 0.840 / 0.157.
- Smaller-model placement ablation at 110K: learned flow reaches 24.87 dB, versus 23.27 for placement at VGGT points with a separately trained attribute network; affine rather than spline transforms yield 24.35.
- Removing gradient clamping drops that model to 21.11 dB. The reported SNR analysis attributes large variance reduction to clamping; this is a central practical ingredient, not a footnote.
- Quality keeps improving up to 2M primitives, beyond the 32K–262K training range. Variable-budget training is slightly worse at its fixed-budget comparison point but generalizes better to extreme counts.
- At 262K, FlowSplat generation is 105 ms with 11.0 GB peak memory; LocusGS is 35 ms with 2.2 GB. FlowSplat also needs 79 ms image encoding versus 4 ms for LocusGS. These are reconstruction costs, not rendering FPS.
- Prefix-grid reuse reduces 1M-position flow runtime from 4274 to 78 ms, but the attribute network still takes 277 ms and dominates large-budget generation.

All numbers are author-reported, not reproduced.

### 7. What is actually novel?

The useful combination is a scene-conditioned, continuous feed-forward allocation model learned from rendering losses, an exact-density/sampling interface, and efficient prefix-grid evaluation. Probabilistic primitive allocation already exists in EGS, and flow/spline/point-Transformer components are borrowed. Do not frame this as the invention of density-based allocation or normalizing flows.

### 8. What are the strengths?

A clear representation bottleneck is isolated. Primitive count is controlled explicitly, and budget extrapolation is tested. Placement, spline, feature and estimator ablations probe actual ingredients. Reporting runtime and estimator bias prevents an attractive quality-per-primitive claim from masquerading as universal efficiency.

### 9. What are the weaknesses, limitations, or red flags?

- Clamp bias is essential; exact density evaluation does not imply exact objective optimization.
- Frozen backbones and posed inputs contribute substantial prior knowledge and cost.
- Independent position samples do not mean independent attributes: local attention couples the resulting set, so changing N changes more than coverage.
- Reconstructed geometric references and baseline subsampling limit interpretation of geometry rankings.
- Fewer primitives can still require more latency and memory. Most reported deployment savings concern representation budget, not every system cost.
- Static novel-view quality does not certify object identity, contacts, hidden geometry, temporal consistency or physical editability.

### 10. What challenges or open problems remain?

Reduce attribute-network cost; stabilize allocation with lower-bias gradients; maintain coverage in thin/occluded regions; and validate behavior under camera/geometry distribution shift. Very large N still raises memory and compute. Sampling more primitives cannot repair fundamentally wrong scene evidence.

### 11. What future work naturally follows?

Compare clamped allocation against alternative variance-reduced estimators at matched runtime. Evaluate dynamic space-time densities and whether they preserve identity across time. Measure budget adaptation under user-selected regions and uncertainty, while separating resampling artifacts from genuine geometric improvement. Use independent geometry ground truth where feasible.

### 12. Why does this matter for cabbageland?

It is a concrete way to make generative capacity allocation explicit and steerable. The decomposition transfers to 3D/4D generation: learn where computation belongs, then learn what each allocated element contains. Its limits are equally reusable—continuous allocation is neither calibrated uncertainty nor a physical world state.

### 13. What ideas are steal-worthy?

1. Replace a fixed query bank with a density plus an explicit sampling budget.
2. Separate global allocation supervision from local attribute learning.
3. Cache conditioning on discrete prefix states while retaining continuous outputs.
4. Include estimator-bias and equal-latency controls alongside quality-per-element curves.
5. Use invertibility for targeted refinement, but evaluate geometry rather than assuming it.

### 14. Final decision

Preserve. Most useful as an architecture/interface paper about resource allocation, supported by meaningful component tests. Cite it for continuous, rendering-supervised Gaussian placement and variable primitive budgets—not faster reconstruction in every regime, unsupervised discovery of physics, or generative consistency beyond the evidence.
