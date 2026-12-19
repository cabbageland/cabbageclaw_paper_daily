# Concept Erasure Is a Finite-Sample Problem: The In-Sample Illusion, and Sparse Autoencoders as a Label-Efficient Prior

## Basic info

* Title: Concept Erasure Is a Finite-Sample Problem: The In-Sample Illusion, and Sparse Autoencoders as a Label-Efficient Prior
* Authors: Arsalan Kaleem
* Year: 2026
* Venue / source: arXiv:2612.27328v1, preprint; an earlier analysis was submitted to AISTATS 2027 and withdrawn before a decision
* Link: https://arxiv.org/abs/2612.27328
* Date surfaced: 2026-12-19
* Why selected in one sentence: A clean evaluation failure explains below-chance leakage, while controlled dictionary-span interventions separate sample efficiency, residual readability and retained utility.

## Quick verdict

* Highly relevant

Preserve the evaluation lesson first and the SAE intervention second. Fitting an edit on a probe's combined train/test pool can make the two halves systematically disagree, so a fresh probe alone does not make the measurement held out. The decoder dictionary is a useful low-label prior in these experiments, but neither the projection nor a low linear-probe score establishes general concept removal or causal modularity.

## One-paragraph overview

The paper revisits an earlier comparison in which linear erasure appeared to remove gender information from language-model representations with below-chance probe accuracy. The eraser had seen the evaluation pool: removing its pooled class-mean difference leaves opposing residual mean differences in the two probe halves. With a separate edit-fitting set, erasure instead follows a substantial sample-size curve. The paper then compares deleting SAE latent activations with projecting out selected decoder-atom spans and combining that projection with LEACE. A dictionary can supply useful directions when labels are scarce, but its benefit depends on attribute salience and domain match; removing a very large amount of activation variance can still look cheap under one retained-task probe. The main contribution is a better decomposition of the evaluation, not a universal eraser.

## Model definition

### Inputs

Text examples, capped at 128 tokens, pass through a frozen Pythia-70M-deduped or Qwen2.5-0.5B language model. The representation is the mean of non-padding residual-stream token vectors after block 3 of 6 for Pythia, dimension 512, or block 15 of 24 for Qwen, dimension 896.

The binary attribute is gender and the retained label is profession, restricted to professor versus nurse on Bias in Bios. A templated synthetic corpus separates label and attribute vocabularies. The edit receives a fitting subset with attribute labels; leakage probes receive two different, disjoint subsets. SAE training uses unlabeled token activations, with its overlap with the erasure pool separately disclosed and tested.

### Outputs

- An edited representation of the same width.
- A fresh logistic or one-hidden-layer MLP probe's attribute prediction, used to measure residual leakage.
- A profession classifier's prediction, used for retention and biased-training/balanced-test utility.
- For the SAE, sparse latent activations and reconstructed token representations. The decoder atoms supply candidate intervention directions; the language-model weights are not retrained by the edit.

### Training objective (loss)

The pretrained language models remain frozen. The logistic attribute probe is fitted with standardized inputs and `C=1`; it is a regularized logistic classification problem. The MLP has one hidden layer of 256 units and early stopping. No end-to-end language-model generation objective is optimized here.

The paper specifies TopK SAE training settings, token counts, learning rate and eight epochs, but does not restate the exact scalar SAE training objective in the inspected main text/settings table. Do not infer undocumented auxiliary-loss coefficients. Its central intervention is not a new SAE-training loss.

LEACE is a closed-form linear edit that removes estimated attribute cross-covariance with minimal distortion under its formulation, here with covariance shrinkage of .01 toward a scaled identity. Mean-difference projection removes the fitted class-mean direction; INLP removes ten successive logistic-probe directions.

SAE trimming ranks decoder atoms using `abs(w^T d_i) * mean(z_i)`, where `w` is the fitted attribute probe, `d_i` is a unit-normalized decoder atom and `z_i` its activation. Subtract the selected latent contributions from each token, then pool. Mean latent activations make this exact without reprocessing tokens for every selected set.

The atom-span intervention orthonormalizes the top-k decoder directions into Q and applies

`x_edited = x - Q Q^T (x - mu_fit)`.

This removes the whole selected subspace, not just the coefficients the SAE assigned to its latents. The hybrid applies this projection and then fits LEACE on the projected fitting examples. Rank selection is a cost setting, not a learned guarantee: k=200 was chosen after inspecting a sweep.

### Architecture / parameterization

Frozen decoder-transformer features; TopK sparse autoencoders with width 4,096 for Pythia and 8,192 for Qwen, TopK=40; a linear orthogonal projection or closed-form LEACE edit; logistic classifiers and a small nonlinear probe. Three public SAEBench TopK dictionaries are additional Pythia controls. No symbolic module, explicit causal graph, world dynamics or generative unlearning component is introduced.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Determine what a concept-erasure result actually measures: fitting-sample cancellation, new-data linear unreadability, nonlinear unreadability, or a downstream classifier ceasing to exploit a shortcut. These are distinct claims. A second problem is whether an unlabeled dictionary reduces the labels needed to estimate an effective intervention.

### 2. What is the method?

Separate edit fitting, probe training and probe testing. Vary the number n of edit-fitting examples rather than reporting a single leakage score. Compare mean-difference projection, LEACE, ten-iteration INLP, per-token SAE trimming, ranked decoder-span projection and the span-plus-LEACE hybrid.

Use random subspaces, random decoder atoms, encoder spans, external dictionaries, label-free ranking and alternative unsupervised bases as controls. Compare leakage at matched retained-profession accuracy cost rather than only at matched rank. Add an MLP to test what a linear probe misses.

### 3. What is the method motivation?

For equal-sized, class-balanced halves A and B, write their class-mean differences as `Delta_A = Delta + e` and `Delta_B = Delta - e`. A projection P fitted to remove the pooled Delta leaves `P Delta_A = P e` and `P Delta_B = -P e`. A classifier trained on one half can therefore predict the other backwards. Below-chance leakage is not evidence that less than zero attribute information remains.

Separately, estimating a direction from very few labels is noisy in a high-dimensional representation. A useful pretrained decoder dictionary may already contain the relevant subspace, allowing labels to rank candidate directions instead of estimating a new direction from scratch. This predicts both low-label benefit and a dictionary-dependent performance floor.

### 4. What data does it use?

Bias in Bios is reduced to two professions and balanced over the four profession/gender cells. The available erasure pool has 3,008 examples, limited by male nurses. A separate balanced set of 1,500 biographies is the OOD utility test set and is not used for fitting. Leakage repetitions reserve 750 probe-training and 750 probe-test examples, leaving at most 1,508 to fit an edit.

The synthetic corpus has a 24,000-example pool, a counterfactual attribute-swapped OOD set, and 2,000 examples per probe split. Profession classifiers train on 3,000 examples with shortcut correlations .96, .98 or 1.

Own SAEs train on 364,675 Pythia or 375,221 Qwen tokens. On Bias in Bios, 1,817 of the 3,008 pool biographies occur in unlabeled SAE training, but none of the OOD set does. This is not three-way independence of the entire representation-learning pipeline. Unseen-biography tests and dictionaries trained on the Pile help check that text overlap alone does not explain the effect.

### 5. How is it evaluated?

Leakage curves use ten repetitions; OOD profession outcomes use five; MLP results use three. Most comparisons concern Pythia/Bias in Bios, Pythia/synthetic and Qwen/Bias in Bios. External SAEBench dictionaries provide another dictionary setting, not another independent clinical or language task.

Measure leakage versus n, leakage versus profession-retention cost, biased-training OOD utility, token versus pooled trimming, and linear versus nonlinear recovery. Relate leakage to residual Mahalanobis class separation. A plug-in Gaussian-style prediction uses moments estimated from the whole pool; that diagnostic is not an independent population oracle.

### 6. What are the main results?

- **Evaluation reversal:** Pythia/Bias in Bios LEACE leakage is .369 when fitted on the probe pool and .628 when fitted separately on 1,508 examples. The synthetic and Qwen pairs are .391/.537 and .402/.674.
- **Sample-size effect:** On Pythia/Bias in Bios, held-out LEACE leakage falls from .936 at n=50 to .628 at n=1,508; it does not reach chance in the real-text range.
- **Utility is different:** Pythia balanced-test profession accuracy after maximally biased classifier training rises from .647 unedited to .922 with LEACE fitted on 1,000 examples, while attribute leakage remains about .66. The shortcut's usefulness to that classifier disappears earlier than recoverable information.
- **Correct SAE application matters:** At k=200, per-token trimming gives Pythia/Bias in Bios leakage .833 versus .947 when a token-trained dictionary is incorrectly applied to pooled vectors. Trimming still plateaus and loses to adequately labeled linear erasure.
- **Dictionary prior:** At n=50, decoder-span projection gives .696 versus LEACE's .936, a level reached by LEACE at roughly 740 labels in this setting. The saving is much smaller with external dictionaries: .891 versus .936, corresponding to roughly 120 LEACE labels.
- **Matched cost:** Within one percentage point of profession-retention loss, decoder-span projection gives .804 and the hybrid .789 versus LEACE's .936 and the best tested INLP's .932. Random subspaces and random atoms of the same rank do not give comparable reductions.
- **Labels are not the whole story:** An unlabeled atom ranking gives .737 on Pythia/Bias in Bios at about 2.3 points of retention cost; on the synthetic corpus, label-free ranking stays around .99. Attribute salience strongly conditions the low-label result.
- **Nonlinear residue:** After LEACE on 20,000 synthetic examples, the linear probe scores .537 but the MLP .967. The hybrid lowers the MLP to .834, still far from removal.

These are author-reported means under specified probes and datasets, not reproduced measurements or privacy guarantees.

### 7. What is actually novel?

Not projection, LEACE, SAE feature deletion, or the fact that nonlinear information can survive linear erasure. Prior Select-and-Project already uses encoder-direction projections; earlier work already distinguishes fitted-sample from new-data erasure.

The useful contribution is the explicit pooled-half cancellation explanation, empirical held-out sample-size curves, and the tested role of decoder spans as low-label priors with encoder, random, cost and label-free controls. Its most general novelty is diagnostic precision, not a new foundation-model architecture. The paper openly corrects its own earlier protocol rather than presenting the old below-chance number as success.

### 8. What are the strengths?

The evaluation failure has a concrete mechanism rather than a vague leakage accusation. Multiple data splits, n sweeps, matched-cost curves, nonlinear probes and label-free controls test different interpretations of the result. The paper distinguishes decoder writing directions from encoder detection directions. It reports destructive side effects, weak dictionaries, retrospective k selection and the unequal unlabeled-data comparison instead of hiding them.

### 9. What are the weaknesses, limitations, or red flags?

- Two small models, one selected layer per model, one binary attribute and one profession pair. This is not a broad demonstration on distributed concepts or frontier language models.
- The main k=200 Pythia intervention removes 39% of representation dimensions and about 90% of activation variance. Losing only 2.5 profession-accuracy points does not show other useful behaviors survive.
- No reliable rule chooses k from the scarce labels alone. The reported operating point follows inspection of a sweep; a full curve is more defensible than a portable default.
- Pythia gender is unusually salient: an unlabeled dictionary ranking already captures much of the gain. Domain match and balanced SAE-training data are not disentangled.
- Alternative bases train on only 1,500 unlabeled documents, unlike the larger SAE token corpus. At 1,508 labels, five PCA directions reach .699 leakage at 1.8 points of cost, matching the SAE-span regime. This is not proof of SAE superiority under matched resources.
- Qwen dictionaries have 65–66% dead latents despite high explained variance; their trimming baseline may understate better dictionaries. High variance explained alone is not a sufficient dictionary audit.
- INLP is limited to ten iterations. Nonlinear probes use three repetitions and two n values, not an exhaustive adversary search.
- The plug-in leakage predictor reuses whole-pool moments and is optimistic for held-out parts. It is a useful descriptive check, not a certified population prediction.
- Projecting out probe-associated atoms does not establish that those atoms are causally independent concepts. Trimming and span projection are substantially different interventions.
- Representation-probe tests do not show that the original generative model cannot recover or use the attribute through other layers, tokens or contexts. No intervention is inserted into an end-to-end generation evaluation here.

### 10. What challenges or open problems remain?

Choose rank and retention budgets without looking at the eventual test curve. Separate dictionary-domain match from balanced-data supervision effects. Evaluate diffuse, weakly salient, multiclass or intersecting attributes, more layers and larger models. Determine what information survives under richer probes and what useful tasks are damaged beyond profession classification.

### 11. What future work naturally follows?

Match unlabeled data, compute and hyperparameter-selection budgets across SAE, PCA, ICA and other dictionaries. Use nested validation for rank selection and keep the final leakage test untouched. Train dictionaries on genuinely biased text, vary domain shift, and compare with stronger nonlinear erasers and tuned INLP.

For compositional models, test whether interventions preserve unrelated attributes, behavior and generation across contexts instead of relying on one retained classifier. Repeat across dictionary seeds and report the stability of selected spans, not merely the identity of individual atoms.

### 12. Why does this matter for cabbageland?

Explicit structure is attractive only when the evaluation demonstrates its promised function. The paper offers a compact test for false intervention success and a useful way to evaluate interpretable components without treating them as magic switches. The same separation applies to feature deletion, memory compression, domain adaptation and controllability experiments: what fit the edit, what tests residual information, and what measures retained behavior?

The dictionary-as-prior idea is adjacent architectural inspiration. A learned basis can constrain a low-data estimation problem without requiring every basis element to be a disentangled symbolic variable.

### 13. What ideas are steal-worthy?

1. Use three disjoint stages for intervention fitting, probe learning and final measurement; disclose unsupervised representation-training overlap separately.
2. Plot intervention sample-size curves. A closed-form edit is still a statistical estimate.
3. Treat below-chance recovery as a diagnostic requiring investigation, not automatic evidence of stronger erasure.
4. Compare residual readability, downstream shortcut use and retained utility as separate outputs.
5. Test a learned dictionary as a candidate subspace prior; include random atoms, encoder spans, label-free ranking and matched-resource alternate bases.
6. Show leakage–retention frontiers and cumulative variance removed. One retained task can conceal major destruction.
7. Fit a flexible residual correction after a structural prior, but retain nonlinear probes and external-domain tests that could falsify the claimed benefit.

### 14. Final decision

Preserve as an evaluation-and-intervention reference. The three-way split and pooled-half cancellation mechanism are immediately reusable. Decoder-span projection deserves a small controlled experiment when labels are scarce, not adoption as a universal erasure recipe. Require label-free, matched-cost and matched-unlabeled-data controls before claiming label efficiency or meaningful modularity.

Reading basis: accessible full paper main text and experimental-settings appendix, with public repository README as a consistency check. Figure captions and extracted surrounding text were read; plotted curves and implementation/results files were not independently audited or executed. No abstract-only fallback was needed. [PDF](https://arxiv.org/pdf/2612.27328) · [Repository](https://github.com/ArsalanKaleem/debiasability-curve).
