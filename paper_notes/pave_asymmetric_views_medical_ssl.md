# PAVE: Paired Asymmetric Views for Efficient and Unified Medical Image Representation Learning

## Basic info

* Title: PAVE: Paired Asymmetric Views for Efficient and Unified Medical Image Representation Learning
* Authors: Yiming Ma, Vicky Goh, Sebastien Ourselin and Michela Antonelli
* Year: 2026
* Venue / source: arXiv preprint, first submitted December 30, 2026
* Link: https://arxiv.org/abs/2612.49350
* Date surfaced: 2027-01-02
* Why selected in one sentence: Reuse spatially aligned teacher targets to combine efficient masked encoding with full-context dense supervision, then make cross-modality parameter sharing depend on network depth.

## Quick verdict

Highly relevant

Preserve for the self-supervision contract and the routing experiment, not as proof of a universal clinical model. The ablations separate crop removal, masked-token handling and overlap supervision, and the supplement exposes substantial unlabeled pretraining/evaluation overlap instead of pretending patient-disjoint supervised splits settle that question. Clean-cohort checks support relative gains, but the smallest patient-clean test is tiny and the encoder is still slice-based.

## One-paragraph overview

PAVE continues self-supervised adaptation of DINOv3 on medical images with two overlapping global crops. One student view drops masked patches before encoding and uses a small predictor to recover their teacher prototype distributions. The other student view retains full context and receives patch-level targets interpolated from the same teacher grid. This avoids local crops and avoids running another teacher solely for the overlap objective. For joint MRI, CT, ultrasound and X-ray adaptation, PAVE-MoE adds residual experts whose routing shifts from modality identity to token content across depth. The useful contribution is not inventing masking, distillation or MoE: it is a concrete allocation of computation and supervision, tested against controlled alternatives. Frozen probing shows broad gains, with important limits around training-data overlap and the meaning of “3D” evaluation.

## Model definition

### Inputs

Two overlapping global views from the same medical image or the same CT/MRI slice, plus validity masks for padding. The masked branch drops a block mask covering 10–50% of valid patches while preserving their original grid positions. Joint models know the modality; PAVE-MoE also uses MRI sequence identity for feature-wise modulation. SSL uses no clinical reports, segmentation labels or classification labels. CT/MRI volumes supply sampled 2D slices, not a native 3D input context to the transformer.

### Outputs

During adaptation, student heads predict image-level and patch-level prototype distributions. The masked branch uses a predictor after the encoder; the full-context patch head bypasses that predictor. After training, retain the EMA teacher encoder and discard SSL heads/predictor. It returns 768-dimensional global and spatial patch features for task-specific probes or fine-tuning. Volumetric probes stack independently encoded axial-slice features and predict voxel labels with a pointwise head; there is no learned cross-slice aggregation in the frozen-probe setup.

### Training objective (loss)

The student minimizes:

`L_PAVE = L_DINO + 0.5 L_masked + 0.125 L_overlap`.

- **Global distillation:** Symmetric cross-entropy between each student's global prediction and the opposite view's EMA-teacher target.
- **Masked prediction:** Cross-entropy against teacher patch prototype assignments at the masked locations; valid-pixel coverage weights the patches.
- **Full-context overlap:** Cross-entropy against bilinearly interpolated teacher prototype distributions at corresponding crop coordinates. Sample at most 128 eligible correspondences per view pair. Both patch objectives reuse the masked-view teacher target grid.

Sinkhorn normalization produces balanced teacher assignments. A separate clustering head learns assignments from detached teacher features; it is not an additional EMA copy. Joint adaptation averages modality-specific PAVE losses equally and normalizes assignments separately within modalities. All recipe comparisons disable KoLeo and Gram anchoring. This is prototype prediction, not pixel reconstruction or report contrastive learning.

### Architecture / parameterization

DINOv3 ViT-B is converted from patch size 16 to 8 using PI-resize; the trunk has 12 blocks, width 768 and four registers. The masked predictor is a six-layer width-384 transformer. PAVE-MoE retains the shared pretrained FFN and adds four low-rank SwiGLU experts, activating two per routed token. Blocks 1–4 route by modality, 5–8 by modality plus token content, and 9–12 by token content only. Modality-specific patch tokenizers and MRI FiLM handle input differences. Zero-initialized residual extensions preserve the initial backbone mapping. PAVE-MoE has 179.07M encoder parameters versus 85.64M for PAVE-Dense; the matched wide dense comparator has 178.90M.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

High-resolution medical adaptation makes the standard multi-crop recipe expensive, while simply masking or removing crops can damage dense representations. Joint adaptation also creates negative transfer: a dense shared PAVE model improves some modalities but lowers breast-lesion Dice relative to a dedicated ultrasound encoder. The paper addresses efficient dense SSL and controlled cross-modality sharing, not clinical decision-making itself.

### 2. What is the method?

Use an asymmetric pair: one computationally cheap masked student, one full-context student, and shared spatial teacher targets. Same-view prediction teaches missing context; pointwise cross-view alignment teaches features under the unmasked context available at inference. For joint learning, keep acquisition-specific routing early and allow content-driven sharing late. The schedule changes the computation: which two experts process a token really depends on modality/depth/content. There is no explicit symbolic anatomy, persistent memory or simulator state.

### 3. What is the method motivation?

A lightweight masked predictor can compensate for missing tokens without making the expensive encoder process them. That alone may leave the encoder less well trained under full context; the paired view supplies that missing supervision cheaply. Separately, early medical texture/contrast varies by acquisition modality, while later anatomical content can be shared. These are defensible inductive biases, but the routing analysis only partly validates the anatomical interpretation.

### 4. What data does it use?

The joint SSL pool contains **65 sampled sources**: 34 CT, 11 MRI, 16 ultrasound and four chest X-ray. These are not 65 guaranteed-independent patient cohorts; sources can reuse underlying collections. There are 64 public sources and one private prostate MRI cohort used only for SSL. Volume-level sampling prevents longer scans from dominating, and each sampled scan supplies up to eight eligible slices. All compared continued-SSL methods within a setting use the same pool and policy.

Downstream evaluation covers ACDC cardiac MRI, PI-CAI prostate MRI, AMOS22 and TotalSegmentator v2 CT, breast lesion segmentation, BUS-BRA malignancy classification, QaTa-COV19 infection segmentation and ChestMNIST classification. Supervised splits are patient-disjoint, **but that does not imply SSL/evaluation patient disjointness**; see question 9.

### 5. How is it evaluated?

Freeze the final EMA encoder and train pointwise segmentation or classification probes. Six of the eight tasks are segmentation and two are classification, reported with Dice or AUROC. All models share the patch-size conversion and matched adaptation conditions: 20,000 AdamW updates, effective batch 32 per modality. End-to-end fine-tuning is a separate reference/extension.

Architectural ablations remove local crops, change in-encoder masking to token dropping plus a predictor, and compare full-context versus masked-view overlap supervision. Routing ablations hold expert architecture approximately fixed while varying router inputs by depth. Resource measurements use matched ultrasound inputs on two RTX 5090 GPUs. Statistical differences use paired patient/image bootstrap procedures, not evidence that the full pretraining run was replicated across many random seeds.

### 6. What are the main results?

- **Single-modality mechanism:** Full PAVE versus the matched DINOv3 recipe raises PI-CAI Zone Dice from 89.79 to 91.10, AMOS22 from 64.86 to 67.62, breast segmentation from 83.41 to 84.27, and ChestMNIST AUROC from 76.05 to 79.68.
- **Training efficiency at 768×768:** Peak allocated memory per GPU falls from 24.56 to 9.82 GiB; median step time falls from 12.60 to 9.83 seconds. Removing local crops alone already reaches 10.20 GiB. The overlap objective adds about 0.16 GiB over token dropping without alignment and less than 0.5% step time. Do not attribute the entire 60% saving to overlap alignment.
- **Joint representation:** PAVE-MoE significantly beats the joint DINOv3 recipe on seven of eight tasks, including every segmentation task. AMOS22 is 67.97 versus 65.11 Dice; TotalSegmentator is 58.79 versus 55.04. ChestMNIST is 80.04 versus 80.15 AUROC, not an improvement.
- **Sharing versus capacity:** It beats the parameter-matched wide dense model on all four architectural ablation tasks while activating approximately 24% fewer parameters per spatial token. It uses 47.5% fewer total parameters than four separate 85.2M encoders, not fewer than one dense baseline.
- **Overlap-robust evidence:** Joint BreastUS-Clean Dice is 82.53 versus 79.06 for the joint recipe; the independent 141-image MontShen-Lung score is 95.11 versus 94.96. These relative improvements do not establish broad clinical utility.

All numbers are author-reported, not reproduced here.

### 7. What is actually novel?

The specific reuse of a spatial teacher grid for masked prototype prediction and full-context cross-view alignment, with explicit coordinate interpolation and no extra overlap teacher pass. The medical MoE contribution is the staged routing allocation and its controlled comparison to uniform modality/content routing and equal-total-parameter dense capacity. Prior work already supplies DINO distillation, masked prediction, cross-view alignment and experts; novelty should be framed as their particular supervision/computation contract, not creation of the ingredients.

### 8. What are the strengths?

The ablations reveal which ingredients change quality versus cost. Dense correspondences are retained rather than replaced by a pooled overlap statistic. Pointwise probes keep improvements attributable to the representation more than to a powerful downstream decoder. The matched wide model helps separate routing from merely adding parameters. The supplement explicitly audits hidden cross-cohort reuse, reports clean subsets and retains negative results such as ChestMNIST. Public implementation documentation covers training, probes, preprocessing and routing inspection.

### 9. What are the weaknesses, limitations, or red flags?

**Unlabeled overlap is substantial.** Through alternative public sources, SSL contains 1,664 of QaTa-COV19's 2,113 test images and images from 448 of its 474 test patients. Image-clean filtering leaves 449 images; additionally removing patients present in the relevant SSL source leaves only 45 images from 26 patients. The reported clean gains are positive, but those counts constrain confidence.

The BUS-BRA SSL pool also contains images from many eventual supervised test patients. A patient-unseen classification check retains 212 images from 146 patients; its PAVE-MoE gain over the recipe has a wide interval crossing zero. ChestMNIST-Clean retains 17,504 of 22,433 test images, and PAVE-MoE still does not beat the joint recipe there. “No supervised leakage” and “no unlabeled exposure” are different claims.

The DINOv3 comparison omits both KoLeo and Gram anchoring for all methods; it supports a controlled recipe comparison, not superiority over every tuned DINOv3 adaptation. Efficiency is measured at selected resolutions on one hardware setup and is not an inference-latency claim. Native 3D context is absent. Some headline volumetric comparisons change empty-mask scoring: TotalSegmentator fine-tuned Dice is 70.71 under the nonempty-mask protocol versus 88.99 under the SAT-style empty-mask convention. Those numbers must not be mixed.

Finally, 8/11 CT–MRI structures matching by deep routing similarity is suggestive, not proof of object-like anatomical modules. Main-text coordinate and flip controls help, but intervention on experts, routing robustness under pathology/site shift, and downstream clinical calibration remain open.

### 10. What challenges or open problems remain?

Native 3D modeling without losing the cost advantage; robust routing for unseen scanners, modalities and pathology; patient-clean external evaluation at meaningful scale; and separating global semantic quality from local segmentation gains. A four-modality identity router has no demonstrated principled behavior for a genuinely new acquisition family. Operational calibration and prospective clinical outcomes are not evaluated.

### 11. What future work naturally follows?

Repeat the view-design ablation on a frozen patient-clean corpus with matched wall-time budgets, multiple pretraining seeds and tuned regularization. Compare the current spatial overlap target against boundary-aware or uncertainty-weighted correspondences. Test a small cross-slice module at fixed compute, then measure whether the 2D efficiency advantage survives. For routing, fix total and active parameter counts separately; swap, remove or freeze expert paths and test cross-site/pathology transfer rather than only average anatomical similarity.

### 12. Why does this matter for cabbageland?

The reusable idea is a training interface, not another medical-model name: pair a cheap incomplete view with an inference-like complete view, preserve coordinate semantics, and share teacher work. The routing schedule is a concrete way to ask where specialization should end and abstraction should begin. This matters for medical/neuro representation learning and potentially other dense generative/perceptual systems, but transfer beyond this encoder is a hypothesis to test.

### 13. What ideas are steal-worthy?

1. **One target grid, multiple useful losses:** Reuse expensive teacher state when target coordinates can be transformed exactly enough.
2. **Move masking cost out of the encoder:** A small predictor can restore missing-token supervision without full masked-token attention.
3. **Train the feature consumer under full context too:** Efficient incomplete-view learning and inference-like supervision need not be the same branch.
4. **Control sharing by depth:** Compare modality-only, content-only and staged routing at fixed capacity rather than calling any expert model modular.
5. **Audit exposure separately from labels:** Match patients and source collections across SSL and downstream evaluation; keep clean-cohort absolute counts visible.

### 14. Final decision

Preserve as **Highly relevant** for asymmetric dense SSL and depth-dependent sharing. Use PAVE as a concrete architecture/ablation reference; do not cite it as native 3D reasoning, causal anatomical disentanglement or prospective clinical validation. The first experiment worth copying is the view/loss contract with patient-clean evaluation, before adding MoE complexity.

## Source and access notes

Based on the accessible [full paper PDF](https://arxiv.org/pdf/2612.49350): main formulation, methods, results and limitations, plus selected supplementary parameter/training specifications, regularization, efficiency, data inventory and overlap-robustness protocols/results. The entire routing-statistics appendix and every dataset description were not exhaustively audited. [Public code README](https://github.com/Yiming-M/PAVE) checked for implementation scope; it says model tensors and data are supplied separately. No checkpoint download, code execution, independent replication, abstract-only fallback or listening audio. [AlphaXiv](https://www.alphaxiv.org/abs/2612.49350) was checked only as a discovery supplement.
