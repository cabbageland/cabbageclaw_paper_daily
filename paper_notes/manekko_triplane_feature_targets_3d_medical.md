# Manekko: Training Small but Foundational 3D Medical Models by Mimicking Natural Vision Model Features

## Basic info

* Title: Manekko: Training Small but Foundational 3D Medical Models by Mimicking Natural Vision Model Features
* Authors: Puru Vaish, Michael Baumgartner, Tobias Heimann, Jelmer M. Wolterink, and Christoph Brune
* Year: 2026
* Venue / source: arXiv:2611.37538v1, submitted November 27, 2026; under review according to the listing
* Link: https://arxiv.org/abs/2611.37538
* Date surfaced: 2026-11-30
* Why selected in one sentence: A compact native 3D medical encoder learns from carefully normalized tri-plane natural-image features rather than inventing another volumetric self-supervision objective.

## Quick verdict

* Highly relevant

Preserve the supervision recipe and its ablations. The result is not merely that an image teacher transfers: tri-plane lifting, foreground-estimated normalization, and relational supervision make the transfer useful to a native 3D student. The medical-data and student-size efficiencies are real reported comparisons, but they do not account away the teacher's upstream pretraining, the trained decoder, or differences between student architectures.

## One-paragraph overview

Run a frozen 2D visual encoder over orthogonal slices of an unlabeled medical volume and turn its patch features into a common 3D target. Average the three planes, standardize channel statistics using a heuristic foreground estimated from global-to-patch affinities, and regress the target with a small volumetric transformer. Instead of forcing the student's global token to copy an incompatible collection of slice tokens, train its cosine relationship to patches to match a fused teacher affinity field. The student uses ordinary MSE losses, with no trainable projector or momentum encoder. At deployment it processes volumes directly and no longer needs slice-by-slice teacher inference. Evaluation distinguishes frozen-encoder decoder training from full task-specific fine-tuning.

## Model definition

### Inputs

A medical volume `x` with channels and 3D spatial dimensions. Default pretraining uses 192x192x192 crops, spatial rotations/flips/axis permutations and random-resized cropping; no intensity-augmented views, masking, or global-local teacher crops.

The reference encoder sees every axial, coronal, and sagittal slice after medical preprocessing, min-max/ImageNet normalization and replication to three channels. Slice resolution is chosen from the student's patch lattice, not simply the original voxel size. With an 8x8x8 student patch and a 192-cube crop, the lattice has 24 positions per axis, so a patch-14 teacher sees 336x336 slices.

### Outputs

The student emits 3D patch tokens `S` and a global token `s_cls`. Teacher patches are stacked and average-pooled along the slicing axis to this same lattice, then averaged across planes into `T`.

For each plane, choose the medoid of its observed slice class tokens and compute its cosine affinity to the lifted patch features. Average the three resulting fields into an affinity target `A`. The student predicts the corresponding field through `cos(s_cls, S(v))`; downstream outputs come from separately trained segmentation decoders or global-task readouts.

### Training objective (loss)

`L = mean_v ||S(v) - T_normalized(v)||_2^2 + mean_v (cos(s_cls,S(v)) - A(v))^2`.

The two terms have equal default weight. The teacher is frozen and the student directly matches its feature width, so no learned projection head is used.

Estimate per-channel teacher means/variances on positions whose affinity exceeds the midpoint of that volume's minimum/maximum affinity. Apply normalization to **all** target positions; the foreground mask changes statistics estimation, not which patches receive the loss. Track statistics with momentum annealed from 0.1 to zero over the first 10% of training, then freeze them so the target is stationary.

### Architecture / parameterization

Primus-S native 3D transformer, with 68.4M encoder parameters; the public README specifies 12 blocks, six attention heads, 384 channels and effective patch size 8 cubed. The default frozen teacher is NeCo on DINOv2 with registers, ViT-S/14.

Separate MRI-pretrained OM-Manekko and CT-pretrained PC-Manekko checkpoints use the same student family. Training uses AdamW, 30,000 steps, batch size 64 with gradient accumulation, and bf16 mixed precision. The paper reports 480 GPU-hours on eight NVIDIA L40s for a pretraining run; this includes using the reference in inference mode, not training that reference from scratch.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

More unlabeled medical scans do not necessarily create richer semantic supervision. Medical SSL learns from a narrower visual distribution than a natural-image foundation model; directly applying that model per slice, however, lacks native volumetric context and is expensive across a volume. The question is whether its dense feature organization can supervise an efficient 3D representation instead.

### 2. What is the method?

Construct aligned tri-plane feature targets, normalize their shifted medical-domain channel statistics without letting air/background dominate, and jointly regress dense features and global-to-patch affinities. The final 3D encoder sees the volume directly. Affinity supervision transfers spatial relationships rather than forcing a one-to-one identification between 2D slice-global and 3D volume-global tokens.

### 3. What is the method motivation?

Use the teacher's broader learned organization while letting the student acquire coherent volumetric context. Multiple planes expose different structures at a location. Channel normalization prevents the regression objective from being driven by large teacher activation scales; foreground-estimated statistics prevent empty regions from defining that normalization. The small affinity term gives the global token a useful spatial job.

### 4. What data does it use?

Pretrain separately on OpenMind's **113,880 brain MRI volumes from 34,132 subjects** and PanCancerCT's **21,802 CT volumes**. Counts are medical pretraining volumes, not a complete accounting of teacher data or independently sampled patients.

Segmentation uses all ten Medical Segmentation Decathlon tasks, Yale Brain Metastases, ISLES 2022, BraTS glioblastoma, ACDC and Prostate158, totaling 15 datasets. ACDC, Prostate158 and ISLES are developmental datasets for ablations/design; the other twelve are withheld from those decisions. Global tasks include ABIDE, STOIC COVID/severity, BraTS21 MGMT, ODELIA, IXI brain age and 3D-MIR retrieval.

### 5. How is it evaluated?

For segmentation, split each dataset into equal training/validation halves, using the same split across methods. Train a common UNETR decoder in nnU-Net for 150 epochs with either frozen encoder or full fine-tuning; report mean foreground Dice. These are supervised downstream evaluations, including the frozen regime, not zero-shot masks.

Controls include seven SSL objectives pretrained on the same OpenMind corpus, larger 3DINO and nnFoundation encoders, random initialization, and direct axial-slice/tri-plane teacher features. Global-task encoders remain frozen with task readouts, using AUROC, brain-age RMSE and retrieval mAP.

Supplement J pools paired case-level segmentation scores, compares aggregation rules, applies one-sided Wilcoxon tests with Holm correction and performs 1,000 paired case-bootstrap replicates per metric/regime. Pooling weights datasets by case count; it is not the same statistic as equal-weight dataset averaging in the main tables.

### 6. What are the main results?

- Across **15 segmentation datasets**, OM-Manekko averages **68.0 frozen / 73.1 fully fine-tuned DSC**, versus nnFoundation's **66.5 / 72.6**. The latter has 551M encoder parameters and 2.1M medical pretraining volumes; Manekko has 68.4M and about 114k. These are not equal-total-data or equal-architecture comparisons.
- Across **nine MRI datasets on the same medical pretraining data**, Manekko obtains **73.1 / 77.8**, versus MAE **72.0 / 75.6**.
- Brain-MRI-pretrained Manekko averages **60.2 frozen DSC on six CT tasks**, versus OpenMind MAE **48.5** and nnFoundation **55.7**. CT-pretrained PC-Manekko reaches **60.1** on these CT tasks; this is cross-modality representation transfer, not clinical diagnostic equivalence.
- The developmental ablation moves **70.7 axial-only -> 73.0 tri-plane -> 73.4 with affinity -> 75.8 with whole-volume normalization -> 77.2 with foreground statistics**. Removing affinity from the normalized foreground recipe gives **76.9**, so its dense-task contribution is much smaller than the geometry/normalization changes.
- Across seven teacher variants, natural-image Hummingbird mIoU correlates with developmental frozen Dice at **Pearson 0.94 / Spearman 1.00**. This is an observed small-family correlation, not a universal selection guarantee.
- Changing the downstream decoder from UNETR to last-layer Patch Decode moves developmental DSC from **77.2 to 55.8**. The representation score depends strongly on the readout's access to intermediate scales.

Global-task results are competitive rather than universally best: for example, nnFoundation is stronger on some ODELIA/MGMT comparisons. Do not convert a leading average segmentation score into dominance on every medical task.

### 7. What is actually novel?

Not feature distillation itself. The useful contribution is a simple, native-3D training signal from tri-plane natural-image features, foreground-normalized regression, and affinity rather than direct global-token matching. The teacher-selection experiment and separation of planar teacher use from learned volumetric student use are valuable supporting design studies.

### 8. What are the strengths?

Concrete objectives, a small deployable student, broad CT/MRI segmentation tests and same-medical-corpus controls. The component ablation identifies where most gains come from. The paper names its developmental datasets instead of pretending every benchmark was untouched. Direct teacher controls establish that training a native 3D student adds utility beyond simply averaging planar features. The public README exposes code, model-card links and inference details.

### 9. What are the weaknesses, limitations, or red flags?

- Same-data SSL encoders are Primus-M at 156M parameters, not an architecture-matched Primus-S control. Comparisons combine objective, architecture and size differences.
- The teacher's natural-image data/compute remain part of the system's lineage. “18x fewer medical volumes” does not mean 18x less total training data or compute.
- Frozen encoder still means a trainable decoder with intermediate features and 150 downstream epochs. Decoder choice has an effect much larger than the headline average gap.
- The foreground is an affinity heuristic, not an anatomical segmentation or pathology label. It changes normalization statistics; it does not ensure disease-relevant details are retained.
- The seven-teacher correlation and ablations use three developmental datasets. Extrapolation to larger teachers, other feature widths or new anatomy is unestablished; larger teachers were intractable for the authors.
- Pooled paired-case significance and case bootstrap stability assess those evaluated predictions, not variation across independent pretraining runs, hospital workflows or future patients. This note does not certify patient-level independence across every public pretraining/evaluation source.
- Strong dense segmentation features are not calibrated diagnostic confidence, rare-pathology sensitivity, prospective clinical utility, or mechanistic interpretability. PCA/affinity visualizations do not establish those stronger claims.

### 10. What challenges or open problems remain?

Preserving subtle pathology absent from the teacher's semantic vocabulary; testing acquisition/scanner shifts; disentangling architecture from the objective; and using larger or mismatched-width teachers without prohibitive slice inference. Background/foreground statistics may also shift for very small organs or unusual fields of view.

### 11. What future work naturally follows?

Run architecture-matched SSL and teacher-distillation controls at equal medical and total compute budgets. Vary the teacher, affinity mask and normalization under scanner/pathology shift; report lesion-size-sensitive endpoints. Test whether intermediate-layer or pathology-aware teacher targets improve the signals natural-image features neglect. Keep a genuinely new clinical cohort outside teacher selection and decoder tuning.

### 12. Why does this matter for cabbageland?

It is a reusable lesson about the quality of a training target, not merely model scaling. A structured supervisor can teach a compact model something a large pile of raw domain data does not easily reveal. The tri-plane lift also supplies a concrete 2D-to-3D interface worth comparing with more elaborate cross-modal fusion systems. It is neither a world model nor a causal anatomical representation by virtue of using 3D features.

### 13. What ideas are steal-worthy?

- Lift complementary observations onto a common lattice before distilling them.
- Transfer global-to-local relationships when token identities do not align across domains.
- Estimate normalization where meaningful signal lives; apply it consistently to the whole target.
- Freeze running target statistics early to avoid moving the regression target forever.
- Compare native student features against directly fused teacher features, not only weaker domain baselines.
- Audit representation, decoder, total prior data and development-set exposure separately.

### 14. Final decision

**Preserve; strong method/baseline reference for compact medical encoders.** The first replication should retain the simple two-MSE recipe and add an architecture-matched same-data baseline. Treat “foundational” as evidence of broad tested reuse, not a promise of comprehensive medical understanding.

## Source and access notes

Based on the acquired primary [PDF](https://arxiv.org/pdf/2611.37538), not abstract-only inspection. Read the main method, all main results/ablations/discussion, and selected supplementary training/compute, decoder, and pooled statistical procedures. Inspected the [public README](https://github.com/MIAGroupUT/Manekko), which lists MRI/CT model cards; no model-weight download, implementation, visual or reproduction audit. Results are author-reported. No listening audio.
