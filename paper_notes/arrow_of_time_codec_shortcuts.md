# Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead

## Basic info

* Title: Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead
* Authors: Jessica Bader, Mateusz Pach, Serge Belongie, Bartosz Zieliński, Dawid Rymarczyk
* Year: 2026
* Venue / source: arXiv preprint, 2612.17284v1; submitted December 10, 2026
* Link: https://arxiv.org/abs/2612.17284
* Date surfaced: 2026-12-11
* Why selected in one sentence: It separates semantic time direction from encoding direction with controlled interventions, exposing a cheap shortcut in a widely used world-model capability test.

## Quick verdict

* Highly relevant

Preserve as an evaluation-design reference, not as proof that video models understand no physics. The strongest evidence is that changing encoding direction changes predictions while depicted events stay fixed. The codec-free benchmark is useful, but a compressed-data-trained probe's poor raw-image transfer is not a complete measurement of its backbone's semantic capacity.

## One-paragraph overview

The paper audits arrow-of-time evaluation: distinguishing a video from its reversal. H.264, H.265 and VP9 compress frames asymmetrically, leaving position-dependent quality traces even after decoding. Those traces survive in frozen image/video embeddings. The authors then construct two complementary controls: COCOCHAOS has moving objects but no human-detectable semantic direction, whereas AoT Codec-Free contains irreversible events recorded as individual burst images. Forward/backward reencoding alters the predictions of trained probes and a frozen V-JEPA 2 prediction-error test without changing scene semantics. The result is a concrete nuisance intervention on a capability claim, rather than another aggregate world-model score.

## Model definition

This is an evaluation study, not a newly trained generative world model. Separate the learned probes from the frozen backbones and the nonlearned intervention pipeline.

### Inputs

- **Artifact probes:** Frozen embeddings of eight differently encoded versions of the same frame. Each version places that frame at a different distance from the encoding start. Features and measured quality targets are centered within the same original frame to remove shared content. For video encoders in this artifact experiment, inputs repeat the individual image rather than provide genuine motion.
- **AoT linear probe:** Pixels or frozen DINOv3, V-JEPA 2 or Qwen3-VL features from forward/reversed SSv2 videos during training; held-fixed probes then see original/lossless, forward-encoded and backward-encoded versions of evaluation clips.
- **Attentive probe:** V-JEPA 2 token features, pooled through a learned cross-attention query.
- **Violation of expectation:** Frozen V-JEPA 2 ViT-L context features from 16-frame clips, equivalent to eight tubelets. Context lengths range from two to six tubelets; the predictor forecasts the next two.

### Outputs

Artifact probes predict five quality statistics: PSNR, SSIM, block periodicity, Laplacian variance and high-frequency power. AoT probes output forward/backward classifications. The intrinsic predictor emits future feature predictions; their L1 distance from observed target features becomes a surprise score used to compare the two playback directions.

### Training objective (loss)

Artifact readouts use ridge regression: squared prediction error plus L2 regularization. Features are standardized, targets z-scored, and regularization selected with clip-grouped cross-validation. AoT linear readouts are logistic-regression classifiers; the inspected text names the estimator rather than giving a full loss/regularization specification. The attentive classifier is explicitly trained with cross-entropy. Violation-of-expectation evaluation trains no new model: L1 feature error is an evaluation score, not a new training objective. Original pretraining objectives differ across the frozen encoders and are not unified or retrained by this paper.

### Architecture / parameterization

Frozen image/video encoders plus small trained readouts. The attentive AoT probe uses one learned cross-attention query and a small MLP, around 13.7M parameters versus roughly 8K for the preceding V-JEPA 2 linear probe. Intrinsic prediction uses V-JEPA 2's existing predictor. Encoding interventions use ffmpeg, not a learned artifact generator.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Whether success on forward-versus-reversed video actually tests semantic temporal understanding. A model can instead learn the direction in which a codec stored the frames. Treating either source of evidence as “physics” makes capability attribution unreliable.

### 2. What is the method?

First trace the proposed nuisance through three levels: codec metadata, decoded pixel quality and frozen embeddings. I/P/B-frame dependencies need not distribute quality uniformly over time. Measure block periodicity, sharpness and fine detail, then test whether a ridge probe can rank differently compressed versions of identical content.

Next separate two variables experimentally. COCOCHAOS retains codec direction while suppressing human-obvious semantic direction. AoT-CF retains semantic direction while removing inter-frame encoding. Reencode clips in both directions and evaluate fixed classifiers and the frozen prediction-error test. Artifact accessibility shows a shortcut is available; decision changes under fixed-content reencoding show that the evaluated protocol actually uses it.

### 3. What is the method motivation?

An aggregate temporal score conflates scene information and acquisition artifacts. Removing one cue and changing another independently is more diagnostic than comparing unrelated models or adding a harder benchmark. Testing both probes and intrinsic prediction also prevents “no trained classifier” from becoming a false assurance against nuisance sensitivity.

### 4. What data does it use?

- **Xiph:** 100 raw-frame clips, 50 each from Elephant's Dream and Big Buck Bunny, lasting 2.7–10 seconds. Four encoding settings: H.264 default/CRF 23, H.264 CRF 35, H.265 and VP9. Where fitting is needed, train on one film and evaluate on the other.
- **Existing video datasets:** SSv2 for AoT-probe training/validation, AoT-PsyPhyBENCH for irreversible-event evaluation, and Kinetics-400/Ego10K for supporting quality-asymmetry checks.
- **COCOCHAOS:** 100 generated 72-frame clips, each with ten cut-out COCO objects following straight-line motions over a static background. Reversing such motion should not reveal a human-obvious physical arrow.
- **AoT-CF:** 100 irreversible-event videos recorded with iPhone burst mode at ten frames per second and retained as individual images. Events include gravity-driven motion and deformation.

“Codec-free” here means no inter-frame video compression. It does not mean raw sensor data or freedom from intra-frame JPEG and image-processing effects.

### 5. How is it evaluated?

Artifact-probe performance is pairwise quality ranking among eight versions of the same frame. Ridge regularization uses five-fold clip-grouped cross-validation; the supplement describes six seeds across film-swapped train/test directions and clip-level bootstrap confidence intervals. Those intervals describe test-unit sampling, not fully refitted training uncertainty.

AoT evaluation compares a fixed probe's decisions across encoding directions and datasets. The attentive version checks that a more expressive pooling rule does not remove the shortcut. V-JEPA 2 surprise tests whether predictor errors also respond to the intervention. Two ten-participant forced-choice studies validate the intended human properties of the new datasets.

### 6. What are the main results?

All numbers below are author-reported, not reproduced.

- COCOCHAOS human accuracy is **50.6%**, with 95% CI 47.5–53.7%; all AoT-CF participants score **100%**.
- Across tested codecs, **93.1%** of Xiph clips have more encoded bytes in the first half and **99.2%** more I-frames. Decoded quality asymmetry survives: **75.0%** have higher first-half PSNR. These are dataset/configuration statistics, not universal codec laws.
- A pixel-based SSv2-trained probe on H.264/35 COCOCHAOS gets **98%** with forward encoding versus **2%** with backward encoding, despite the intended absence of semantic direction.
- The attentive V-JEPA 2 probe on AoT-PPB shifts from **92%** with forward reencoding to **18%** with backward reencoding.
- On AoT-CF the attentive probe reaches **54%** without inter-frame coding versus **97%** when codec information is available. Linear-probe lossless results are **58%** for V-JEPA 2 and **57%** for Qwen3-VL.
- V-JEPA 2 violation-of-expectation also changes with encoding direction. Under ordinary “higher error means less plausible” scoring it can find reversed videos less surprising; choosing the opposite score sign does not remove nuisance dependence.

The controlled prediction flips matter more than the headline near-chance number.

### 7. What is actually novel?

Not the existence of compression artifacts, temporal shortcuts or the arrow-of-time task. The useful contribution is their systematic connection across pixels, embeddings, trained probes and intrinsic predictive residuals, plus paired controls separating encoding from semantic time direction. Earlier work had considered codec shortcuts but did not establish this broader pattern under these protocols.

### 8. What are the strengths?

- Holds scene content fixed while manipulating a proposed confound.
- Separates representation accessibility from downstream reliance.
- Uses complementary negative and positive semantic controls rather than one difficult dataset.
- Tests linear and attentive readouts, intermediate representations and intrinsic prediction.
- Documents codec settings, clip-grouped artifact-probe validation and human controls sufficiently to motivate a reproducible evaluation recipe.

### 9. What are the weaknesses, limitations, or red flags?

- Only 100 clips per new dataset and ten human participants; event and acquisition diversity are limited.
- The raw-burst versus compressed-SSv2 comparison includes distribution shift. It establishes that the evaluated readout is unreliable as a clean semantic test, not that every possible readout would fail.
- Human chance on COCOCHAOS does not prove the absence of all machine-detectable generation asymmetries. Paired reencoding remains the more focused causal test.
- “Codec-free” is narrowly defined; other camera/frame artifacts remain possible.
- The artifact ranking study uses repeated single images for video encoders. It tests quality information in embeddings, not motion understanding in that experiment.
- A changed VoE score can reflect sensitivity to input corruption without proving that the predictor's entire learned dynamics is a codec shortcut. Its semantic interpretation is contaminated, not exhaustively explained.
- The study does not train a codec-invariant world model, test closed-loop control or provide a comprehensive physical-reasoning benchmark.

### 10. What challenges or open problems remain?

How much temporal information is present but inaccessible to the chosen probe? Can content-preserving nuisance variation be made broad enough to cover real upload/transcoding pipelines? Does removing codec cues improve downstream prediction and control, or just change an evaluation score? A reliable test also needs to avoid replacing codec shortcuts with burst-camera or synthetic-generation shortcuts.

### 11. What future work naturally follows?

Train probes on crossed semantic/encoding conditions and hold out codecs, capture devices and event families. Compare compressed-trained, codec-randomized and inter-frame-free-trained probes on the same underlying scenes. Extend nuisance interventions to action-conditioned prediction and planning success, not only forward/reverse recognition. Check whether any invariant training method preserves useful fine detail rather than indiscriminately suppressing quality information.

### 12. Why does this matter for cabbageland?

JEPA-style latent prediction and video generation are tempting evidence for world models because the representations appear temporally structured. This paper gives a practical reason to demand an intervention before attaching a physical interpretation. It does not invalidate latent prediction; it improves the test of what latent prediction has learned.

### 13. What ideas are steal-worthy?

- **Cross the claimed factor with a nuisance:** semantic forward/backward by encoding forward/backward, rather than one correlated test split.
- **Use two complementary controls:** no semantic signal with nuisance present; semantic signal present with nuisance removed.
- **Audit the full attribution chain:** available in pixels, encoded in latents, exploited by the readout, reflected in the intrinsic score.
- **Keep readout and backbone verdicts separate:** a classifier's shortcut does not imply all useful information is absent.
- **Report counterfactual stability:** for the same event, how often does changing only storage history flip the decision?

These are proposed experiment-design takeaways, not additional results from this paper.

### 14. Final decision

Preserve. Add encoding-direction interventions to any arrow-of-time or predictive-surprise experiment used to justify physical understanding. Do not cite the paper as proving that video world models have no semantics, and do not reuse its near-chance numbers as architecture-independent capability ceilings.

**Access and verification:** Read the primary [PDF](https://arxiv.org/pdf/2612.17284), full main text and selected supplement covering Xiph, encoding, ridge validation and human-study setup. The [code repository](https://github.com/gmum/aot-cheat) landing page returned HTTP 200 on 2026-12-11. Code, weights, videos and numerical results were not independently reproduced; this is a critical reading note, not a replication report.
