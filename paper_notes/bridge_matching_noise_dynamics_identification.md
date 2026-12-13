# Which SDE Does Bridge Matching Learn from Time Series?

## Basic info

* Title: Which SDE Does Bridge Matching Learn from Time Series?
* Authors: Onno Pfohl, Hanna Großmann, Tim Jahn
* Year: 2026
* Venue / source: arXiv preprint, stat.ML, submitted December 10, 2026
* Link: https://arxiv.org/abs/2612.17252
* Date surfaced: 2026-12-13
* Why selected in one sentence: It shows why matching recorded transitions need not recover physical dynamics, and estimates bridge volatility with a separate, testable statistic.

## Quick verdict

* Highly relevant

Preserve for the distinction between observational fit and path-law identification. The useful contribution is a diagnosis plus a small statistical repair, not a new giant trajectory generator. Its exact recovery result is narrow: Gaussian transition structure is doing real work, and multiplicative noise prevents a blanket consistency claim.

## One-paragraph overview

Bridge matching trains a neural SDE without simulating it during training: sample Gaussian bridges between consecutive observations and regress a network onto their conditional drift. The catch is that the chosen bridge noise changes what dynamics this regression targets. Different noises can give the correct distribution at the next observed time yet the wrong drift, diffusion and between-observation variability; denser observations can amplify the drift mismatch rather than cure it. The paper estimates volatility separately from triples of consecutive observations: subtract the interpolation of the outer points from the middle point, divide its covariance by the irregular-time bridge factor, and fit a conditional Gaussian likelihood. Use that estimate to construct training bridges and to set sampling diffusion. Exact recovery holds for Brownian motion with drift; broader nonlinear dynamics, observation noise and informative measurement times need narrower claims.

## Model definition

### Inputs

The drift network receives the current bridge state, relative interval position alpha, interval length Delta, start time and a context of recent observations with their ages. Real-data experiments use ten observations, with padding flags. The volatility network receives context but not the intermediate bridge state or alpha. During volatility fitting, the current observation is replaced by its interpolation from neighboring observations; during drift training and generation, ordinary causal context is used.

### Outputs

The drift network predicts a state-space velocity vector. A separate positive volatility network predicts diagonal covariance per unit time in the implementation, using exponentiated log-variances. The analysis also allows full covariance. Sampling uses its matrix square root as the Brownian diffusion amplitude; covariance and amplitude are not interchangeable.

An auxiliary diffusion network appears in baseline variants. It predicts a scaled conditional second moment of the drift-regression residual and is not generally an estimator of physical volatility under misspecified bridge noise.

### Training objective (loss)

For neighboring observations x_k and x_(k+1), form a Gaussian bridge with mean `m_alpha = (1-alpha)x_k + alpha*x_(k+1)` and covariance `C_alpha = alpha*(1-alpha)*Delta*Gamma + rho^2*I`. Regress the drift network by squared error onto

`u_alpha(y) = (x_(k+1)-x_k)/Delta - alpha*Gamma*C_alpha^(-1)*(y-m_alpha)`.

Without endpoint inflation, this simplifies to `(x_(k+1)-y)/((1-alpha)*Delta)`. The paper uses small positive inflation to control the endpoint target's variance; uninflated uniform-time drift regression has infinite expected loss despite a bounded population minimizer.

Fit volatility first. For three times t_- < t_k < t_+, let m_hat be the linear interpolation of x_- and x_+ at t_k, `r = x_k-m_hat`, and `a = (t_+-t_k)*(t_k-t_-)/(t_+-t_-)`. Minimize

`E[log det Gamma_phi(c_hat) + r^T Gamma_phi(c_hat)^(-1) r / a]`.

For Brownian motion with constant drift and covariance rate Sigma, `r ~ N(0,a*Sigma)` independently of the outer observations. The drift cancels. This is a Gaussian composite likelihood; overlapping triples need not be independent. Fit Gamma_phi, freeze it, then train the drift with its bridge noise. Do not jointly minimize the drift loss over noise: that objective prefers vanishing noise rather than the correct physical volatility.

### Architecture / parameterization

Drift and volatility use MLPs with four hidden layers of 256 ReLU units. Volatility has diagonal log-variance outputs and context-only inputs. Its fit uses Adam, validation likelihood selection and up to 20,000 steps. The drift fit uses Adam, gradient clipping, an EMA and validation rollout scores. Euler–Maruyama generates trajectories; the volatility is frozen within each generated interval. “Simulation-free” describes construction of training targets, not generation or validation cost.

## Key questions this summary must address

### 1. What problem is the paper trying to solve?

Determine which SDE a bridge-matching objective actually identifies from irregularly observed trajectories. Reproducing distributions at recorded times does not establish correct instantaneous coefficients or a correct continuous-time path law. This matters when interpolations, physical interpretations or uncertainty between observations are the product.

### 2. What is the method?

First derive the population drift and residual-diffusion regressors under locally Gaussian transitions. A mismatch between bridge covariance Gamma and true covariance rate Sigma introduces a state-dependent correction to the drift. Then estimate Gamma from the likelihood of middle-point interpolation residuals, fit a state/context-dependent volatility network where needed, and use that same covariance for training bridges and sampling.

A subtle detail matters: conditioning on x_k lets the residual contaminate its own variance predictor. Conditioning on the interpolated state avoids this dependence for Brownian motion. The training statistic uses future observations, but the fitted network is evaluated from causal context at generation time.

### 3. What is the method motivation?

The drift-regression loss cannot select physical noise: making bridge states less noisy makes endpoint prediction easier. A middle point withheld from construction of its outer-point bridge provides a separate noise statistic. This replaces tuning to a weak endpoint metric with an explicitly scored stochastic component.

### 4. What data does it use?

Controlled Brownian motion with misspecified noise; two crossing Brownian modes requiring memory; one- and two-dimensional Black–Scholes/geometric Brownian data, including Euler-chain and exact-simulation checks. Real data include 1,104 West Pacific IBTrACS storms from 1980–2024 and 8,347 eligible PhysioNet 2012 ICU stays with jointly recorded heart rate and invasive mean arterial pressure. Train/validation/test are split by storm or stay, with training-only standardization. Prefix-conditioned real-data scoring retains 150 cyclone and 1,222 ICU test records after minimum-length filtering.

### 5. How is it evaluated?

Synthetic evaluation measures drift/diffusion error against known dynamics and energy distance on the full simulation grid, including times not supplied during training. Real evaluation scores 128 continuations after a five-observation prefix using conditional energy scores at recorded times; a variogram score tests increment structure. Noise variants share architecture, optimization budget, memory and inflation. Comparators include tuned fixed noise, pooled likelihood noise, per-triple plug-in noise, state-dependent likelihood noise, stochastic process diffusion and SDE matching. Main tables summarize five seeds.

### 6. What are the main results?

- Under locally Gaussian transitions, drift and volatility are correct throughout an interval if and only if bridge noise equals true volatility. With zero inflation, endpoint transitions can still be correct under wrong noise.
- With wrong fixed noise and no inflation, RMS drift error grows as `Delta^(-1/2)`. Trained Brownian networks track the prediction over three decades of density. Inflation bounds rather than eliminates mismatch and can itself bias chained transitions when noise is wrong.
- On 1D Black–Scholes, fixed-noise drift error rises from 35% to 51% to 89% across increasing observation density; learned state-dependent noise gives 11%, 5% and 2%. The learned variant has the lowest full-grid energy distance in five of six 1D/2D settings.
- In Table 1's scaled energy-distance units, fully observed 1D Black–Scholes gives 0.14 ± 0.31 for state-dependent noise versus 3.85 ± 0.72 for the selected fixed noise. Differences near the estimator's resolution should not be overinterpreted.
- Real-data results are competitive, not a sweep: cyclone CES is 0.425 ± 0.023 versus fixed-noise 0.434 ± 0.025; PhysioNet is 0.813 ± 0.002 versus 0.808 ± 0.001. Neither table establishes the real between-observation law.

All figures are author-reported, not reproduced here.

### 7. What is actually novel?

The combined characterization of how arbitrary bridge noise and endpoint inflation alter the learned drift, residual diffusion and path law, plus their connection to triple-based volatility fitting in this training pipeline. Brownian-bridge residual estimators have ecological/statistical precedents; the paper explicitly cites them. “Learn noise separately” is not new in isolation. The useful contribution is explaining precisely why this objective needs that estimate and why tempting alternatives fail.

### 8. What are the strengths?

The controlled examples make endpoint correctness and dynamic correctness disagree in a calculable way. The evaluation measures the missing property instead of only downstream forecasting. Noise-model comparisons isolate the changed component, and the discussion admits where real-data evidence is too weak to validate the theoretical target. A pooled constant estimate is also a cheap diagnostic before adding a state-dependent network.

### 9. What are the weaknesses, limitations, or red flags?

The exact theorem uses locally Gaussian transitions and an ideal population regressor. For multiplicative noise, even the correct local volatility can leave an order-one population drift error; a mean-zero error is not a vanished error. Broader neural-estimator and generated-path consistency remain open.

The basic residual model assumes noise-free measurements and observation times independent of paths. Independent measurement noise contributes `b*R` in addition to `a*Sigma`; on a regular grid it biases the naive covariance estimate upward by `3R/Delta`. Different triple spacings can separate the variance terms in the stated model, but this is not comprehensive validation on noisy clinical data.

Real clinical observation times can be informative. Synthetic full-grid model selection has ground-truth information unavailable on real trajectories. The learned volatility adds fitting work; avoiding a grid search does not mean a free model. Diagonal covariance and low-dimensional examples leave high-dimensional scaling unresolved.

### 10. What challenges or open problems remain?

Recover general nonlinear diffusion dynamics rather than only local variance; distinguish latent-process noise from sensor noise; model informative observation schedules; and estimate structured high-dimensional covariance without mistaking a single rank-one triple residual for a reliable local covariance. For non-Markov processes, context must retain enough history to identify the latent regime.

### 11. What future work naturally follows?

Use drift-aware or transformed-coordinate bridges for multiplicative noise, with checks that test coefficients as well as trajectories. Add controlled measurement noise and non-random observation times, and compare multi-spacing likelihoods. Evaluate at deliberately withheld intermediate times in dense real recordings. Match total compute and validation information across noise estimation, grid search and solver-based identification baselines.

### 12. Why does this matter for cabbageland?

A stochastic world model should earn its dynamics claim beyond matching sparse observations. This provides a concrete failure construction, an interpretable component to estimate and an evaluation axis for diffusion/flow-based scientific models. It is adjacent inspiration for action-conditioned models, not evidence about robot control: no actions or policy improvement are demonstrated here. In virtual-time generative transport, the reference path may legitimately be a design choice; physical-time identification is the narrower target of this critique.

### 13. What ideas are steal-worthy?

- Separate reference-process identification from the easier prediction loss when the latter cannot identify it.
- Build a checkable likelihood from a held-out point inside a local structure, not only from endpoint residuals.
- Report endpoint fit, between-observation law, quadratic variation and coefficient error as different properties.
- Keep drift, covariance rate and diffusion amplitude explicit in interfaces and units.
- Test pooled, per-sample and conditional estimates separately: unbiased component estimates need not remain correct inside nonlinear training targets.
- Check standardized bridge residuals and their dependence on spacing before trusting the volatility model.

### 14. Final decision

Preserve as a methodological reference and baseline-design tool for stochastic dynamics. Do not cite it as a general neural-SDE consistency theorem or as proof that sparse clinical trajectories reveal a unique physical model. Read scope: full primary main text and selected appendices on measurement noise, per-triple estimation, multiplicative noise, evaluation and implementation details; complete proofs and code were not independently audited.
