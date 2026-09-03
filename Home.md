# Football Copilot Wiki

Football Copilot is a personal AI and machine-learning project exploring how football data, predictive modelling and conversational AI can be combined into a practical analytics application.

The project is being developed from first principles as a learning exercise in applied AI/ML, with an emphasis on understanding the underlying architecture and modelling decisions rather than simply connecting pre-built services.

The current focus is Premier League match prediction and the prospective evaluation of those predictions during the 2026/27 season.

---

## What Football Copilot combines

Football Copilot currently brings together:

- historical football match data
- feature engineering
- Poisson regression models
- expected-goal estimates
- 1X2 match probabilities
- exact-score probabilities
- promoted-team cold-start handling
- historical walk-forward validation
- live prospective model evaluation
- benchmark comparison
- local LLM inference using Ollama
- deterministic analytics tools
- a Streamlit conversational interface

The prediction model and conversational AI layer are deliberately separated.

The football model generates the underlying quantitative predictions. The AI layer allows those predictions and other football analytics to be explored conversationally.

---

# 2026/27 Live Experiment

The 2026/27 Premier League season is being used as a prospective test of the current production model, Model 2.

The key principle is simple:

> Predictions are frozen before results are known and evaluated afterwards.

This is important because historical backtesting alone can give an overly optimistic view of a model.

Prospective testing provides a more realistic measure of how the model behaves on genuinely unseen future matches.

---

## Model 2 historical benchmark

Before the live experiment, Model 2 demonstrated historical walk-forward performance of approximately:

- 52.7% 1X2 accuracy
- 0.993 Log Loss
- 0.593 Brier Score

Model 2 was therefore selected as the frozen production baseline for the live experiment.

The model is not being retrospectively changed to improve already-observed Gameweek results.

---

## Gameweek 1

The first ten live predictions produced:

- 10 matches
- 5 correct 1X2 predictions
- 50.0% accuracy
- 1.0212 Log Loss
- 0.6109 Brier Score
- 0 exact scores
- 1 actual draw
- 0 predicted draws

A notable behaviour was also identified.

Eight of the ten fixtures had **1-1 as the model's modal exact scoreline**, despite none of the matches actually finishing 1-1.

Simple historical-frequency and home-win baselines outperformed Model 2 during GW1, although the Gameweek contained an unusually high seven home victories.

No model changes were made.

---

## Gameweek 2

The second ten live predictions produced:

- 10 matches
- 5 correct 1X2 predictions
- 50.0% accuracy
- 1.0615 Log Loss
- 0.6378 Brier Score
- 2 exact scores
- 3 actual draws
- 0 predicted draws

Unlike GW1, Model 2 beat the simple historical-frequency and majority-class baselines during GW2.

The unusual scoreline behaviour nevertheless continued.

Eight of the ten predictions again had **1-1 as their modal exact scoreline**.

---

## Position after two Gameweeks

After 20 prospective fixtures:

- 10 correct 1X2 predictions
- 50.0% cumulative accuracy
- 1.0414 cumulative Log Loss
- 0.6243 cumulative Brier Score
- 2 exact scores
- 4 actual draws
- 0 predicted draws
- 16 modal 1-1 predictions
- 2 actual 1-1 results

The sample remains too small to justify changing the official model.

However, the combination of:

- 16/20 modal 1-1 predictions
- 2/20 actual 1-1 results
- 0/20 predicted 1X2 draws
- 4/20 actual draws

provided a clear modelling question that could be investigated against a much larger historical sample.

This triggered the first challenger experiment.

---

# Model Development & Experiments

The live experiment is not being used to tune Model 2 after every Gameweek.

Instead, unusual behaviours observed prospectively are used to generate hypotheses.

Those hypotheses can then be tested independently against historical unseen data before any challenger is considered for live shadow deployment.

The process is:

**Observe → Hypothesise → Test → Evaluate → Decide**

This preserves the integrity of the frozen live experiment while allowing model development to continue.

---

## Model 2 - Frozen Baseline

Model 2 remains the official production prediction model.

It uses engineered features covering areas including:

- recent team performance
- longer-term form
- venue-specific form
- season-to-date performance
- attacking and defensive performance
- relative team strength

Separate Poisson regression models estimate expected home and away goals.

Those expected goals are converted into an independent Poisson score probability matrix.

The score matrix is then aggregated into:

- Home probability
- Draw probability
- Away probability

The highest of these three probabilities becomes the predicted 1X2 outcome.

Separately, the individual score cell with the highest probability becomes the modal exact scoreline.

This distinction became particularly important during the Model 3A investigation.

---

# Why Model 3A Was Investigated

The first 20 live predictions exposed an apparent contradiction.

Model 2 frequently selected 1-1 as the single most likely exact score while never selecting Draw as the most likely overall 1X2 outcome.

This is mathematically possible because the two predictions are calculated differently.

A modal scoreline considers one individual score cell.

A 1X2 prediction aggregates many scorelines.

For example, 1-1 can be the single most likely score while the combined probability of all home-win scorelines is greater than the combined probability of all draw scorelines.

Nevertheless, the scale of the behaviour warranted investigation.

---

# Model 3A - Dixon-Coles

## Hypothesis

The hypothesis was:

> Model 2's independent Poisson formulation may inadequately represent dependence between home and away scoring in low-scoring football matches. A Dixon-Coles adjustment may improve the scoreline distribution and draw probability calibration without sacrificing overall probability quality.

Dixon-Coles was relevant because it adjusts probabilities associated with four low-scoring results:

- 0-0
- 1-0
- 0-1
- 1-1

---

## Controlled experiment

Rather than creating a completely different model, Model 3A was deliberately designed as a controlled challenger.

The architecture was:

**Model 2 features**

↓

**Model 2 home and away Poisson regressors**

↓

**Home xG + Away xG**

↓

**Independent Poisson probability matrix = Model 2**

↓

**Dixon-Coles correction = Model 3A**

↓

**H / D / A probabilities + modal score**

This meant Model 2 and Model 3A used exactly the same expected-goal estimates.

The only experimental change was the Dixon-Coles probability correction.

This allowed the hypothesis to be tested without simultaneously changing feature engineering, expected-goal modelling or the live production model.

---

# Model 3A Historical Test

Model 3A was evaluated using walk-forward testing.

For each test season, only earlier seasons were available for training.

The evaluation covered:

| Test Season | Training Seasons |
|---|---|
| 2023/24 | 2021/22 + 2022/23 |
| 2024/25 | 2021/22 to 2023/24 |
| 2025/26 | 2021/22 to 2024/25 |

This produced **1,100 unseen historical test matches**.

The Dixon-Coles rho parameter was also estimated from training data only.

The fitted values were:

| Test Season | Rho |
|---|---:|
| 2023/24 | 0.03331 |
| 2024/25 | 0.01572 |
| 2025/26 | 0.01519 |

---

# Model 3A Results

## Overall comparison

| Metric | Model 2 | Model 3A Dixon-Coles |
|---|---:|---:|
| 1X2 Accuracy | 52.18% | 52.18% |
| Log Loss | 1.0037 | 1.0041 |
| Brier Score | 0.5999 | 0.6001 |
| Predicted Draws | 0 | 0 |
| Predicted Draw Rate | 0.00% | 0.00% |
| Actual Draws | 268 | 268 |
| Actual Draw Rate | 24.36% | 24.36% |
| Draw Recall | 0.00% | 0.00% |
| Mean P(Draw) | 22.81% | 22.35% |
| Modal 1-1 Predictions | 783 | 710 |
| Modal 1-1 Rate | 71.18% | 64.55% |

There were 124 actual 1-1 results in the 1,100-match test sample.

The actual 1-1 rate was therefore **11.27%**.

---

## What Dixon-Coles changed

Dixon-Coles had a measurable effect on the exact-score distribution.

The modal 1-1 rate fell from:

**71.18% → 64.55%**

This supports the idea that low-score dependence contributes to the unusual score probability distribution.

However, the rate remained substantially above the actual historical 1-1 rate of 11.27%.

More importantly, the adjustment did not solve the 1X2 draw problem.

Model 2:

**0 predicted draws from 1,100 matches**

Model 3A:

**0 predicted draws from 1,100 matches**

Actual:

**268 draws from 1,100 matches**

The Dixon-Coles adjustment therefore changed the scoreline distribution without addressing the underlying Draw classification behaviour.

---

## Probability quality

The primary promotion criteria were Log Loss and Brier Score alongside competitive 1X2 accuracy.

Model 3A did not improve these measures.

Accuracy:

**52.18% → 52.18%**

Log Loss:

**1.0037 → 1.0041**

Brier Score:

**0.5999 → 0.6001**

The differences are small, but there is no evidence of improved probability quality.

---

# Model 3A Decision

**Status: Historical challenger tested**

**Outcome: Rejected for shadow promotion**

The original hypothesis is therefore **partially rejected**.

Dixon-Coles reduced the excessive concentration of modal 1-1 predictions, suggesting low-score dependence plays some role in that behaviour.

However:

- the zero-draw classification problem remained
- accuracy did not improve
- Log Loss became marginally worse
- Brier Score became marginally worse

Model 3A will therefore not replace Model 2 and will not currently be promoted into prospective shadow testing.

This is an important part of the project.

A challenger should not be promoted simply because it is more sophisticated or because one aspect of its output looks more realistic.

It must demonstrate measurable improvement.

---

# Next Investigation

The Model 3A result has narrowed the modelling question.

The next investigation will examine the relationship between:

- home xG
- away xG
- the gap between home and away xG
- total expected goals
- predicted draw probability
- actual draw frequency
- probability calibration
- the conditions under which Draw can become the highest-probability 1X2 outcome

The purpose is to diagnose the behaviour before choosing another model architecture.

The evidence from that investigation will determine the design of the next challenger.

Model 2 remains frozen as the official live model.

---

## Model 3B: Draw Calibration

Following the Dixon-Coles experiment, the next investigation tested whether Model 2 contained useful information about draw likelihood but systematically positioned Draw too low relative to Home and Away.

Model 3B applied a training-fitted multiplier to Model 2's Draw probability before renormalising the Home / Draw / Away probabilities.

The calibration was fitted only using historical training data within the walk-forward process.

Across the three historical test periods, the fitted multipliers were:

- 2023/24: 0.9824
- 2024/25: 0.9820
- 2025/26: 1.0117
- Mean: approximately 0.992

The optimiser therefore effectively indicated that Model 2's aggregate Draw probabilities did not require systematic upward adjustment.

Across 1,100 historical test fixtures:

| Metric | Model 2 | Model 3B |
| --- | ---: | ---: |
| Accuracy | 52.18% | 52.18% |
| Log Loss | 1.0037 | 1.0037 |
| Brier Score | 0.5999 | 0.5999 |
| Predicted draws | 0 | 0 |

**Decision: REJECT Model 3B.**

The experiment provided evidence that globally increasing Draw probability would not solve the underlying problem.

---

## Model 4: Direct 1X2 Gradient Boosting

Following Models 3A and 3B, the project deliberately moved to a substantially different modelling architecture rather than continuing with incremental Poisson adjustments.

Model 4 removed the requirement to derive Home / Draw / Away probabilities from independent Poisson goal distributions.

Instead, it used a gradient-boosted multiclass classifier to predict the match outcome directly.

Additional features included:

- leakage-safe pre-match Elo
- Elo difference
- relative team strength
- form acceleration
- attack and defence trends
- nonlinear feature interactions

### Pre-agreed success threshold

The performance hurdle was defined before running the experiment.

| Metric | Model 2 reference | Model 4 target |
| --- | ---: | ---: |
| Accuracy | 52.18% | >= 54.00% |
| Log Loss | 1.0037 | <= 0.980 |
| Brier Score | 0.5999 | <= 0.585 |

### Results

The controlled walk-forward backtest covered 1,100 test fixtures.

| Metric | Model 2 | Model 4 |
| --- | ---: | ---: |
| Accuracy | 52.18% | 51.27% |
| Log Loss | 1.0037 | 1.0319 |
| Brier Score | 0.5999 | 0.6158 |

Model 4 failed every pre-agreed promotion threshold.

It also underperformed Model 2 on Accuracy, Log Loss and Brier Score in each of the three historical test seasons.

### Draw behaviour

Model 4 did begin predicting draws:

- Actual draws: 268
- Model 4 predicted draws: 24
- Correct draw predictions: 7
- Draw recall: 2.61%
- Draw precision: 29.17%

This was an important result.

The direct classifier changed the zero-draw behaviour seen in Model 2, but doing so did not improve overall predictive performance.

**Decision: REJECT Model 4.**

Model 2 remains the frozen live baseline.

---

## What Models 3A–4 tell us

The experiments tested increasingly substantial explanations for the behaviour identified during the live 2026/27 experiment.

### Model 3A — Dixon-Coles

**Question:** Is low-score dependence the problem?

**Result:** The 1-1 concentration reduced, but overall predictive performance did not improve.

**Decision:** Rejected.

### Model 3B — Draw Calibration

**Question:** Are Model 2's Draw probabilities simply too low?

**Result:** The fitted adjustment was effectively neutral and produced no practical improvement.

**Decision:** Rejected.

### Model 4 — Direct 1X2 Gradient Boosting

**Question:** Is the Poisson architecture itself the constraint?

**Result:** A direct nonlinear classifier incorporating Elo and additional relative-strength information performed materially worse.

**Decision:** Rejected.

Together, these experiments suggest that further algorithm changes using essentially the same underlying match-history information are unlikely to deliver the material improvement being sought.

---

## Next phase: Data Enrichment

The next phase changes the research question.

Rather than:

> Which algorithm should be tried next?

Football Copilot will investigate:

> Can genuinely richer football information improve predictive performance beyond Model 2?

The first priority is **genuine expected-goals data**.

Potential enriched information includes:

- rolling xG for
- rolling xG against
- xG difference
- home and away xG strength
- 5-match xG form
- 10-match xG form
- xG trend and acceleration
- goals versus xG over/underperformance
- shots
- shots on target
- chance-quality information
- player availability and line-ups where practical
- richer team-strength signals

Elo will remain a candidate input because Model 4's feature analysis showed that Elo difference contained useful predictive signal.

A new challenger will only be built once genuinely new predictive information has been introduced.

Model 2 remains frozen for the official 2026/27 live experiment while this research takes place independently.

---

# Documentation

The project documentation is split between the GitHub repository, the public development journal and this Wiki.

The repository contains the implementation, model code, prediction pipeline and evaluation scripts.

The public journal records the live 2026/27 experiment Gameweek by Gameweek.

The Wiki explains the concepts, modelling decisions, experiments and terminology behind the project.

This separation keeps the live record distinct from the more permanent technical documentation.

---

# Development Roadmap

## V1 - Live prediction platform

**Status: In progress**

- build football analytics tools
- build conversational interface
- establish Model 2
- introduce promoted-team cold-start handling
- generate frozen Gameweek predictions
- evaluate predictions prospectively
- compare against simple baselines
- maintain cumulative season performance

Model 2 remains frozen through the initial live evaluation period.

---

## V1.5 - Model improvement

**Status: In progress**

Model development can continue while the official Model 2 predictions remain frozen.

### Model 3A - Dixon-Coles

**Status: Completed**

Result:

**Rejected for shadow promotion**

Dixon-Coles reduced modal 1-1 concentration but failed to improve probability quality or Draw classification.

### Next

Draw/xG diagnostics and probability-calibration investigation.

The evidence from this stage will determine the next challenger rather than selecting a new model in advance.

---

## V2 - Agent orchestration

Planned evolution towards a more structured agent architecture using technologies such as LangChain and LangGraph.

The objective is to introduce clearer:

- model/tool abstraction
- state management
- agent orchestration
- persistence
- execution flows
- retries
- human-in-the-loop capabilities

The existing football analytics and prediction tools remain reusable components rather than being replaced by the orchestration layer.

---

## V3 - Deployment

Containerise the appropriate application services and deploy them to a cloud environment.

The architecture should treat the LLM as a replaceable inference service rather than tightly coupling the application to a particular model.

---

## V4 - FPL extension

A possible later extension is an FPL advisory capability.

This would introduce player-level data and potentially include:

- player performance
- fixtures
- expected minutes
- transfers
- captaincy
- squad optimisation
- fixture difficulty

The FPL layer should consume the core match forecasting capability rather than becoming a separate unrelated project.

---

# Design Principle

Football Copilot is deliberately being developed incrementally.

The objective is not to add complexity for its own sake.

Each significant change should answer a specific question and be evaluated against evidence.

The Model 3A experiment demonstrates this principle:

**Observation**

Model 2 displayed unusual live draw and modal-score behaviour.

↓

**Hypothesis**

Independent Poisson low-score dependence might be contributing to the behaviour.

↓

**Controlled experiment**

Add Dixon-Coles while holding Model 2 expected goals constant.

↓

**Historical walk-forward evaluation**

Test on 1,100 unseen matches.

↓

**Evidence**

Modal 1-1 concentration improved, but Draw classification and probability quality did not.

↓

**Decision**

Do not promote Model 3A.

The same evidence-led process will be used for future model development.