# CiPAL: Scaling Probabilistic Learning Under Algebraic Constraints

## Basic info

* Title: CiPAL: Scaling Probabilistic Learning Under Algebraic Constraints
* Authors: Leander Kurscheidt and Antonio Vergari
* Year: 2026
* Venue / source: arXiv:2611.37861v1, submitted November 27, 2026; the manuscript carries an AISTATS 2027 proceedings header, not independently venue-verified here
* Link: https://arxiv.org/abs/2611.37861
* Date surfaced: 2026-11-30
* Why selected in one sentence: A probabilistic circuit lets constraint integration factor locally without forcing the predicted outputs to be independent.

## Quick verdict

* Highly relevant

Preserve the separation between constraint scope and statistical dependence. CiPAL is more interesting than a feasibility repair layer because it represents a normalized constrained distribution that can answer semantic probability queries. Its exactness belongs to that representation and constraint encoding: neither calibrated risk nor exact nonlinear physics follows automatically.

## One-paragraph overview

Start with a learned conditional density, zero it outside a feasible region, and divide by the remaining mass. The difficult part is computing that mass without making the outputs unrealistically independent. CiPAL organizes a piecewise-polynomial density as a sum/product circuit aligned with small constraint groups; mixtures retain cross-group dependence while integration happens locally. It reduces compilation work by treating entirely feasible and entirely infeasible grid cells cheaply and spending constrained integration only on cut cells. Adaptive refinement concentrates resolution around frequent sharp predictions. The paper tests correlated future positions and reconstruction of optical Stokes parameters, then demonstrates event conditioning and a change of support to a triangulated surface.

## Model definition

### Inputs

General form: a conditioning observation x and a supplied feasibility formula Phi over output Y. The studied formulas use Boolean combinations of linear real inequalities/equalities.

Trajectory instance: five observed 2D positions spaced ten video frames apart, a scene image, and rasterized scene constraints. Predict four positions separated by 64 frames, for eight joint output coordinates. The appendix supplies scene/constraint images at 64x64 resolution.

Optical instance: a mixed optical measurement is mapped to four Stokes quantities in each of 81 wavelength bins, for 324 outputs; physical constraints group variables by wavelength. The exact input-vector dimensionality is not specified in this note rather than inferred from the output size.

### Outputs

A constrained conditional density

`p(Y|x) = q(Y; f(x)) * 1[Phi(Y)] / Z(x, Phi)`.

It supports likelihood evaluation, feasible samples, constrained MAP procedures, and event probabilities/conditioning representable in the supported algebra. These operations are distinct: computing an integral is not the same complexity claim as finding a global mode.

The trajectory circuit uses 30 Gaussian-derived position components per time step, projected to 450 latent trajectory components, products across time, and a final mixture. Shared latent components preserve temporal dependence. Gaussian inputs are interpolated with squared splines so the represented density is piecewise polynomial.

### Training objective (loss)

Learn the constrained density by negative log likelihood, including the input-dependent log normalizer. A normalizer cannot be dropped as a constant: the neural parameters change its mass. Exact integration is with respect to the interpolated polynomial model, not the original Gaussian density before interpolation.

For Full Stokes, first train the original point predictor with relative MSE normalized by ground-truth intensity S0. Freeze its parameters, add variance outputs, and train only the new scale weights with NLL. Thus changing the constrained distribution does not retrain the original predicted means; uncertainty fitting is still learned work. The single-wavelength surface experiment has its own fine-tuning protocol.

### Architecture / parameterization

A neural conditioning network feeds a tensorized probabilistic circuit with decomposable product layers and linear mixture layers. In the trajectory setup, a ResNet scene encoder, trajectory MLP, fusion MLP, and two-layer GRU parameterize the outputs. Circuit scopes follow the disjoint constraint groups; mixture structure couples predictions across those groups.

The symbolic backend compiles integrals of polynomial basis functions over feasible cells into constrained moments. In training, these cached moments make normalizer evaluation differentiable in density coefficients. The trajectory implementation stabilizes numerical moment matrices with a positive-semidefinite Gram representation and clipped negative eigenvalues.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Hard point constraints alone do not define a usable uncertainty distribution. Earlier probabilistic algebraic layers define one but encounter an expensive high-dimensional weighted model integral. Naively factoring the output density to make integration easy destroys correlations, such as which successive positions belong to one coherent trajectory.

### 2. What is the method?

Three interventions work together:

1. **Constraint-aligned circuit:** integrate low-dimensional constrained subcircuits, combining their results through tractable sums/products. Constraint groups are disjoint, but the overall output distribution is a mixture, not a product of independent marginal predictions.
2. **Boundary sparsity:** give outside cells zero mass; integrate inside cells through ordinary interval/circuit operations; use expensive constrained integration only where a boundary cuts a cell.
3. **Adaptive resolution:** compile a coarse grid, identify frequently used cells with inadequate resolution, and refine those cells rather than every coordinate everywhere.

Changing the constraint formula can then condition the same prediction on a destination, query a collision region, or restrict it to a different support representation.

### 3. What is the method motivation?

Exploit the structure of the computation, not a false independence assumption about the world. The expensive integral is manageable when constraint groups stay small and their boundaries occupy only a small portion of the grid. Density concentration provides an additional opportunity to allocate resolution nonuniformly.

### 4. What data does it use?

Stanford Drone Dataset trajectories from 47 annotated scenes. The appendix gives 10,238 training, 2,192 validation, and 2,193 test examples, with trajectory-derived windows kept within a single split. Test data are further divided into 1,103 shared-scene and 1,090 unseen-scene examples; the main table reports the former.

The Full-Stokes optical reconstruction dataset has 81 wavelength groups. A stronger single-bucket experiment uses approximately fully polarized light with fixed intensity, approximating a sphere surface by 1,280 triangles. This is additional domain knowledge, not a freely available improvement for every optical prediction problem.

### 5. How is it evaluated?

Trajectory LL and best-of-1/20 average/final displacement error against full-covariance and recurrent GMMs and Y-Net. GMMs receive the scene and constraint information too and use 450 mixture components. An unseen-scene appendix table checks transfer of the geometry-conditioned construction.

Optical evaluation compares LL and reported relative absolute errors with the fixed point predictor extended to Gaussian uncertainty and with Disjunctive Linear Refinement. MAP is computed using the separate PaMAP procedure, including iterative internal optimization. Compilation experiments compare dimensionality, boundary-cell sparsity, and effective grid resolution.

### 6. What are the main results?

- Shared-scene trajectory LL: **-21.55** versus recurrent GMM **-21.88**. FDE@20: **7.80** versus **8.95**; ADE@1 is tied at **16.87**. This is an improvement in some metrics, not domination of every point estimate.
- Unseen-scene FDE@20: **7.69** versus **9.10**; LL **-21.09** versus **-21.31**.
- Full-Stokes reported relative MAE: **347.51** versus original Gaussian/point prediction **421.37** and projection **408.60**; LL **590.89** versus **478.86** for the same ambient-support comparison. The table's large relative-error scale is retained without relabeling it as a percentage.
- A representative adaptive-resolution calculation uses **556** cells instead of **5,764,801** for the stated effective resolution. This is a grid-size example, not an end-to-end million-fold speedup.
- The single-bucket surface experiment improves relative MAE from **27.79** under general CiPAL constraints to **17.06** under the stronger surface model. The associated LL values live on different-dimensional supports; their numerical difference is not a conventional comparable likelihood gain.

### 7. What is actually novel?

The core contribution is scaling constrained probabilistic layers by decoupling constraint-factorization from distributional independence, plus boundary-aware and prediction-aware compilation. Hard support restriction, probabilistic circuits, spline densities, and algebraic integration predate this paper. The reusable construction is their structured integration, not a newly invented notion of symbolic probability.

### 8. What are the strengths?

The representation exposes exactly what is hard-constrained and makes distribution-level questions executable. Informed GMM controls and unseen-scene evaluation are more useful than comparing only with a network denied the map. Holding the optical mean predictor fixed helps show that knowledge composition can change prediction without retraining that predictor. Appendix numerical stabilization acknowledges that optimization can exploit integration errors.

### 9. What are the weaknesses, limitations, or red flags?

- The tractable regime requires bounded disjoint constraint scopes and a compatible circuit. Arbitrary cross-time contact, conservation, or interaction constraints can remove the benefit; general integration remains hard.
- Full-Stokes' quadratic cone is **outer-approximated** by tangent halfspaces. Satisfaction of that polyhedral set does not imply satisfaction of the true cone. The exact support guarantee applies to the supplied approximation.
- The Gaussian density is interpolated, surface geometry is triangulated, sampling uses numerical routines, and PSD stabilization modifies numerically computed moments. Mathematical exactness must not be sold as arbitrary-precision implementation certification.
- A probability can be exactly integrated under a misspecified density and still be badly calibrated. No empirical calibration guarantee follows from feasibility.
- Trajectory constraints apply to predicted positions. Continuous interpolation between them and decisions interacting with other agents need separate validation.
- Main results are small-domain studies, with no complete uncertainty-over-training-runs or implementation audit here. Compilation, memory, changed-scene preparation, and query latency need accounting separately from neural forward time.

### 10. What challenges or open problems remain?

Overlapping/high-order constraints, dynamically changing geometry, runtime grid refinement, and robustly representing diffuse distributions. Another open interface is safe decision-making when map geometry, constraint extraction, or predicted motion is uncertain rather than supplied as truth.

### 11. What future work naturally follows?

Measure calibration and risk decisions under map/noise misspecification; compare inner versus outer physical approximations; add runtime/memory curves including compilation and MAP; stress cross-time constraints that violate the easy factorization. For surface models, report accuracy and measure-aware density diagnostics without mixing ambient and intrinsic likelihood units.

### 12. Why does this matter for cabbageland?

This is explicit structure that does real computational work: the circuit exposes a tractable boundary between a neural proposal and checkable knowledge. It is a candidate interface for structured world-model predictions, not itself an action-conditioned world simulator, a complete planner, or a closed-loop safety system.

### 13. What ideas are steal-worthy?

- Align the computation with local constraints while retaining dependence through a shared mixture.
- Cache the geometry-dependent part; learn only the observation-dependent coefficients.
- Spend precision at boundaries and frequently occupied sharp regions.
- Test the same predictor with different knowledge rather than confounding every improvement with retraining.
- Audit feasibility, interpolation fidelity, calibration, and decision utility as four different properties.

### 14. Final decision

**Preserve; architecture and evaluation reference.** A promising pattern for queryable constrained distributions when the geometry really has the required structure. The first reproduction should be a small correlated-output problem with exact supplied linear constraints, followed by measured approximation/calibration stress tests—not a blanket claim of physical safety.

## Source and access notes

Based on the acquired primary [PDF](https://arxiv.org/pdf/2611.37861), not abstract-only inspection. Read the main construction, experiments and conclusion; selected appendix tractability statements, trajectory architecture/splits/sampling, and optical approximation/MAP details. No exhaustive proof, visual, code, or reproduction audit. All numerical results are author-reported. No listening audio.
