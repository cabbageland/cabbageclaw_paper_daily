# States Before Pixels: Large-scale Text-to-Video Generation in Representation Space

## Basic info

* Title: States Before Pixels: Large-scale Text-to-Video Generation in Representation Space
* Authors: Tianxing Wu, Yuanzheng Ci, Kaixin Ding, Xin Tao, Pengfei Wan, Ziwei Liu
* Year: 2026
* Venue / source: arXiv preprint, 2612.35523v1, submitted December 21, 2026
* Link: https://arxiv.org/abs/2612.35523
* Date surfaced: 2026-12-22
* Why selected in one sentence: A concrete semantic-state/rendering factorization with a useful geometry-by-prediction-target ablation and an explicit clean-condition versus generated-condition test.

## Quick verdict

* Highly relevant

Preserve the modeling interface and experimental controls, not the implied physics guarantee. WorldFlow generates video-encoder tokens before rendering VAE latents, and makes their normalized geometry part of the flow model. The mechanism is legible and the same-data continued-training baseline is useful, but this is expensive five-second text-to-video generation, not an action-conditioned simulator with verified state semantics.

**Read basis:** Full main text of the [PDF](https://arxiv.org/pdf/2612.35523), including objectives and principal tables; selected architecture/training, corruption and multimodal appendices. Public [repository README](https://github.com/KlingAIResearch/WorldFlow) and checkpoint links inspected; weights, execution, training data and video artifacts not independently audited. Results below are author-reported.

## One-paragraph overview

WorldFlow separates what a video is about from the details needed to display it. A text-conditioned diffusion transformer generates the dense final-layer tokens of frozen V-JEPA 2.1; another transformer then synthesizes LTX VAE latents from those tokens and text. Because each normalized V-JEPA token has near-fixed norm and zero channel mean, the first flow follows a centered hypersphere rather than interpolating through arbitrary Euclidean noise. A four-way geometry/prediction experiment supports spherical velocity prediction, while the renderer learns to tolerate imperfect state conditions through noise augmentation. The resulting interface can be re-rendered with changed appearance prompts or adapted to output depth, flow, segmentation and pose. Controlled results support useful structural improvements, but neither shared feature tokens nor plausible multimodal decodes establish a physically sufficient, causal world state.

## Model definition

### Inputs

- **State generator:** Noisy state tokens, flow time and text encoded by frozen Gemma-3-12B. The reference clip is 121 RGB frames at 768x448 and 24 fps. Its state target is encoded from 32 frames at 384x224 and 6 fps.
- **Renderer:** Noisy LTX VAE tokens, flow time, state tokens and a text prompt. Training conditions are encoded real-video states, later perturbed; inference conditions are generated states.
- Frozen V-JEPA 2.1 ViT-G and LTX VAE supply training targets. The V-JEPA encoder is not a required first-stage inference input when generating a clip from text.

### Outputs

- Stage one generates a 16x14x24 grid of 1,664-dimensional state tokens: 5,376 tokens, without an added post-encoder compression layer.
- Stage two generates the matching grid of 128-channel VAE latents; the frozen VAE decoder outputs RGB video.
- Separately adapted renderers output depth, optical flow, segmentation, DensePose and skeleton. These are generated visual modalities, not a symbolic scene graph or simulator state.

### Training objective (loss)

The factorization is p(state, video latent | text) = p(state | text) p(video latent | state, text).

**Stage one:** Sample uniform noise on the centered sphere by centering and normalizing Gaussian vectors. Time runs from clean data at zero to noise at one; the interpolation is a constant-speed spherical geodesic. Predict its tangent velocity, project the network output into the current token's tangent space, and minimize a token/channel-normalized squared velocity residual with the paper's Jacobi curvature weight, sinc-squared of the remaining geodesic angle. The logit-normal timestep distribution shifts toward high noise according to effective token dimension. This is flow matching, not a separately trained reward, dynamics or physical-constraint loss.

**Stage two:** Standard Euclidean flow matching on a linear clean-latent/Gaussian-noise path, using MSE against noise minus clean latent. Only VAE tokens are supervised; state tokens act as conditions. For the noise-augmented phase, add Gaussian corruption with per-video strength sampled up to .8, then re-center/re-normalize states. The corruption strength is not supplied to the renderer.

### Architecture / parameterization

Both stages initialize independently from the video path of LTX-2.3-22B-dev. Each has 48 transformer blocks of width 4,096. Stage one replaces input/output projections for the 1,664-channel target and trains the full video path, about 13.137B parameters. Stage two trains its state projection and self-attention, about 3.236B parameters, while other pretrained components stay frozen. These are trainable counts, not the full deployed pipeline size.

The renderer concatenates projected state and noisy VAE tokens for joint self-attention. RoPE uses common physical space/time coordinates, not blindly matching token indices. Text enters both stages through cross-attention. Sampling uses 30 steps per stage, spherical exponential-map updates for states and Euclidean updates for rendering, with classifier-free and spatiotemporal skip guidance. The audio path is disabled.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Reconstruction-oriented VAE latents preserve appearance but may be a poor interface for stable semantic structure and motion. Predictive video features organize objects and dynamics better but deliberately discard pixel details. Forcing either space to serve both roles produces a tradeoff; native video features also have millions of coordinates per clip and can be hard to generate with a default flow recipe.

### 2. What is the method?

Generate native V-JEPA states first, then render VAE latents. Use the state tokens' centered-sphere geometry for the first flow, and an ordinary appearance-oriented flow for the second. Train the renderer on corrupted as well as clean encoded states so it does not depend on a perfect upstream encoder at inference. Hold a sampled state fixed to change appearance; adapt the renderer for other modalities.

### 3. What is the method motivation?

Assign semantic organization and reconstruction detail to representations trained for those jobs. The similarity-map examples suggest that reconstruction-trained compression can weaken object associations in V-JEPA features. That motivates preserving this particular native feature interface; it is not evidence that every compression method necessarily destroys semantics.

The geometry intervention is more transferable: normalization changes the support of a representation. Check that a generative path and prediction target respect that support rather than treating ambient dimensionality alone as the culprit.

### 4. What data does it use?

An internal million-scale video corpus with detailed structured captions, restyled using Qwen3.6-35B-A3B. A 2,048-video validation split is separated at parent-video level. The dataset is not established as publicly reproducible here.

Multimodal renderers adapt on a random OpenUni subset using annotations generated by Depth Anything 2, SAM, DensePose, DWPose and RAFT. These teacher outputs are supervision, not independent physical ground truth. Pretrained V-JEPA, LTX and Gemma supply substantial prior knowledge.

### 5. How is it evaluated?

- FVD on the held-out corpus, with guidance disabled for the principal controlled comparison.
- VBench structural, temporal and appearance dimensions; each model uses its selected guidance settings.
- Released LTX-2.3 and a same-corpus, same-step continued-training baseline.
- Euclidean versus spherical flow crossed with velocity versus clean-endpoint prediction, plus an embedded low-dimensional toy experiment.
- Renderer conditioning removal, prompt changes and corruption robustness.
- Qualitative multimodal decoding and appearance-editing examples.

The matched comparison uses a 100k-step state generator and 70k-step renderer; the broader VBench leaderboard uses one million stage-one steps. Shared data and steps are welcome controls, not equal total compute or inference cost.

### 6. What are the main results?

At the matched 100k stage-one checkpoint (Table 1):

- FVD: **83.57**, versus **103.25** for continued-training LTX and **99.37** for the released backbone.
- Subject consistency: **92.10**, versus **90.76** for continued training.
- Background consistency: **94.94** versus **94.90**, essentially tied.
- Spatial relationship: **85.66** versus **84.03**.
- Aesthetic/imaging quality: **64.12/66.95**, versus **63.54/66.24** for continued training, but below the released backbone's **64.82/68.15**. Not every aspect improves.

Spherical velocity prediction has the lowest FVD at each evaluated checkpoint; Euclidean velocity prediction converges poorly, while Euclidean clean-endpoint prediction also restores effective training. Do not reduce this to “velocity always wins.”

Noise augmentation slightly worsens encoded-state FVD, **14.59 to 15.12**, but improves generated-state FVD, **85.36 to 83.57**. That explicitly tests the deployment interface, not just reconstruction.

The full-checkpoint VBench total/quality/semantic scores are **84.58/84.97/83.00**. These leaderboard comparisons are not a controlled claim of universal model superiority. Sampling costs about **3x** the single-stage baseline.

### 7. What is actually novel?

The useful contribution is the combination of native spatiotemporal V-JEPA token generation, a separate pretrained VAE-space renderer, and a crossed flow-geometry/prediction study at video scale. State/render factorization, representation autoencoders, cascaded generation, conditioning augmentation and Riemannian flow matching all have predecessors. The paper's first-at-scale claim was not independently established by an exhaustive literature audit.

### 8. What are the strengths?

The decomposition changes the computation and admits interventions: the state is sampled once and reused across renderings. The paper includes a continued-training baseline rather than comparing only against an untouched pretrained checkpoint. It tests upstream-generated versus encoder-produced renderer inputs, crosses two often-confounded design factors, and reports the substantial inference penalty plainly.

### 9. What are the weaknesses, limitations, or red flags?

- **State semantics:** Dense features are explicit as an interface, but objects, contacts, geometry and dynamics remain implicit inside them. No conservation, collision, causal-action or planning guarantee is shown.
- **Resolution language:** “Native” means no extra feature compression, not no input reduction: state encoding sees half spatial resolution and one frame in four.
- **Compute:** Two pretrained stages, extra renderer training and longer attention sequences confound any inference-efficiency story. Matched steps are not matched FLOPs.
- **Evidence:** Multimodal alignment/editing is predominantly qualitative; pseudo-label teachers and generative decoders can agree while being wrong. Five-second clips do not establish persistent long-horizon identity.
- **Condition removal:** Removing a condition can be out of distribution; low DINO similarity without state shows dependence, not complete semantic disentanglement. DINO is not a calibrated motion/physics metric.
- **Reproducibility:** Private video data, no independent runs here, and no audited seed-level uncertainty for the headline comparison.

### 10. What challenges or open problems remain?

Measure which relations actually survive the state/render boundary and which the renderer hallucinates. Test multimodal agreement against independent geometry/motion ground truth. Quantify longer-horizon drift, distribution shift and how much corruption augmentation covers real generator errors rather than isotropic noise alone. Establish whether the interface helps an actual consumer, such as action-conditioned prediction or planning.

### 11. What future work naturally follows?

A smaller matched-FLOP factorial study: native versus compressed tokens, spherical versus Euclidean path, prediction target and renderer capacity. Keep validation sources and total training budget fixed. Evaluate relations, identity after occlusion, motion and cross-render consistency in addition to aggregate FVD. Replace isotropic conditioning noise with sampled generator residuals. Test whether fewer state tokens or shared stage weights retain the benefit at lower latency.

### 12. Why does this matter for cabbageland?

It provides a concrete route to compositional generative media: choose structure once, render it several ways, and expose the boundary for intervention. It is also a warning against equating representation-space generation with a usable world simulator. Pair this architecture with [Closer is not always better](https://arxiv.org/abs/2612.35131): constant/persistence baselines, horizon discrimination and evaluation with the actual downstream reader are sensible next checks, not results established by WorldFlow itself.

### 13. What ideas are steal-worthy?

1. Factor a generative system around a reusable semantic interface instead of requiring one latent to be both a semantic planner and a pixel codec.
2. Cross geometry with prediction parameterization; do not declare a universal best target after testing one path.
3. Evaluate a decoder on generated upstream conditions as well as clean encoded conditions; report the gap.
4. Corrupt intermediate conditions without revealing the corruption level, then test realistic upstream residuals separately.
5. Align heterogeneous token streams by physical coordinates rather than sequence index.
6. Probe interface use through fixed-state rerendering and consumer-specific tasks, while keeping missing-condition distribution shift explicit.

### 14. Final decision

**Keep as a generative-interface and experimental-design reference.** The preservation value is the factorization, geometry study and deployment-condition control, not a new label for solved physics. Reproduction should first pin public artifacts and establish a compute-matched baseline. Do not treat multimodal plausibility or native feature generation as verified physical understanding.
