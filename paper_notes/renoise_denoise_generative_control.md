# Just Add Noise: Renoise-Denoise is a Universal Primitive for Generative Control

## Basic info

* Title: Just Add Noise: Renoise-Denoise is a Universal Primitive for Generative Control
* Authors: Emile Anand, Sarah Liaw, Richard Hoffmann, Jan van den Brand, Jacob Abernethy
* Year: 2026
* Venue / source: arXiv preprint, 2612.11776; surfaced in the December 9 announcement batch
* Link: https://arxiv.org/abs/2612.11776
* Date surfaced: 2026-12-09
* Why selected in one sentence: A minimal cross-modal revision baseline with explicit accuracy–faithfulness analysis and an essential demonstration that denoiser-call savings need not become runtime savings.

## Quick verdict

* Highly relevant

Preserve as a control framework and baseline, not as the invention of adding noise to an image. SDEdit and related editing/planning methods already establish that primitive; the useful additions are its shared cross-modal formulation, corruption-channel analysis and velocity-based strength selection. The idealized theorem and the practical selector have different guarantees, and the selector's overhead can erase the promised compute saving.

**Access and reading scope:** Based on accessible primary PDF full text, not abstract-only inspection. Inspected the main framework, theorem statement, image/video/text protocols and results, policy-steering setup and limitations; selected appendices on video metrics and selector costs, sequential text costs, simulated policy outcomes, and exact-model assumptions/selector construction. Not all proofs or supplementary experiments were audited. No code execution, reproduction, sample-image/video visual audit or real-robot validation was performed.

## One-paragraph overview

Given a finished sample and a changed condition, reuse the sample instead of discarding it. Partially corrupt it through the pretrained generator's own forward channel, then resume target-conditioned sampling from that noise level. The corruption strength trades preservation of the existing artifact against release of details incompatible with the new target. Gaussian noise covers the demonstrated continuous generators; token erasure covers masked diffusion language models. The analysis explains why progressively nested corruption reduces distributional mismatch, while an optional selector estimates the value of more corruption from source/target velocity disagreement. This is incremental generative control, not a learned scene decomposition, explicit physical simulator or guarantee that every old semantic constraint survives.

## Model definition

### Inputs

The controller receives a finished source sample x, a new condition c', a compatible pretrained generator/sampler, and a corruption strength s in [0,1]. The source condition c is also needed for the velocity-disagreement selector. Sample spaces include image/video latents, fixed-length text-token canvases and action-plan representations. Policy revision additionally conditions on current observations and the updated task; experiments use simulated Push-T and Lift disturbances.

### Outputs

A revised sample or action plan. The selector additionally returns a chosen strength. Corrupted action plans are internal sampling states, not actions executed directly on a robot.

### Training objective (loss)

**No controller training or new finetuning.** Existing flow/diffusion and masked-language checkpoints retain their original training. The flow formulation uses squared-error velocity regression against the interpolant's conditional velocity target; masked-language denoising predicts erased tokens. This note does not re-audit every backbone's original training recipe.

The control objective is conceptually A(s)+lambda F(s): A is KL divergence between the output law and the target conditional distribution; F is expected squared displacement from the source. That is an inference trade-off, not a new supervised loss. The practical selector replaces inaccessible quantities with velocity disagreement and a one-step clean-sample displacement estimate. CLIP, LPIPS and task success are experimental proxies, not this exact objective.

### Architecture / parameterization

A training-free corruption-and-resampling wrapper around FLUX.1-dev, LTX-Video, LLaDA-8B-Instruct and a pretrained diffusion policy. For the linear continuous path:

`x_s = (1-s)x + s epsilon`, with epsilon drawn from the compatible Gaussian prior.

Here flow time is `t=1-s`; s=0 keeps the source and s=1 regenerates. Text replaces each token with MASK with probability s, then samples the masked positions under the new instruction. Compatibility with the model's actual schedule/channel matters: this is not permission to inject arbitrary noise into arbitrary model states.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Update an existing generated artifact after its condition changes without losing everything that was already useful. Full regeneration can satisfy the new distribution while discarding source composition or plan continuity; doing nothing preserves the source while ignoring the new requirement. The paper makes this tension explicit.

### 2. What is the method?

Corrupt the completed sample to strength s and denoise under c'. Unlike a condition swap along a stored generation trajectory, this only needs the finished sample for a fixed-strength edit. A nested corruption family allows heavier corruption to be reached by further corrupting a lighter version.

The optional selector scans strengths along one shared noise draw. Each probe evaluates source- and target-conditioned velocities; squared disagreement estimates the marginal benefit of more corruption, while the target clean prediction estimates displacement. It stops after the approximate objective worsens for a prescribed number of probes and denoises from the best probed state. Each probe costs roughly two model calls. This is an estimated per-sample rule, not an oracle for semantic edit success.

### 3. What is the method motivation?

The target sampler was trained at noisy target marginals, not arbitrary lightly modified source samples. Adding corruption makes source and target noisy distributions harder to distinguish, reducing initialization mismatch. Too much corruption also erases useful source information. Using the model's own channel provides a principled middle ground rather than hand-editing hidden states.

### 4. What data does it use?

No new controller-training data. Evaluation includes 39 image prompt pairs spanning attribute, style, subject and scene changes; 45 primary video clips from 15 prompt pairs and three seeds; review-style/curated text seeds and 32 sequential text-update streams; and paired simulated robot-policy tests with 50 seeds per arm. These are modest evaluation sets, not broad deployment evidence.

### 5. How is it evaluated?

Image alignment uses CLIP, with success defined as greater similarity to the target prompt than the source prompt; faithfulness uses LPIPS. Video adds frame-level alignment, source distances and temporal metrics. Text uses style/sentiment classifiers, token F1, edit distance and fluency measures. Policy tests compare keeping the old plan, partial updates and full replanning after a disturbance, including fixed compute-budget settings.

Comparators include regeneration and trajectory-based condition swapping. Report calls and measured wall time separately, including source encoding, refinement and selection probes. The experiments do not establish state-of-the-art specialized image/video editing.

### 6. What are the main results?

- Images: s=0.94 yields 68% CLIP-defined edit success and LPIPS 0.45, versus regeneration's LPIPS 0.66. The adaptive image setting reports 78% success at mean s=0.95. Condition swapping can achieve **higher** target CLIP at matched LPIPS, by about 0.014 in the reported comparison, but requires source-trajectory information.
- Video: fixed s=0.975 gives CLIP-T 0.270 versus regeneration's 0.271; LPIPS 0.502 versus 0.670; six versus ten denoiser calls. Median measured time is 1.07 versus 1.09 seconds, so call savings do not imply a comparable speedup.
- Selection cost: at lambda=0.001, early-stopped video selection uses 15.2 total calls and 1.43 seconds, exceeding regeneration's ten calls/1.09 seconds. Full-grid selection is costlier still. Its alignment advantage over a faithfulness-matched fixed-strength mixture is small in the reported sweep, reaching 0.006 CLIP-T at one setting.
- Text: s=0.5 uses 37.3 mean calls and 1.99 median seconds, versus 5.59 seconds for source-visible regeneration. At full erasure, a sentiment score can worsen as generated content becomes unrelated: empirical semantic metrics need not follow the ideal KL monotonicity.
- Simulated Lift: a low-strength reaction matches full replanning's 42/50 successes using 21 rather than 100 reaction-plan calls. All later plans in this protocol are full replans; this is not an episode-wide 79% compute saving. At higher fixed budgets, full replanning is competitive or better. Small differences of a few successes are within the reported sampling noise.

### 7. What is actually novel?

The strongest novelty is formalizing one revision interface across continuous and discrete corruption channels, connecting corruption mismatch to the accuracy–faithfulness trade-off, and deriving a practical velocity-disagreement probe. The primitive itself is established. Cross-modal reuse is useful synthesis, not evidence that all modalities share the same semantic notion of preservation.

### 8. What are the strengths?

Minimal intervention; no extra controller training; compatible with finished artifacts rather than requiring inversion or stored trajectories. It exposes an interpretable control variable and includes experiments where the method is not uniformly best. The selector-cost disclosure is especially valuable for designing fair baselines.

### 9. What are the weaknesses, limitations, or red flags?

The accuracy theorem assumes an exact target marginal velocity with a measurable invertible flow map; the faithfulness bound additionally uses bounded velocity. Those assumptions are not verified for deployed checkpoints. Distributional KL is not a per-image edit guarantee, while squared latent movement is not a semantic constraint specification.

Global corruption offers no explicit protection for identities, object relations, rare facts, collision constraints or earlier edits. CLIP/classifier scores can accept superficially compliant outputs. Small curated prompt sets and simulator tasks limit external validity. Adaptive selection may spend more than regeneration, and denoiser-call counts omit substantial fixed costs. A source/target velocity selector also requires both conditions, even though fixed-strength resampling needs only the target and source artifact.

### 10. What challenges or open problems remain?

Quantify approximate-model error; preserve specified invariants rather than only perceptual proximity; characterize accumulated error under long update streams; select strengths cheaply without overfitting evaluation proxies. Temporal coherence and physical feasibility need separate tests: neither follows from noisy-marginal contraction.

### 11. What future work naturally follows?

Use explicit masks or structured state to restrict editable degrees of freedom. Compare a learned/amortized selector, a task verifier and fixed strengths under equal end-to-end compute. Evaluate long sequences where each update must preserve earlier accepted constraints, not merely remain close to the immediately previous output. Add out-of-distribution conditions and failed-verifier recovery.

### 12. Why does this matter for cabbageland?

This is a cheap baseline for controllable generation, diffusion-policy revision and iterative artifact improvement. It separates reuse of a pretrained generative prior from training another editor. Equally importantly, it supplies a concrete warning against calling lower NFE a deployment improvement without timing the entire loop.

### 13. What ideas are steal-worthy?

- Treat the completed artifact as reusable state and expose corruption strength as an explicit revision budget.
- Match the corruption channel to the generator's training path; use token erasure rather than forcing continuous interpolation onto text.
- Diagnose condition conflict using source/target velocity disagreement, but charge every probe to the budget.
- Compare methods along alignment–preservation–runtime frontiers, not at a single attractive sample or call count.
- In sequential tests, score retention of all previously accepted constraints and actual task feasibility, not only distance to the last artifact.

### 14. Final decision

Preserve as a **minimal generative-control baseline and evaluation lesson**. Use it before adding architectural machinery, and cite SDEdit/earlier partial-resampling work when framing novelty. Do not promote it into a world model, general semantic edit guarantee or real-robot safety method. The next useful experiment is an invariant-preserving update stream with fully charged selector and encoding costs.
