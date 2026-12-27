# Signal or Spurious? The Diagnostic Trade-off of Debiasing Medical Vision Foundation Models

## Basic info

* Title: Signal or Spurious? The Diagnostic Trade-off of Debiasing Medical Vision Foundation Models
* Authors: Ritvij Sharma
* Year: 2026
* Venue / source: arXiv:2612.41059v1, submitted December 24, 2026; preprint
* Link: https://arxiv.org/abs/2612.41059
* Date surfaced: 2026-12-27
* Why selected in one sentence: A matched, null-calibrated intervention tests whether demographic erasure removes a shortcut or disease information sharing the same feature directions.
* Version note: The arXiv listing uses the title above; the accessible PDF is headed “Signal or Spurious? The Apparent Cost of Debiasing Medical Vision Foundation Models.” Same identifier and author.
* Read basis: Full accessible main text, both tables, figure captions, discussion and conclusion; not an implementation replication or independent dataset audit. No public implementation was verified.

## Quick verdict

Highly relevant

Preserve the diagnostic design, not a universal conclusion that medical debiasing is free. The useful move is to remove the demographic–label association, repeat the representation intervention, and subtract a matched random-erasure control. The paper also supplies known-answer checks that expose its own finite resolution; its result is “no detectable overlap here,” not “aging and disease never share visual features.”

## One-paragraph overview

A medical encoder can represent age, use age to predict disease, and encode actual disease changes along age-related directions: these are different claims. This paper audits frozen retinal and chest X-ray features by fitting disease probes before and after demographic erasure. It repeats the comparison on diseased/healthy patients matched by age and, where feasible, sex, and subtracts erasure costs obtained from shuffled demographic labels. Large losses on the original cohorts mostly disappear under these controls. Synthetic confounding and planted-overlap experiments test which explanation the statistic detects. Small-data fine-tuning and nonlinear probes then show why neither unchanged disease AUC nor successful linear erasure certifies that demographic dependence has gone away.

## Model definition

### Inputs

Retinal fundus photographs or chest radiographs, with disease labels, patient identity, age and sex used for the audit. Frozen image encoders supply pooled intermediate features, primarily at two-thirds depth; other depths are checks. Retinal configurations are RETFound ViT-L/16, DINOv2-L and the released ResNet-50 Dual-IFM checkpoint. Chest configurations are RAD-DINO, DINOv2-B and DINOv2-L. These are six evaluated configurations, not six distinct model families.

The disease probe receives either the original feature or its erased version. The main projection removes orthonormalized training-fold mean-difference directions for sex and binary age at 60; LEACE with sex and continuous age is a second eraser. Matching changes the evaluated/trained population, not the encoder's input image.

### Outputs

The primary probe emits a disease score evaluated by AUC. Auxiliary demographic probes predict age, age at least 60, or sex; a one-hidden-layer MLP checks nonlinear recoverability. Sparse autoencoders provide patch-level units for a separate overlap/interpretability diagnostic, not the disease prediction pipeline.

### Training objective (loss)

The main disease head is L2-regularized logistic regression, fitted with patient-grouped five-fold cross-validation. Thus its objective is regularized logistic classification, not a new foundation-model pretraining loss. The encoder remains frozen in the primary audit; erasure directions are estimated within each training fold and the disease head is retrained after erasure.

An adaptation experiment fine-tunes RETFound's last four of 24 blocks, final norm and linear head with AdamW, fixed epochs and three seeds on PAPILA. The inspected text supplies optimizer/schedule details but does not explicitly specify its fine-tuning loss formula. It also gives top-k SAE dimensions but not a complete SAE objective; do not infer an implementation from that omission. No new encoder-pretraining objective is proposed.

### Architecture / parameterization

Pretrained ViT/ResNet image encoder plus a small disease probe; a linear feature projection or LEACE supplies the intervention. Matching, permutations and null subtraction are statistical procedures, not a learned causal model. Auxiliary top-k SAEs have 8,192 units with 48 active per patch. Their mixed disease/age units do not establish that disease classification requires demographic content.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

An AUC decrease after removing a protected attribute is often called a fairness–accuracy trade-off. That observation alone cannot distinguish exploiting a cohort's demographic prevalence from losing genuine disease evidence aligned with demographic features. The paper asks which explanation survives when demographics cease to predict disease in the audit population.

### 2. What is the method?

Fit a disease probe on original and erased features. Define erasure cost as AUC after erasure minus AUC before it, so harmful erasure is negative. Greedily pair positives without replacement to same-sex negatives within two years of age; an age-only variant omits sex. Refit and re-erase on the matched population with new patient-grouped folds.

Subtract the corresponding cost from erasing directions estimated with permuted demographic labels on the same matched data. The matched excess is therefore the actual matched cost minus the mean shuffled-demographic cost. The main matched analysis uses 20 shuffles and repeats across 20 matching seeds. Report the mean excess and how often it is negative. The stated overlap rule combines at least 18 negative matchings with an absolute mean excess of at least 0.001 AUC, but known-answer controls place practical resolution at approximately 0.005 AUC. The decision rule is not a guarantee of sensitivity below that resolution.

### 3. What is the method motivation?

If a predictor benefits from demographic prevalence, balancing that prevalence should remove the benefit. Genuine disease evidence occupying the erased directions could still matter after matching. But arbitrary erasure also loses information, so a matched random-demographic null is needed before treating any residual as biology. Repeating matchings checks dependence on which controls were selected; it is not independent replication across new cohorts.

### 4. What data does it use?

ODIR-5K contributes 6,713 fundus images from 3,358 patients, including 316 glaucoma eyes. PAPILA contributes 420 eyes, with 87 glaucoma and 333 healthy eyes, and has younger healthy controls. NIH ChestX-ray14 is reduced to one image per patient: cardiomegaly and effusion are contrasted with 8,000 No-Finding images, with 1,496 cardiomegaly and 3,033 effusion cases.

The headline table contains 12 model–dataset–disease settings. PAPILA yields only 79 age-matched pairs and is not jointly sex-matched. This exception matters when reading the general “age and sex matching” headline.

### 5. How is it evaluated?

Compare full-population erasure, age-matched erasure, joint age/sex matching where available, and shuffled-demographic nulls. Use patient-grouped cross-validation and patient-bootstrap intervals with 1,000 resamples. Check alternative feature depths, an MLP disease probe, LEACE, suspected-glaucoma exclusion, and cataract as an age-related disease whose prediction need not rely on age.

Known-answer experiments add age confounding, plant pure demographic shortcuts, or shift disease features along an age direction. These test the statistic's specificity and sensitivity instead of merely presenting plausible real-data interpretations. Fine-tuning, nonlinear attribute recovery and a small blinded clinician review provide separate diagnostics. Reported p-values are uncorrected.

### 6. What are the main results?

- Original erasure costs reach 0.090 AUC in PAPILA DINOv2, but no controlled residual exceeds the approximately 0.005-AUC resolution. This is a bounded negative finding, with the PAPILA matching exception above.
- Four residuals that survive age-only matching disappear after also matching sex: ODIR RETFound glaucoma and all three chest cardiomegaly configurations. Joint-matched excesses lie roughly between -0.001 and +0.001.
- Adding age confounding changes RETFound's full cost from -0.030 to -0.058 while matched excess stays near -0.006/-0.005. A planted overlap of 0.5 standard deviations produces -0.007 excess despite a much larger -0.125 full cost. Signal reconstruction from correlated features attenuates the test.
- In PAPILA adaptation, disease AUC is 0.827–0.837 versus 0.826 frozen, while healthy-eye score–age Spearman correlation rises from 0.26 to 0.47–0.50. Stable AUC does not mean stable demographic reliance.
- Linear erasure does not remove nonlinear recoverability: an age MLP reaches 0.715 after projection and 0.721 after LEACE versus 0.722 before erasure on RETFound ODIR features. LEACE's guarantee concerns linear readout, not all later consumers.

All numbers are author-reported; none were independently reproduced here.

### 7. What is actually novel?

The contribution is a frozen-feature audit combining matching, a demographic-shuffle erasure null and repeated-match excess statistics, supported by known-answer controls. It builds on shortcut testing and concept-erasure work; neither demographic matching nor linear erasure is newly invented here. Its best distinction is between attribute encoding, predictive reliance and irreducible task-signal overlap.

### 8. What are the strengths?

The controls can change the verdict rather than just decorate a preferred story. Age-only matching, no-null analysis and single matching each have concrete failure examples. Synthetic overlap checks quantify limited sensitivity. Patient grouping and training-fold erasure reduce obvious leakage. The adaptation experiment directly tests whether a reassuring headline metric misses a changing shortcut.

### 9. What are the weaknesses, limitations, or red flags?

Matching observed age and sex does not identify every causal path or control site, scanner, ethnicity or disease severity. It changes the target population and can discard difficult or unmatched patients. A refitted flexible probe can reconstruct erased signal from correlated directions, making a negative result insensitive to real overlap.

PAPILA is small and only age-matched. ODIR/NIH labels are text-derived; RAD-DINO pretraining includes NIH ChestX-ray14. Repeated matchings reuse the same patients. P-values are uncorrected; the fine-tuning recipe is singular and the clinical review has one reader. Binary age-direction removal leaves continuous-age information, and even continuous linear erasure leaves nonlinear information. The statistically supported scope is far narrower than “all accuracy lost to debiasing was dispensable biology-free signal.”

### 10. What challenges or open problems remain?

Detecting smaller overlaps without confounding generic information loss; maintaining enough matched cases across several attributes; separating demographic effects from acquisition/site effects; and testing erasure against the expressive class of the eventual downstream model. There is also a deployment question: population risk depends on which demographic–disease relationship actually changes, not only on the matched audit.

### 11. What future work naturally follows?

Repeat on genuinely held-out institutions and devices, with larger jointly matched cohorts and prespecified disease/severity strata. Stress-test changing disease prevalence, not just matched AUC. Compare nonlinear erasers against equally flexible disease and attribute probes, reporting task utility, recoverability and subgroup calibration separately. Include multiple adaptation recipes and independent readers. Calibrate power with a range of planted overlaps and report failure-to-detect explicitly.

### 12. Why does this matter for cabbageland?

The reusable lesson extends beyond fairness: a feature can be present, used and necessary under different conditions. World-model or representation claims should specify which of these is being tested. Removing a latent factor and watching a score fall is not enough; balance the association that made it convenient, retrain the consumer, and compare with an equally damaging null intervention. This is evaluation/interpretability work, not a new world model or a clinically validated diagnostic system.

### 13. What ideas are steal-worthy?

- Maintain separate measurements of factor recoverability, consumer reliance and task necessity.
- Audit the intervention again after balancing its nuisance–target association, with an explicit account of which population matching removes.
- Subtract a matched intervention null before assigning semantic meaning to a performance drop.
- Plant both a shortcut and real aligned signal to measure specificity and power before interpreting a negative result.
- Repeat shortcut diagnostics after adaptation even when ordinary task performance improves or stays unchanged.
- Match the diagnostic probe's capacity to the eventual feature consumer; a linear guarantee does not constrain an MLP.

### 14. Final decision

Keep as a compact evaluation-design reference. Use the matched/null/known-answer triad in future representation and medical-model audits, with explicit power and cohort limits. Do not cite it as proof that demographics carry no legitimate diagnostic information, that concept erasure eliminates bias, or that a model is ready for clinical deployment.
