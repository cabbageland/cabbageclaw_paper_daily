# Inverse Folding with Assignment Flow Matching

## Basic info

* Title: Inverse Folding with Assignment Flow Matching
* Authors: François Rozet, David Narganes-Carlon, Flaviu Cipcigan
* Year: 2026
* Venue / source: arXiv preprint, 2612.22708v1; submitted December 14, 2026
* Link: https://arxiv.org/abs/2612.22708
* Date surfaced: 2026-12-15
* Why selected in one sentence: A support-preserving categorical interpolant gives an explicit posterior-to-velocity map and a cheap higher-order sampler, while the experiments reveal interaction errors that ordinary recovery/diversity scores miss.

## Quick verdict

* Highly relevant

Preserve the probability-path construction and the dependency-sensitive sampler evaluation. This is a concrete flow-matching mechanism, not simply protein-model branding. The empirical recipe is competitive, but neither the protein gains nor the text-generation extrapolation isolate the interpolant's contribution: architecture, data and parameter count also change.

## One-paragraph overview

InverseFlow designs amino-acid sequences from a target backbone and nearby molecular atoms. Instead of committing residues one at a time, or sampling several irreversible masked tokens together, it maintains a probability vector at every residue and revises all of them over a continuous flow. The paper chooses a multiplicative assignment interpolant whose logit dynamics depend only on a learned categorical posterior and a known time factor. A geometry-conditioned message-passing network learns that posterior with weighted cross-entropy; a second-order exponential multistep solver reuses earlier predictions. On FoldBench it improves recovery and computational refolding at matched diversity with lower amortized inference time. The most transferable empirical finding is that coarse sampling can retain almost the same marginal recovery frontier while damaging short-range residue relationships.

**Reading basis:** Accessible primary PDF. Read the main derivation, architecture, data/training, experiments and discussion, plus selected appendices A–C on checkpoint comparability, backbone noise and architectural ablations. This is a full-text-based note, not an abstract-only summary; code, complete supplementary experiments and biological validation were not audited or reproduced. Numerical results below are author-reported.

## Model definition

### Inputs

- Backbone coordinates for each residue's N, Cα, C and O atoms; chain membership and sequence-position offsets.
- Coordinates and atomic numbers of surrounding non-solvent atoms, including nucleic acids, small molecules and ions. Context atoms are retained within 12 Å of a residue Cα.
- A noisy K-category probability vector at every residue, with K=32 in the AlphaFold3 vocabulary; inference restricts predictions to the twenty standard amino acids.
- The interpolation coefficient α, represented through log-corruption features. The decoder embeds centered conditional log-likelihoods of the noisy categorical state, not just a hard partial sequence.

Training crops retain up to 1,024 residues around a random anchor. This is a structure-conditioned sequence generator, not a folding model, protein-dynamics simulator or language-conditioned agent.

### Outputs

At each flow step, the network predicts one posterior distribution `Qθ(yi | xα, backbone, context)` per residue. Every posterior depends on the current multi-residue state through message passing. The analytic rule turns these marginals into logit velocities. The final sampler emits a discrete amino-acid sequence for all designed chains.

A factorized *prediction head* does not imply independent final residues: predictions are repeatedly recomputed from coupled states, and categories remain revisable until the endpoint.

### Training objective (loss)

For a native category y, draw `x0 ~ Dirichlet(1)` and form the assignment-corrupted state. Train posterior predictions with per-residue cross-entropy, averaged within each assembly and then over assemblies.

The noise-dependent weighting uses `w(α) = F(0) / F(α)`, capped at 100 in the implementation described by the paper. Here F is a Fano upper bound on conditional entropy based on the analytic probability that the corrupted state's largest category reveals the target. This upweights the otherwise easy high-α region. It is not direct velocity-MSE regression or an RL objective.

Draw uniform t, set `α(t) = (t²)^(1/H(K−1))`, and cap training α at `1−10^-4`; H is the harmonic number. This schedule responds to how quickly the corrupted state reveals its target rather than spacing α uniformly.

Training is from scratch with AdamW, 262,144 updates, global batch 128 on eight H100s, backbone-coordinate noise of 0.1 Å for the main checkpoints and EMA parameter tracking. These are recipe details, not a controlled proof of training efficiency against all baselines.

### Architecture / parameterization

A 5.05-million-parameter graph encoder–decoder adapted from LigandMPNN, with six message-passing blocks in each part. The encoder includes residue and context-atom nodes; the decoder retains residue nodes and injects the current categorical-state embeddings. Messages aggregate through multi-head attention.

Edges encode the sending atoms' positions in the receiving node's local residue frame, sequence offset and interaction type. The local frame retains orientation information while making features invariant to global rigid rotations and translations. Edges are local, with a 16 Å cutoff and bounded neighbors. The structure encoder runs once and is reused across designs and decoder steps; the decoder updates all residues in parallel.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Generate mutually compatible residues conditioned on a backbone and molecular environment without one sequential network call per residue. Parallel masked decoding can commit individually plausible but jointly incompatible residues. A separate numerical problem arises for continuous categorical flows: ordinary linear interpolation toward a one-hot target shrinks conditional supports and creates difficult velocity discontinuities.

The goals are related but distinct: construct a tractable categorical flow, build an inverse-folding model around it, and retain sequence quality at a practical evaluation budget.

### 2. What is the method?

**Choose a multiplicative path.** Write perturbation on the simplex as `x ⊕ z = (x ⊙ z) / (x·z)`. For a one-hot target x1, use:

`xα = x0 ⊕ (α x1 + (1−α) 1)`.

The target coordinate is boosted relative to every non-target coordinate; ratios between non-target coordinates remain unchanged. For any full-support noise distribution on the open simplex, the conditional distribution retains full open-simplex support for α<1. This avoids linear interpolation's categorical-support exclusion, not all possible numerical problems.

**Move to logits.** One representation is:

`ℓα = log(x0) − log(1−α) x1`.

Its conditional derivative is `x1/(1−α)`. Taking the conditional expectation gives the probability-flow logit velocity:

`dℓα,i/dα = P(yi | xα, backbone, context)/(1−α)`.

The desired field therefore comes from a categorical denoising posterior. A cross-entropy classifier estimates that posterior without learning a separate arbitrary velocity parameterization.

**Integrate the known part exactly.** In a sampling interval, approximate posterior predictions with a polynomial through the current and previous predictions, then analytically integrate the `1/(1−α)` factor. Degree one gives the second-order exponential Adams–Bashforth update with one new network evaluation per step after startup. Begin with exponential Euler. At α=1 the logit factor diverges; the sampler assigns the category with maximum endpoint-extrapolated posterior rather than numerically evaluating infinite logits. Smooth-posterior order arguments do not guarantee arbitrary learned-field accuracy at this endpoint.

**Keep decisions soft until the end.** Each design begins from `Dirichlet(T^-2 1)` noise and follows a deterministic flow conditional on that noise. Temperature changes the initial distribution, not the velocity network or autoregressive token softmax. The main model uses AB2 with 32 steps.

### 3. What is the method motivation?

The desired decomposition is noise path → denoising posterior → analytic dynamics → numerical solver. It exposes which part is statistical learning and which part is known geometry/time dependence.

Full support keeps a category available even when a current state strongly favors another. Repeated globally conditioned predictions allow revisions without the immediate independent commitments of a coarse masked sampler. This is an opportunity to retain dependencies, not a theorem that a finite local graph network learns all long-range dependencies.

### 4. What data does it use?

Experimentally determined PDB biological assemblies with explicit quality, chain-count, backbone-completeness and residue-label filters. The full retained corpus has 227,643 assemblies; the final training set has 179,888 assemblies released before January 1, 2023. Sampling is inversely weighted by constituent sequence-cluster sizes to reduce family overrepresentation.

The evaluation uses 1,172 FoldBench interface complexes spanning protein–protein, antibody–antigen, protein–peptide, protein–ligand, protein–RNA and protein–DNA interactions. **817 evaluation complexes share at least one chain cluster with training; only 355 have no identified cluster overlap.** Time separation is not equivalent to held-out-family generalization. Appendix A compares training cutoffs and data differences across baselines.

### 5. How is it evaluated?

- Draw 64 designs per complex and sampling configuration. Sweep each model's temperature rather than equating numerically identical temperatures across different samplers.
- Plot native sequence recovery against inter-design diversity, interpolating comparisons only over a shared diversity range. Recovery/diversity averages are residue-weighted across complexes.
- Perturb backbone coordinates at inference to measure robustness and expose training-noise differences.
- Measure hydrophobic burial, charge burial and charge pairing on the shared target backbone; these are structural proxies, not measured energetics.
- Measure correlations of binary native-recovery indicators for residue pairs at different spatial distances. This is dependency-sensitive but is not a complete measurement of the generated joint distribution.
- Refold four designs per complex/configuration with ESMFold2-Fast; count structures within 2 Å backbone RMSD after alignment and symmetric-chain matching. Average refolding rates equally across complexes.
- Compare Euler and AB2 at 8/16/32 steps with a 256-step Euler reference. Report single-H100 runtime, excluding refolding and metric computation.

The baseline set includes ProteinMPNN, LigandMPNN, ADFLIP, ESM-IF1 and LASErMPNN; a separate monomer comparison includes InverseFoldDir. Context support and joint multichain decoding differ, so inputs/protocols are not interchangeable.

### 6. What are the main results?

1. **Matched-diversity quality:** On all interfaces, recovery is 1.6–2.3 percentage points above LigandMPNN and refolding is 1.2–5.3 points higher over the overlapping diversity range.
2. **Inference efficiency:** AB2 at 32 steps averages 0.39 GPU-hours per full-benchmark sampling configuration, versus 1.17 for each of LigandMPNN and ProteinMPNN. Short single targets can have similar startup-dominated runtimes; this is not a universal 3× end-to-end design-pipeline speedup.
3. **Solver quality is not captured by recovery alone:** Few-step recovery/diversity frontiers change little, but charge pairing and nearby pair-recovery correlation deteriorate at coarse budgets. AB2 is closer than Euler to the 256-step reference; 32-step AB2 motivates the main budget.
4. **Context has a local effect:** Gains from molecular atoms concentrate around those atoms, especially nucleotide neighborhoods. A context-free checkpoint also improves over ProteinMPNN, but that does not isolate flow from other architectural changes.
5. **Oracle ceiling:** Even native sequences refold only 57% overall, ranging from 16% for antibody–antigen to 73% for protein–ligand. Refolding is demonstrably not ground truth for whether a sequence can adopt its known structure.
6. **Architecture/loss matter:** Local frames, attention aggregation and Fano weighting contribute to the recipe. The selected ablation reports the largest charge/pair-correlation degradation when removing Fano weighting; the experiment is not a complete factorial separation of every contribution.

### 7. What is actually novel?

Not categorical flows, simplex representations, assignment curves, posterior training or exponential multistep solvers in isolation. The authors explicitly relate their interpolant to earlier assignment-flow curves under a time change.

The useful contribution is the simple interpolant formulation, its closed-form posterior-to-logit field, and a direct higher-order sampler that separates the known singular time factor from the predicted posterior. The geometric inverse-folding implementation and the evaluation of dependency preservation make that formulation concrete. Attribution of the whole benchmark gain to the interpolant remains unestablished.

### 8. What are the strengths?

- A legible mathematical mechanism with an explicit learned/analytic boundary.
- All categories remain revisable until the endpoint; fixed-step parallel updates need not impose irreversible masked decisions.
- Matched-diversity comparisons avoid rewarding a collapsed design distribution merely for higher recovery.
- Same-checkpoint sampler controls reveal errors hidden by headline metrics.
- Native-sequence refolding controls expose a serious evaluator failure rather than treating the oracle as truth.
- Training overlap, missing inpainting support and architectural confounding are acknowledged rather than buried.

### 9. What are the weaknesses, limitations, or red flags?

- **Generalization:** Substantial chain-cluster overlap; no fully independent experimental family/function validation follows from the time split.
- **Attribution:** InverseFlow has 5.05M parameters versus LigandMPNN's 2.62M and differs in feature geometry, aggregation and training details. Partial ablations do not establish an objective-only advantage.
- **Biological evidence:** Recovery, charge proxies, correlation and computational refolding do not establish binding affinity, stability, expression or function. No wet-lab validation is reported here.
- **Conditional control:** Known-residue inpainting is not supported out of the box. Soft variables being revisable does not automatically solve arbitrary constrained generation.
- **Numerical theory:** Formal solver order assumes smooth predictions; learned posterior errors and endpoint extrapolation still matter. Full support does not certify calibration or correct joint sampling.
- **Efficiency:** Constant decoder-step count still incurs sequence-dependent graph work/memory. Timings omit downstream folding and use minimum-of-five for individual targets; amortized throughput and interactive latency are different quantities.
- **Scope:** Larger-vocabulary text modeling at matched training compute remains a hypothesis. Aggregate recovery–diversity agreement is not per-site uncertainty calibration.

### 10. What challenges or open problems remain?

Preserving useful dependencies under very few steps; determining when local message passing misses longer-range compatibility; designing calibrated categorical paths for large vocabularies; incorporating fixed residues or multiple backbone conformations; and separating numerical approximation from posterior approximation.

The practical question is not just whether generated proteins look statistically native, but whether any measured improvement survives family-disjoint testing and experimental assays with a reliable comparison budget.

### 11. What future work naturally follows?

- Train matched networks on assignment, linear and alternative full-support paths, controlling training compute, geometry, objective weighting and sampler budget.
- Evaluate the 355 no-cluster-overlap complexes separately, with uncertainty and interface-type breakdowns.
- Test sequence inpainting with explicit conditioning versus inference-time guidance, reporting constraint satisfaction and diversity independently.
- Use dependency-sensitive diagnostics to select adaptive integration budgets rather than only CE or recovery.
- Validate designed sequences experimentally and compare multiple folding oracles, retaining native controls for each.
- For text, first test larger vocabularies and known long-range dependencies at matched compute before attempting a broad language-model claim.

### 12. Why does this matter for cabbageland?

The task domain is adjacent, but the model decomposition is central: specify a structured probability path, learn a posterior with a familiar loss, and derive rather than brand the dynamics. It offers a concrete alternative to irreversible parallel token decisions in compositional categorical generators.

The evaluation lesson transfers just as well to video, latent world models and action generation: a cheap sampler may retain a marginal quality score while corrupting the relationships that make an output usable. Test the interaction you care about, not only aggregate fidelity. Nothing in this paper demonstrates a physical world model, agentic planning loop or general compositional reasoning guarantee.

### 13. What ideas are steal-worthy?

- **Posterior-to-dynamics interface:** Make the analytic map from a classifier's output to a generative field explicit, so learning errors and integration errors can be inspected separately.
- **Solve the known factor exactly:** Reuse past network predictions instead of spending another call to approximate a time dependence already available in closed form.
- **Delay irreversible commitments:** Maintain soft states through coupled updates; compare with masked commitment under equal compute and explicit dependency tests.
- **Information-aware schedules:** Use target identifiability along the corruption path to schedule training and inference, while checking whether the bound remains informative at larger K.
- **Sampler regression suite:** Include pairwise/multivariable constraints and matched diversity, not just token accuracy. A flat headline frontier is not permission to discard interaction checks.
- **Evaluator sanity controls:** Run the claimed oracle on known-valid originals. If it rejects them frequently, expose that ceiling before interpreting synthetic-design success rates.

### 14. Final decision

**Keep.** Preserve the categorical path and solver decomposition, with the same-checkpoint dependency audit as the first experiment to reuse. Use the protein results as evidence that the complete recipe is competitive, not proof of interpolant-only superiority or experimentally better proteins. Before using it as a baseline for another domain, add matched architectures, genuinely disjoint evaluation and a constraint-sensitive numerical-budget curve.
