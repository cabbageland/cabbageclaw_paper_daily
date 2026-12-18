# Joint Discrete Diffusion

## Basic info

* Title: Joint Discrete Diffusion
* Authors: Andreas Bjerregaard; Ole Winther
* Year: 2026
* Venue / source: arXiv:2612.29437v1; manuscript labeled ICLR 2027, acceptance status not independently checked
* Link: https://arxiv.org/abs/2612.29437
* Date surfaced: 2026-12-18
* Why selected in one sentence: A tiny exactly sampled dependency model improves parallel diffusion decoding, with unusually useful controls separating joint sampling, better marginals and training-objective effects.

## Quick verdict

* Highly relevant

Preserve the mechanism and its ablations. This is explicit structure that earns its cost: a low-rank chain couples nearby token choices between expensive backbone calls, and reveal-all supervision gives that coupling a learning signal. It is not a new long-range reasoning architecture, and the math/code results do not come from the tiny frozen-head setting alone.

## One-paragraph overview

Diffusion language models can predict several individually plausible tokens that are incompatible when sampled independently. JoDD keeps a pretrained backbone's token probabilities and adds positive, low-rank compatibility factors between neighboring positions, defining a linear-chain conditional random field. The factorization makes full-vocabulary normalization, marginalization and joint sampling tractable. Its other important change is the loss: instead of scoring a small randomly revealed subset, score the complete missing sequence, so training cannot largely ignore pairwise dependence. A fitted head can then coordinate parallel reveals at different inference budgets. Four frozen-backbone experiments show better externally scored continuations with about half the calls, while exact-marginal, matched-adapter and continued-training controls test which parts of that improvement actually require dependence.

## Model definition

### Inputs

A length-L corrupted token sequence z; the corresponding frozen backbone's clean-token probabilities and final hidden states; and frozen output-embedding rows for vocabulary tokens. In absorbing-mask models, observed tokens are clamped and U(z) indexes missing positions. For Duo's uniform corruption, every position remains potentially corrupted and the observed token supplies likelihood evidence rather than a hard clamp. Prefix-conditioned text experiments use 32-token prefixes and 256-token continuations; the main head training uses 128- or 256-token sequences depending on backbone.

### Outputs

A normalized conditional joint distribution over clean tokens, its exact subset or single-token marginals when requested, and exact joint samples from that CRF. A decoder chooses which sampled positions to commit. The head does not directly emit a whole new autoregressive program or a global semantic plan.

### Training objective (loss)

For absorbing masking, choose the missing count m uniformly from 1 through L, mask a random subset U of that size, then minimize

`E_x [ (1/L) sum_m E_U [ -(1/m) log p_theta(x_U | z) ] ]`.

This is the reveal-all conditional joint NLL, averaged per masked token. Already visible tokens are clamped. The numerator is the clean sequence's unnormalized CRF weight; the denominator is the partition function. Thus an update needs one partition-function dynamic-programming pass rather than separate full and subset partitions.

The motivation is supervision frequency: when a reverse step reveals each missing token with probability r, singles are scored with probability r and a pair together with probability r². At small r, correct marginals can hide incorrect dependence. Full-joint KL controls subset-marginal KL, but this does not mean the finite-capacity optimum recovers every conditional perfectly.

Duo instead samples the corruption level uniformly over the stated interval and scores the full clean sequence per token. Frozen-head training uses AdamW; the separate math/code/text configuration jointly trains a rank-64 head and LoRA adapters, with original backbone weights fixed.

### Architecture / parameterization

`p_theta(x | z) = (1/Z) product_i u_i(x_i;z) product_i K_i(x_i,x_(i+1);z)`.

Each pair factor is

`K_i(c,d;z) = 1 + rho * eta_i(z) * sum_a A_a(c) B_a(d)`.

A and B are nonnegative ReLU features of unit-normalized frozen output embeddings. Their learned projections are shared over positions and cacheable across calls. A positive scalar gate eta_i comes from the local backbone hidden state. Rank rho=16 gives a rank-17 factorization including the constant channel, adding 71,874–135,234 parameters across the four frozen backbones.

Dynamic programming costs `O(L * |V| * (rho+1))`, linear in vocabulary size for fixed rank, rather than quadratic in vocabulary size. Exact forward-filtering/backward-sampling draws the chain; selected positions can then be revealed. Clamped tokens split absorbing-mask chains into independent masked runs. Full-vocabulary exactness refers to this parameterized distribution, not the unknown true language distribution.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Recover generation quality when diffusion language decoders reveal many tokens per expensive backbone evaluation. Independent per-position draws lose compatibility even when each token marginal is reasonable. Simply reducing the number revealed per step forfeits throughput.

### 2. What is the method?

Attach the low-rank CRF to existing token predictions, train its full missing-sequence likelihood, and sample jointly before committing a subset. Keep backbone and decoding schedules fixed in the main text comparisons. Separately test a stronger shared rank-64 head plus LoRA for confidence-based math/code decoding.

The head supplies cheap local correction between backbone evaluations; subsequent backbone calls still recompute global contextual information.

### 3. What is the method motivation?

There are two distinct bottlenecks: the factorized output cannot represent the needed joint, and a small-reveal loss barely penalizes errors in that joint. Fixing only expressivity is insufficient if dependencies almost never receive simultaneous supervision. Exact inference also makes the hypothesis testable: break dependence while holding the model's exact marginals constant.

### 4. What data does it use?

The four frozen-backbone heads train on FineWeb, hash-deduplicated against evaluation splits. Their main continuation evaluation uses 1,024 held-out texts with 32-token prefixes and 256-token continuations. The matched-exposure SDLLM-MDLM controls use 24,576 updates and identical data/corruptions.

The shared math/code/text model also uses intermediate states from native math/code generations. Evaluation covers all 1,319 GSM8K problems and 498 MBPP problems after excluding two identified train/test duplicates. The exact full data-production pipeline was not independently audited.

### 5. How is it evaluated?

- Quality/runtime frontiers on iLLaDA-8B, Dream-7B, SDLLM-MDLM-1.7B and SDLLM-Duo-1.7B.
- GPT-2-large NLL per token and Qwen2.5-7B NLL per UTF-8 byte as external text scores.
- Warmed-up batch-eight throughput on one LUMI MI250X card, with paired prompt bootstrap intervals for scores.
- Joint draws versus independent draws from the same head's exact marginals.
- A matched-size factorized adapter and competing coupled heads, plus temperature sweeps matching corpus unigram entropy.
- Continued ELBO versus reveal-all training from identical starting weights, examples and corruptions.
- GSM8K final-answer accuracy and MBPP test passing with up to 1,024 generated tokens.
- A blinded human study: 16 reviewers, 320 total comparisons, first 60 words of paired continuations; ties count as half a win.
- Locality probes through mutual information and the effect of revealing a correct nearby token.

### 6. What are the main results?

At half the native denoising calls, JoDD improves both external text scores on all four frozen backbones, with 1.84–1.91× measured throughput and about 5–9% extra computation per step. For iLLaDA, Qwen NLL falls from 1.069 at 32 native calls to .977 at 16 JoDD calls.

On matched-training SDLLM-MDLM at 16 steps, Qwen NLL is 1.223 for the factorized adapter, 1.107 for independent exact CRF marginals and 1.056 for joint samples. Better marginals account for substantial benefit; coordination adds a separate, measurable benefit. The matched-size adapter alone does not explain the result.

Continued reveal-all training reduces four-step Qwen NLL by .11–.14 nats/byte across two starting heads versus continued ELBO training, and improves validation NELBO as well. A small-reveal scoring rule can even rank Native ahead of a head with substantially better full-joint NLL.

The separate LoRA/shared-head configuration reaches GSM8K 83.12% versus finetuned Native's 83.09%, in 4.84 versus 5.96 seconds; MBPP is 51.94% versus 51.20%, in 2.07 versus 2.51 seconds. Treat these as frontier operating points, not significant accuracy wins.

Human preference is 79% against comparable-runtime finetuned Native and 69% against a 1.7× slower Native. Only roughly 21–22 comparisons inform each pair; a 3.2× slower Native is preferred over JoDD. These are not evidence of an unlimited quality advantage.

### 7. What is actually novel?

Not CRFs, low-rank sequence models, or coupling non-autoregressive token outputs in isolation. The useful combination is contextual nonnegative low-rank full-vocabulary CRF inference, an objective that directly supervises the missing-token joint, and controls showing practical benefit beyond improved marginals or extra adapter capacity. Prior comparisons include CRFs with approximate inference, copula samplers, CoDD and tensor-train diffusion.

The paper's broad priority claims should not be repeated without an independent literature audit.

### 8. What are the strengths?

Expressivity, optimization and sampling are tested separately. The exact-marginal ablation is especially valuable because it removes one claimed capability without changing the marginals. Four backbones include both absorbing and uniform corruption. Matched exposure/capacity and entropy controls address plausible alternative explanations. The locality diagnostic gives a restrained division of labor between head and backbone instead of treating every gain as general reasoning.

### 9. What are the weaknesses, limitations, or red flags?

- Evaluator likelihood is a proxy; matching corpus unigram entropy does not match semantic diversity, factuality or long-context quality.
- Human judgments are small and limited to short excerpts; pairwise intervals do not make 320 comparisons 320 independent reviewers.
- Text throughput is hardware-, batch-, implementation- and budget-dependent. It is not automatically interactive latency or a total-compute improvement after training.
- Math/code changes both adaptation and head capacity; do not attach those results to the frozen 100k-parameter recipe.
- Dependence is highly local: about 1 bit adjacent and .007 bits at distance three in the analyzed iLLaDA head. Short independent blocks preserve nearly all the gain.
- Fixed rank and chain adjacency limit output-level interactions. Exact inference cannot repair an incorrect backbone conditional or recover absent information.
- The ELBO derivation assumes the reveal distribution reads mask patterns rather than token values. Confidence-dependent inference rules are not automatically covered by that same derivation.
- Only selected appendix settings were inspected. Formal proofs, kernels, data deduplication and checkpoints were not independently verified or reproduced.

### 10. What challenges or open problems remain?

Determine where coordination stops paying: larger batches, longer contexts, subword boundaries, different languages, instruction following, structured code and stronger backbones. Establish robustness of semantic diversity and correctness rather than only evaluator NLL. Understand when a low-rank adjacency model is sufficient and when the head needs another graph without losing tractability.

### 11. What future work naturally follows?

Compare equal-runtime and equal-total-training-compute frontiers; benchmark batch-one and memory costs. Test sparse long-range factors, adaptive block boundaries and dependency graphs while retaining exact or controlled inference. Run harder long-form human evaluations and task tests. Vary reveal size during training to map when joint expressivity becomes identifiable, instead of treating one reveal-all objective as universally optimal.

### 12. Why does this matter for cabbageland?

It is a portable design pattern: separate the expensive global predictor from a small explicit compatibility mechanism, train the latter at the dependency scale that matters, and isolate its causal contribution. This is relevant to compositional generation and structured decoder design. Extension to image/video/world-model outputs is inspiration, not a result established here.

### 13. What ideas are steal-worthy?

1. **Dependency-preserving ablation:** Compare joint and independent draws from identical exact marginals.
2. **Supervision-frequency audit:** Count how often a training target actually observes the interaction the new module is supposed to learn.
3. **Cheap local structure, expensive global refresh:** Use measured locality to allocate computation instead of forcing every mechanism into one backbone pass.
4. **One head, multiple budgets:** Decouple dependency learning from the inference schedule, then evaluate a frontier rather than one flattering step count.
5. **Keep the negative control:** A matched-size adapter, matched training exposure and entropy sweep belong in the experiment from the beginning.

### 14. Final decision

Preserve; high relevance for tractable structured generation and experimental design. Read the main objective, exact-marginal comparison and locality sections first. Reproduction priority is moderate until there is a concrete diffusion-language experiment to attach it to; do not turn a local decoder improvement into a generic world-model proposal.

## Access and inspection record

Based on the accessible primary PDF's full main text and selected appendix training, sampling and human-evaluation settings, not an abstract-only summary. The public [repository README](https://github.com/yhsure/joint-discrete-diffusion) was reachable and inspected; its code and proof artifacts were not executed. All numerical results are author-reported and unreplicated. No listening audio was generated or required.
