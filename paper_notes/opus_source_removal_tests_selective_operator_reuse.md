# OPUS: Selective reuse in continual learning of scientific field operators

## Basic info

* Title: OPUS: Selective reuse in continual learning of scientific field operators
* Authors: Samrendra Roy, Yoon Pyo Lee, Kazuma Kobayashi, Jay Phil Yoo, Souvik Chakraborty, Syed Bahauddin Alam
* Year: 2026
* Venue / source: arXiv preprint, submitted November 29, 2026; no peer-review status verified
* Link: https://arxiv.org/abs/2611.39817
* Date surfaced: 2026-12-01
* Why selected in one sentence: Source-tagged frozen modules enable paired removal-and-refit tests of useful transfer rather than equating routing weights or frozen replay with reusable physics.

## Quick verdict

* Highly relevant

Preserve the experimental definition of selective reuse more than the claim of a universal continual simulator. The clearest positive evidence is two near-transfer interventions; full-data, distant-family and low-data mesh results expose substantial limits. Based on primary PDF full text: main V2 architecture/interventions/retention, V3 boundary results, AirfRANS and discussion, plus selected supplement V2 protocols; not a complete V4, proof, code or reproduction audit.

## One-paragraph overview

OPUS grows a library of learned operators as new field-mapping tasks arrive. Older input stems and spectral, flux and reaction blocks are frozen and source-tagged; new tasks add capacity, and deployment combines eligible modules through learned mixing and a readout. The interesting experiment comes before a new target is enrolled: adapt to three labeled examples, remove one earlier source's entire bundle, then repeat the same adaptation on the same supports. A related donor's removal causes a large error jump while a comparison donor's removal does not. This demonstrates source-specific dependence in those cases, without establishing symbolic PDE discovery, reliable zero-shot routing, or broad superiority to training from scratch.

## Model definition

### Inputs

Field-to-field training pairs on registered spatial grids, or geometry-specific interfaces in the later variants. V2 uses 32x32 grids with variable field-channel counts. Each input channel is normalized from support data and expanded into a fixed 13-feature differential/spatial jet: standardized and signed-log values, directional first differences, multiscale Laplacians and coordinate maps.

For few-example adaptation, supply three labeled support field pairs and query inputs; do not supply the target PDE/task identity. Labels are still required. Source IDs are metadata for the intervention and stored library, not a claim of label-free learning.

### Outputs

Predicted output fields, learned module/stem mixing coefficients, channel-role parameters and a fitted readout. Enrolled tasks also retain normalization statistics, eligible block indices and task settings. The operators can be used for one-step mappings or repeated forecasts depending on the task/training setup; these are not identical objectives.

### Training objective (loss)

Permanent enrollment uses supervised field prediction with old stems/blocks frozen and new modules trainable. The inspected V2 supplement specifies Adam, learning rate 0.003, an orthogonality penalty of 0.05 against frozen atoms and gradient clipping, but does not present one universally shared scalar loss formula covering all variants; do not invent one. V3 and one-step V4 use one-step objectives, whereas rollout-trained V4 includes multistep and spectral losses.

The central V2 few-example experiment is more explicit: fit step-shared block weights, stem weights and channel-role matrices for 55 Adam steps against leave-one-trajectory-out ridge prediction error on the three supports. Add L1 penalty 0.002 on block/stem mixing and L2 penalty 0.001 on mixing/role parameters. Select the adapter iterate and final ridge penalty by support-only LOTO error, then refit the readout on all three examples. Every donor-removal arm repeats this procedure on identical supports and queries.

### Architecture / parameterization

V2 uses learned stage-specific convolutional stems, latent width 80/context width 40, and spectral FFT, directional-flux/convolution and gated-reaction blocks. Eight Euler residual steps update the latent with weighted operator outputs, followed by a ridge readout over latent and input features. Seven stages accumulate seven stems and 21 blocks, totaling 2.65M parameters.

V3 and V4 are distinct architectures/training histories, not larger checkpoints of that same intervention model. V3 adds geometry interfaces and residual-based block selection; V4 uses dual-resolution blocks, spatial entmax routing and Heun integration. Their reported breadth must not be combined into one fictional model with all demonstrated properties.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

When transfer improves a field predictor, was a particular learned source actually useful, or did preprocessing, generic spatial priors or extra capacity explain the gain? Continual systems also confuse retaining a known stored route with finding that route again from sparse evidence.

### 2. What is the method?

Freeze, tag and grow modules. For pre-enrollment adaptation, mix frozen sources and fit a small interface/readout from labeled supports. Remove both the stem and blocks acquired from one source, refit identically, and compare paired query errors. Test a related source and a comparison source rather than interpreting the largest routing coefficient as causal evidence.

### 3. What is the method motivation?

Source identity makes a narrow, falsifiable reuse claim possible. Re-optimizing after removal asks whether the remaining library can compensate, not only whether the original frozen route breaks. Retaining old parameters prevents overwriting but does not guarantee correct new routing or useful transfer.

### 4. What data does it use?

V2 combines Darcy from PDEBench, wave tasks from Poseidon, directional diffusion from APEBench, buoyant flow from PDEArena, and acoustic tasks from The Well. Seven tasks are registered to 32x32. Wave-Layer/Wave-Gauss use 10,212 training and 240 query pairs each, with a frame-0-to-frame-2 target rather than Poseidon's longer frame-14 evaluation.

The intervention uses pre-target-enrollment checkpoints, disjoint support/query trajectories, 144 fixed Wave-Gauss query pairs and 48 Acoustic Maze query pairs. V3/V4 add separate Well/weather/ocean/airfoil evaluations; those are boundary studies, not independent repetitions of V2's causal test.

### 5. How is it evaluated?

Mean relative L2 field error, paired support-draw bootstrap intervals and source-removal contrasts. Wave-Gauss has 64 draws for removal tests and a separate 32-draw scratch comparison; Mazes has 24. Other experiments measure full-data enrollment, stored-route replay, fresh-support re-identification, withheld-parameter composition, rollout VRMSE and native-mesh errors. These metrics/protocols cannot be pooled into one aggregate capability score.

### 6. What are the main results?

- Wave-Gauss donor audit: intact 16.80% error; Wave-Layer removed 45.27%; Darcy removed 16.74%; matched-layout random library 47.04%. All 64 related-source removals are worse.
- Acoustic Mazes: intact 65.73%; Acoustic Inclusions removed 98.24%; Wave-Layer removed 64.38%; random library 104.67%. All 24 related-source removals are worse. The positive transfer still leaves poor absolute accuracy.
- Separate 32-draw Wave-Gauss comparison: inherited library 16.63% versus scratch 36.49%, with the same three support labels but not matched architecture/compute.
- Full-data V2: scratch is slightly better on four of seven tasks. There is no systematic full-data continual advantage.
- Stored-route replay has zero drift by construction. Fresh-support Wave-Layer re-identification instead worsens from 3.45% to 5.16% as the library grows; Darcy improves from 17.97% to 10.97%.
- On 200 AirfRANS training cases, learned frozen-library velocity error is 7.30%, scrambled 8.05%, and scratch GINO 7.01%. At 25 cases, learned frozen is worst at 21.00%, versus scratch 18.94%. Recorded adapter training also takes 304 s versus scratch's 251 s despite fewer trainable parameters.

All results are author-reported. Support-draw counts are not independent library training seeds.

### 7. What is actually novel?

The strongest contribution is an operational selective-reuse test in a continually grown scientific operator library: source tagging, pre-enrollment adaptation and paired source removal/refit. Modular growth, frozen columns, source perturbation, operator dictionaries and spectral/flux components have precedents that the manuscript acknowledges. The evidence establishes bundle-level dependence, not interpretable physical equations inside hidden channels.

### 8. What are the strengths?

It asks a narrower question than its architecture could be branded to answer. Positive and negative donor controls share supports/queries; scratch and random-library controls expose alternative explanations. The paper explicitly separates known-route replay from re-identification and reports regimes where frozen reuse fails or loses to scratch.

### 9. What are the weaknesses, limitations, or red flags?

- One fixed V2 training history underlies the support-draw intervals; library-seed variation is unmeasured.
- Removing stems and operator blocks together does not isolate reusable dynamics from compatible input interfaces.
- Different comparison removals are used for the two targets: this is not a full donor-by-target double dissociation.
- The central positive tasks are near-transfer within related PDE families. Distant-family transfer mostly trails scratch.
- Parameter-free differential features provide a substantial prior. Scratch gets the same V2 features, but capacity, batching and optimization are not equal-compute controls.
- Frozen storage grows with tasks. Exact replay is not a fixed-memory continual-learning solution; equal-memory replay/EWC/archived-specialist baselines are missing.
- V2/V3/V4 change multiple mechanisms simultaneously. Better later results are not an isolated ablation of any one change.
- Code/checkpoints are promised upon publication; processed artifacts are available by request. No public implementation release was verified.

### 10. What challenges or open problems remain?

Discover useful routes across genuinely different equation families; keep routes stable as the library expands; prevent negative transfer under extreme scarcity; and maintain long-horizon accuracy rather than merely a good one-step fit. Operator names do not enforce conservation, symmetries or numerical stability automatically.

### 11. What future work naturally follows?

Run a complete donor-by-target matrix across independently trained libraries. Separate stem-only, block-only and joint removals, including norm-matched random controls. Match storage and adaptation compute against archived specialists and replay methods. Repeat distant-family and mesh tests with multiple seeds on a single scaled checkpoint; test whether selecting routes generalizes beyond fixed experimenter-chosen block indices.

### 12. Why does this matter for cabbageland?

It supplies a usable standard for compositional/continual world-model claims: a reusable component must contribute under controlled interventions, not merely retain a name or receive a large gate. Keep memory content, route selection and transfer utility as separate measured capabilities. That lesson transfers beyond scientific operators without assuming the same architecture works everywhere.

### 13. What ideas are steal-worthy?

1. Retain acquisition-source metadata for frozen modules.
2. Refit after donor removal on exactly matched evidence.
3. Include an irrelevant-donor control and a random-library control.
4. Report stored-route replay, fresh-support identification and novel-target transfer separately.
5. Count library seeds separately from adaptation draws; archive negative-transfer boundaries with the successful mechanism.

### 14. Final decision

Preserve as an audit-first modular-learning paper. Its reusable result is source-specific dependence in two controlled near-transfer settings, plus unusually explicit boundaries. Do not cite it as general symbolic physics discovery, label-free adaptation, constant-memory retention, or a universal improvement over scratch scientific ML.
