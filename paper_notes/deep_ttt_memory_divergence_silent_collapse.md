# Stability of deep test-time-training memories: divergence and silent collapse

## Basic info

* Title: Stability of deep test-time-training memories: divergence and silent collapse
* Authors: Joseph Léger; Amaury Planquart; Lai Xing Ng; Joo Hwee Lim; Christophe Jouffrais; Benoit R Cottereau; Qianli Xu
* Year: 2026
* Venue / source: arXiv:2612.29065v1, submitted December 17, 2026; manuscript labels itself ICLR 2027, not independently confirmed
* Link: https://arxiv.org/abs/2612.29065
* Date surfaced: 2026-12-20
* Why selected in one sentence: It separates finite state, diverse writes and actual long-stream storage, with controls showing that prediction loss can conceal failure of each memory interface.

## Quick verdict

* Highly relevant

Preserve the diagnostic design, not a claim that usq fixes deep memory. Bounding writes addresses growth; participation ratio exposes concentration; a content-specific storage test asks whether that concentration matters. The best limitation is also essential: a prediction model may not need its online writes, so reduced memory capacity need not damage its learned task.

**Read basis:** Full primary main text, selected appendices on state bounds/windowed forgetting, storage controls, community-model evaluation and implementation, plus the [public theory-core README](https://github.com/255212321/titans-theory). No independent proof checking, code execution or replication. Plots were read through extracted captions and surrounding text, not a visual artifact audit.

## One-paragraph overview

Titans-style memories store history in a neural network's weights and rewrite that network while reading a stream. The paper finds two distinct failures. Raw gradient-based writes can feed weight growth back into larger curvature and larger subsequent writes, producing non-finite state inside one forward pass even while normalized outputs hide the danger. Bounded writes remain finite in the tests, yet their state can concentrate into a few dominant singular directions. On a small video model, outer training switches off write momentum; exchanging just that gate restores write diversity, but not useful retention. After a long stream, the collapsed rule stores fewer newly written random key-value associations. A second, community implementation also collapses, but not through the same momentum channel. This is a useful account of interfaces and failure tests, not evidence that one replacement write rule universally improves downstream modeling.

## Model definition

### Inputs

A stream of token embeddings is projected into keys, values and queries. On the video testbed, EgoLife frames are PCA-compressed into 128-dimensional latents, grouped into 64-token clips, with an attention window of 20 and a prediction horizon of 24. Replay concatenates clips without resetting fast weights. The community model reads enwik8 characters in 512-token training windows. Storage probes write randomly reassociated token-derived keys and values after 6,400 real-stream tokens.

### Outputs

The fast memory returns a predicted value `M_W(q)` for a query. A normalized, gated readout contributes to the enclosing prediction network. The video system predicts future latent content; the language system predicts characters. Diagnostic outputs include fast-weight norms, gate values, state/write singular-value participation ratios and nearest-value retrieval of newly stored associations.

### Training objective (loss)

The inner memory loss is squared association error, `||M_W(k) - v||^2`. Gradients are evaluated at chunk-start weights and accumulated with momentum; chunk sizes are 8 tokens on the testbed and 128 on the community implementation. The testbed writes each token; the community implementation accumulates four tokens per write.

Slow weights, projections and gates are outer-trained for the enclosing prediction task. The community evaluation reports character negative log-likelihood in nats; the video task reports latent prediction loss. An explicit formula for that outer video loss was not specified in the inspected protocol, so do not silently substitute an assumed MSE. The paper's exact mathematical objective here is the inner associative loss; the different outer tasks are not one shared optimization target.

### Architecture / parameterization

The testbed has about .5M parameters and a two-layer memory `M_W(k) = W2 SiLU(W1 k)`, with 128x128 fast matrices. Three learned gates set momentum `eta`, forgetting `alpha` and write step `theta`. Schematically:

`S_t = eta_t S_(t-1) - sum_j grad l_j`

`W_t = (1 - alpha_t) W_(t-1) + U_t`

The raw rule uses `U = theta S`. The bounded unit rule writes `theta NS(S)`, where NS is a Newton-Schulz orthogonalization. The usq rule multiplies this by a saturating function of buffer norm. A raw-direction bounded control removes orthogonalization without removing the size cap. A restored-magnitude control does the opposite. These isolate magnitude and direction rather than treating the package as a single architecture change.

The community implementation has 20.3M parameters and four-layer GELU memories with additional normalization/capping choices. Two-layer curvature constants do not automatically certify this deeper implementation. The study's raw rule also puts the step after accumulation, whereas Titans puts it on each gradient; these coincide only for a constant step.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Fixed-size fast-weight memory has an appealing context-cost story, but continuous rewriting can make it explode or stop functioning as a useful store. Ordinary prediction loss may see neither. The question is which update properties prevent growth, which measurements expose concentration, and what storage capability is actually lost.

### 2. What is the method?

Separate three questions experimentally and mathematically:

1. **Boundedness:** compare raw, bounded and orthogonalized-but-unbounded writes. If every write has Frobenius norm at most `b` and forgetting is at least `alpha > 0`, state norm is bounded by `max(||W0||, b/alpha)`. This does not require a quadratic approximation.
2. **Concentration:** measure participation ratio `PR(W) = (sum s_i^2)^2 / sum s_i^4`. Swap one component of a collapsed checkpoint with its same-seed healthier twin; force momentum through a dose sweep.
3. **Storage:** after a long stream, write random key-value associations, retrieve against distractors, and subtract a control that received different associations. Compare fresh memory and momentum-buffer reset conditions.

The deep-curvature argument motivates the divergence test, but the state bound and functional tests are the more portable outputs.

### 3. What is the method motivation?

For linear associative memory with normalized keys, inner-loss curvature is fixed by the inputs. For a two-layer memory, one block's Gauss-Newton curvature scales with hidden-activation norm and the other with downstream weights. Growth can therefore amplify later writes. Meanwhile, the per-token gradient of each two-layer memory matrix is rank one: if learned momentum vanishes, orthogonalization cannot create directions absent from its input. Neither argument alone establishes the full nonlinear trajectory or downstream utility; the controls test those links.

### 4. What data does it use?

EgoLife egocentric video compressed by PCA and enwik8 character data. The core storage test uses random reassociations so a learned key-to-value shortcut cannot predict the answer without writing it. An additional synthetic associative-recall experiment tests a setting where local attention cannot see the distant key-value context; it is a separate task, not an end-task repair experiment on the video/language models.

### 5. How is it evaluated?

The testbed uses 2–8 seeds depending on the experiment, 10,000 main training steps and three long controls at 30,000. The raw step ladder has three seeds per scale and five at .03. The community model has three seeds and 4,000 steps. Replay freezes slow weights but keeps fast weights changing; collapse measurements inspect the same stream across checkpoints. Main storage uses 64 pairs after 6,400 tokens, with eight seeds, and retrieval above the never-written control.

Community character evaluation uses the same 64 validation windows of 512 characters, matched outer learning rates and separate write/read shutdown interventions. Its memory-free baseline is smaller, not compute- or parameter-matched. Repeated layer/sequence cases are not 36 independent model-training seeds.

### 6. What are the main results?

- Raw writes diverge in all nine runs at the three largest step scales; four of five die at .03. Restoring raw buffer magnitude after orthogonalization also diverges in all ten runs at scales at least .08. The tested bounded variants survive their replays.
- At 10,000 steps, all eight unit-rule state participation ratios end below 10, median 6. Six of eight usq runs remain above 20, median 30. Prediction losses are .651 versus .655 with overlapping ranges.
- Swapping only the healthier momentum-gate network raises write participation ratio from 1.5–3.6 to 60–68 in three paired hybrids. Other single-component swaps do not. **The hybrids' retention gain becomes negative:** more diverse writes are not by themselves a repair.
- At 10,000 steps after the long stream, net 64-pair recall is .024 for unit versus .076 for usq. Clearing the buffer leaves .024 versus .078. On fresh memories the later-training gap disappears. The 16-pair appendix test does not show stable significance.
- In the community implementation, 35 of 36 layer/sequence/seed cases end below participation ratio 3; the remaining case is 4.3. Fixing momentum during training does not prevent collapse.
- The usq community model averages about 1.44 nats/character versus the smaller memory-free control's 1.33. Turning writes off barely changes either memory model's loss. Their readout acts more like a static trained component than demonstrated online storage for this task.

All results are author-reported and unreplicated.

### 7. What is actually novel?

Not fast weights, gated associative regression, orthogonalized updates, participation ratios or the warning that perplexity can miss recall. The useful contribution is a deep-memory failure analysis combining magnitude-versus-direction controls, outer-learned gate interventions and a long-stream storage cost. The classical fixed-quadratic stability region is background; its existence is not a new global certificate for the nonlinear gated system.

### 8. What are the strengths?

The controls isolate plausible mechanisms rather than compare named packages. The never-written subtraction removes pre-existing predictive bias. Fresh-state and buffer-reset controls localize when storage degrades. A community implementation reproduces concentration without forcing the same causal explanation onto it. The paper explicitly reports negative repair results and a memory-free baseline that weakens the performance story.

### 9. What are the weaknesses, limitations, or red flags?

Scale and budget are limited, and losses are far from converged. The trained models do not impose the uniform forgetting floor needed by the simplest bound; measured positive cumulative forgetting on finite windows is not a guarantee for arbitrary future streams. Bounded weights imply neither contraction nor memory retention. Participation ratio is spectral concentration, not exact algebraic rank, information content or universally ordered storage capacity.

The community collapse has a different gate regime; momentum is a testbed mechanism, not the general explanation. One 30,000-step usq control also loses directions. Larger writes may aggregate enough token gradients to change the mechanism substantially. Task damage remains unresolved: a model may rationally bypass online storage when its objective does not require it.

The public repository was reachable, but its README describes a theory core and says the full testbed code/data will be released upon acceptance. Do not call the whole experimental pipeline independently reproducible from that alone. The README's provisional title differs from the arXiv title, and the manuscript's conference label does not establish a verified acceptance.

### 10. What challenges or open problems remain?

Why outer training preserves momentum under usq is unresolved; the magnitude-to-buffer coupling alone does not explain it. What causes community-model concentration, and when does it impair an actual learned task? Can monitoring detect functional loss without a full SVD? Can an update enforce useful retention as well as boundedness under distribution shift, longer streams and much larger chunks?

### 11. What future work naturally follows?

Train on tasks that demonstrably require distant, content-specific memory; include matched memory-free and explicit-retrieval baselines. Vary stream length, distribution shift and chunk aggregation independently. Evaluate a momentum or rank intervention both as a replay perturbation and after retraining the surrounding model. Enforce write/forgetting constraints explicitly if claiming a certificate, and report the capacity/recency cost. Test whether cheaper spectral estimates predict held-out storage utility rather than merely approximate the chosen collapse definition.

### 12. Why does this matter for cabbageland?

An explicit state is valuable only when its interface remains usable. This applies to world models and continual representations as much as language memory: an auxiliary tensor can stay numerically quiet while the surrounding network learns to ignore its intended function. The study provides a concrete way to test whether a memory is a store, a static feature transform or a failing module hidden behind normalization. It does not establish better physical modeling, control or long-horizon planning.

### 13. What ideas are steal-worthy?

- Monitor **norms, accumulated forgetting, write/state participation ratios and content-specific retrieval** separately.
- Keep an orthogonalized-but-unbounded control and a bounded-raw-direction control.
- Probe storage after a realistic long stream, not only from clean initialization; clear the buffer separately from resetting weights.
- Shut off writes and reads independently. A module's presence in the forward graph does not show that its online updates matter.
- Use one-component paired swaps, but score actual utility after the swap; restored rank is not a successful repair.
- Treat a bounded-state proof as exactly that. Add a separate functional acceptance test for whatever memory contract downstream work needs.

### 14. Final decision

**Preserve as a mechanism/evaluation note and a checklist for fast-weight-memory experiments.** Do not adopt usq as a proven general cure, use participation ratio as a sufficient capacity certificate, or claim downstream gains the experiments do not show. The next useful experiment must require online memory and test retention after long streams while holding the surrounding predictor and compute budget accountable.
