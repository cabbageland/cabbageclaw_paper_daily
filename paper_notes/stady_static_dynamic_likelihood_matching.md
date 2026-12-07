# StaDy: Factorizing the World into Static and Dynamic via Likelihood Matching

## Basic info

* Title: StaDy: Factorizing the World into Static and Dynamic via Likelihood Matching
* Authors: Frank Fundel, Thomas Ressler-Antal, Malek Ben Alaya, Stefan Andreas Baumann, Björn Ommer
* Year: 2026
* Venue / source: arXiv preprint, 2612.07632v1, December 4, 2026
* Link: https://arxiv.org/abs/2612.07632
* Date surfaced: 2026-12-07
* Why selected in one sentence: An inspectable source-removed prediction penalty discourages endpoint copying without making a narrow latent bottleneck the only defense.

## Quick verdict

* Highly relevant

Preserve the gradient design and the evaluation distinction, not a claim of identified physical actions. StaDy gives a useful alternative to shrinking the latent until target copying becomes difficult: train a readout of what the latent reveals alone, then discourage its departure from an unconditional reference. Evidence supports a better capacity/leakage trade-off, with explicit failure cases and no demonstrated closed-loop or long-horizon guarantee.

**Reading basis:** Primary full text: main Sections 1-6 and Tables 1-7; Appendices B-C on scope/limitations, D architecture, E open-world protocol, G gradient ablations and I computational resources. Figure 9's unequal-checkpoint warning was checked. Code, every appendix detail and visual sample quality were not independently audited; results were not reproduced.

## One-paragraph overview

A latent-action encoder sees both the source and destination frame. Reconstruction therefore rewards a bad shortcut: store the destination instead of the change. StaDy trains a flow decoder under full, latent-only and unconditional conditioning, and asks whether a latent alone changes the decoder's target predictions. It penalizes that change while ordinary source-plus-latent reconstruction preserves useful transition information. Crucially, the regularizer updates the encoder through a fixed decoder, and latent-only reconstruction does not teach the encoder to disclose the target. Tests on oracle-factor shapes, facial motion and open-world videos show that larger latents can improve downstream motion representations without the same growth in appearance leakage. The claim is a practical regularization trade-off, not action identifiability or perfect static/dynamic factorization.

## Model definition

### Inputs

The inverse-dynamics encoder receives a frame pair, source x_s and target x_t. In the image-based setup, a frozen DINOv2-B embeds both frames; source patches, target patches and learned motion-query tokens enter a transformer. The generator receives a noisy interpolation x_tau, interpolation time tau, and optionally the source frame and inferred motion tokens. Conditioning dropout supplies latent-only and unconditional branches. The toy experiment instead embeds known appearance, target-pose and motion factors with MLPs, deliberately exposing a strong endpoint-copying route.

### Outputs

The encoder emits z=E_phi(x_s,x_t), a continuous motion-token representation. Query outputs are projected to 32 dimensions each; the face experiments vary total dimension from 32 to 2048, and the principal open-world comparison uses 96 versus 1536 dimensions. The generator predicts a pixel-space field reparameterized as a velocity. ODE integration generates a target frame; transferring z to a different source frame tests whether it represents motion rather than the original destination.

### Training objective (loss)

Sample Gaussian x_0 and use x_tau=(1-tau)x_0+tau*x_t. The flow-matching reconstruction objective is velocity MSE against x_t-x_0, conditioned on x_s and z, with the dropout branches trained alongside it.

The additional term is

`L_inv = E ||v_stop(theta)(x_tau,tau; z,no_source) - v_stop(theta)(x_tau,tau; no_z,no_source)||^2`.

Total loss is `L_rec + lambda*L_inv`. The regularizer freezes **decoder parameters**, not the derivative through its z input: it updates phi. Otherwise the decoder could minimize the difference by simply ignoring z. When source conditioning is dropped but z remains, reconstruction stops gradients into z, so that branch trains the decoder's critic without training the encoder to make standalone target prediction easier. Full reconstruction updates both encoder and decoder.

Despite the title, this is not direct likelihood matching via evaluated densities or a measured mutual-information penalty. Velocity agreement supplies a learned surrogate whose usefulness depends on critic accuracy, coverage and the competing reconstruction objective.

### Architecture / parameterization

A continuous latent-action encoder plus a pixel-space flow-matching transformer. Appendix D specifies a JiT-S generator with 12 blocks/width 384, and a same-size ViT-S motion encoder over frozen DINOv2-B patches when using images. Only motion-query outputs survive the encoder. The toy construction uses separately embedded oracle factors. No symbolic planner, persistent state memory, executable action grammar or downstream controller is introduced.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Prevent a relational latent from becoming a compressed destination image. A low reconstruction error cannot distinguish a reusable transition representation from target memorization. Tight bottlenecks suppress some leakage but can also remove the bandwidth needed for complex motion.

### 2. What is the method?

Train the same flow decoder to work with and without source/latent conditioning. Treat the difference between its latent-only and unconditional velocities at matched noisy inputs/times as a target-informativeness signal. Direct that penalty into the encoder only, while reconstruction with the source rewards useful dynamics. Evaluate by transferring the inferred latent to an unrelated source and probing what the latent reveals in isolation.

### 3. What is the method motivation?

A useful z should help predict x_t **with** x_s without becoming an unnecessary standalone description of x_t. These are different demands. The source-removed readout makes the shortcut visible, and gradient routing prevents the easiest fake solution—teaching the critic to ignore its input.

There is an important limit: if a genuine action predicts its endpoint, removing all endpoint information would remove useful action information too. Under the explicit assumption a=g(z) and finite mutual information, `I(z;x_t)=I(a;x_t)+I(z;x_t|a)`. The first term is an unavoidable floor, not evidence of leakage. Recovery of a only from (x_s,z) is insufficient; Appendix C gives an XOR counterexample. Reconstruction alone establishes neither form of action recovery.

### 4. What data does it use?

- Synthetic moving shapes with controlled appearance, pose and trajectories, allowing exact counterfactual motion-transfer targets.
- CelebV-HQ human-head videos; 1,997 transfers for the capacity comparison.
- An in-house internet-video corpus for open-world training; this read did not establish a reproducible public training set or its full composition.
- Held-out Koala videos: 2,000 transfer trials and a 5,000-clip target-feature-probe evaluation.
- SSv2, Jester, FineGym99 and Diving48 for frozen-latent action-recognition probes.

### 5. How is it evaluated?

The toy tests combine latent-only reconstruction probes with ground-truth motion transfer. Face tests jointly report landmark-displacement motion fidelity, ArcFace similarity to the driving target as leakage, and similarity to the recipient as identity preservation. Open-world tests use CoTracker displacement and DINOv2 appearance similarities, plus identical MLP target-feature probes. Attentive classification probes aggregate pairwise latents over action clips. Capacity and regularization sweeps, limited-data trials, endpoint-correlated action subsets and stop-gradient ablations test whether reduced copying merely destroys the representation.

These are useful complementary tests, not an exhaustive information audit. A probe's failure only bounds what that probe recovers; a similarity metric can miss leakage outside its embedding.

### 6. What are the main results?

- **Open-world 1536-D transfer:** LAM versus StaDy is 0.369 versus 0.360 motion fidelity, 0.085 versus 0.072 leakage, and 0.579 versus 0.681 recipient preservation. StaDy's case is better isolation/preservation, not winning motion fidelity at this setting.
- **Frozen-latent recognition at 1536-D:** SSv2 27.05% to 34.95%; Jester 80.89% to 84.18%; FineGym99 41.90% to 45.16%; Diving48 9.73% to 18.08%.
- **Target-feature accessibility:** DINOv2 target-probe similarity grows from 0.24 to 0.29 for LAM over the two capacities, versus 0.24 to 0.27 for StaDy at lambda=0.2. Leakage is reduced, not eliminated.
- **Human heads:** At 2048-D, lambda=0.5 raises motion fidelity from the unregularized 0.642 to 0.839 and preservation from 0.420 to 0.554. At 128-D, lambda=1 instead drives motion fidelity to 0.018: the regularization can break useful motion.
- **Gradient ablation:** Toy transfer L1 is 0.066 for the full method versus 0.076 without both stop-gradients, even though reconstruction L1 improves from 0.032 to 0.020. Better reconstruction can mean a worse reusable latent.

Numbers are author-reported. The principal tables provide point estimates; this note does not infer statistical significance from their gaps.

### 7. What is actually novel?

The specific latent-only/unconditional velocity-reference penalty and its gradient routing, combined with a capacity-scaling investigation. The paper explicitly acknowledges CLAW's earlier adversarial latent-only leakage control and standard classifier-free conditioning dropout. The advance is not discovering shortcut leakage, inventing continuous latent actions, or proving causal disentanglement. CLAW's own implementation/results were not independently inspected here.

### 8. What are the strengths?

The intervention is mechanically inspectable. Matched reconstruction/transfer tests expose the core shortcut; oracle targets, identity preservation, target probes and action recognition provide different views of the same failure. It reports endpoint-correlated dynamics and destructive overregularization rather than pretending all target information is bad. Open-world comparisons use a fixed lambda across the principal capacities/tasks, and the paper states where stronger independence claims fail.

### 9. What are the weaknesses, limitations, or red flags?

- A learned flow field is an imperfect critic. Agreement does not certify independence, action sufficiency or removal of every target-information pathway.
- The toy latent explicitly receives oracle factors; it isolates the regularizer but is not evidence of recovering those factors from pixels without supervision.
- Appearance embeddings and finite probes can miss shortcuts. Lower target predictiveness could also reflect lost legitimate endpoint information.
- The in-house training corpus limits reproducibility and data-overlap assessment.
- Appendix Figure 9 uses unregularized step 400k and regularized step 950k. Its heatmap is not a matched-checkpoint replacement for the main comparison.
- Compute is nontrivial: roughly 25,500 H200 GPU-hours across the full study, including about 20,000 for 30 open-world ablations. This is not the cost of one trained model.
- The method has no evaluated closed-loop control, robotic planning, long-horizon generation or explicit persistent world state.

### 10. What challenges or open problems remain?

Distinguishing harmful endpoint copying from endpoint information required by an action, occlusion reveal or exogenous event. Establishing stability when the same representation is rolled forward repeatedly. Measuring leakage without relying on one embedding/probe family. Choosing regularization strength as capacity and data distribution change. Showing that the learned latent is controllable, not just transferable between favorable frame pairs.

### 11. What future work naturally follows?

Run matched-compute/checkpoint comparisons against bottleneck and adversarial leakage controls on a public corpus. Evaluate several independent target probes, intervention-based appearance edits and explicit opening/closing/occlusion tasks. Add multi-step transfer and closed-loop planning tests with the same encoder. Sweep the trade-off between retained action information and standalone endpoint predictiveness, not only dimension or reconstruction loss. Test whether alternative generative critics recover the same benefit.

### 12. Why does this matter for cabbageland?

It offers a concrete test for compositionality: transfer a transition to a new source, then ask what the latent reveals after removing that source. The representation earns a relational interpretation only when those tests support it; calling a vector an action or world model does not supply structure. This is a good mechanism for video/world-model experiments precisely because it leaves the assumptions and failure cases visible.

### 13. What ideas are steal-worthy?

1. **A source-removed critic:** expose what a supposedly conditional/reusable channel can disclose alone.
2. **Gradient ownership as design:** train a critic to detect the shortcut without letting the regularizer teach it to become blind.
3. **Capacity as a stress test:** loosen the bottleneck deliberately and measure which information leaks, rather than celebrating a tiny code's apparent disentanglement.
4. **Joint scorecards:** report transfer fidelity, source preservation, leakage and downstream usefulness together. No single reconstruction score establishes the intended abstraction.
5. **Keep the information floor explicit:** useful behavior may legitimately imply properties of its endpoint.

### 14. Final decision

Keep as a highly relevant latent-action regularization note and an experimental-design reference. Try the source-removed readout/gradient scheme before assuming a bigger motion latent must be more entangled. Do not cite it as identified causal dynamics, a general independence certificate, persistent memory, or demonstrated planning improvement.
