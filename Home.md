# Football Copilot Wiki

Football Copilot is a personal AI and machine-learning project exploring how football data, predictive modelling and conversational AI can be combined into a practical analytics application.

The project is being developed from first principles as a learning exercise in applied AI/ML, with an emphasis on understanding the underlying architecture, data pipelines and modelling decisions rather than simply connecting pre-built services.

The current focus is Premier League match prediction and the prospective evaluation of those predictions during the 2026/27 season.

---

# What Football Copilot combines

Football Copilot currently brings together:

- historical football match data
- feature engineering
- Poisson regression models
- expected-goal estimates
- observed xG data pipelines
- 1X2 match probabilities
- exact-score probabilities
- promoted-team cold-start handling
- historical walk-forward validation
- out-of-time model validation
- live prospective model evaluation
- benchmark comparison
- local LLM inference using Ollama
- deterministic analytics tools
- a Streamlit conversational interface

The prediction model and conversational AI layer are deliberately separated.

The football model generates the underlying quantitative predictions. The AI layer allows those predictions and other football analytics to be explored conversationally.

---

# 2026/27 Live Experiment

The 2026/27 Premier League season is being used as a prospective test of the current production model, **Model 2**.

The key principle is:

> Predictions are frozen before results are known and evaluated afterwards.

Historical backtesting alone can give an overly optimistic view of a model.

Prospective testing provides a stronger test of how the model behaves on genuinely unseen future matches.

Model 2 is therefore frozen through the initial five-Gameweek monitoring period.

It is not being retrospectively changed because of results observed during the live experiment.

---

## Model 2 historical benchmark

Before the live experiment, Model 2 demonstrated historical walk-forward performance of approximately:

- **52.69% 1X2 Accuracy**
- **0.9927 Log Loss**
- **0.5927 Brier Score**

Model 2 was selected as the frozen production baseline for the live experiment.

---

# Gameweek 1

The first ten prospective predictions produced:

- 10 matches
- 5 correct 1X2 predictions
- **50.0% Accuracy**
- **1.0212 Log Loss**
- **0.6109 Brier Score**
- 0 exact scores
- 1 actual draw
- 0 predicted draws

Eight of the ten fixtures had **1-1 as the model's modal exact scoreline**, despite none actually finishing 1-1.

Simple historical-frequency and home-win baselines outperformed Model 2 during GW1, although the Gameweek contained an unusually high seven home victories.

No model changes were made.

---

# Gameweek 2

The second ten prospective predictions produced:

- 10 matches
- 5 correct 1X2 predictions
- **50.0% Accuracy**
- **1.0615 Log Loss**
- **0.6378 Brier Score**
- 2 exact scores
- 3 actual draws
- 0 predicted draws

Unlike GW1, Model 2 beat the simple historical-frequency and majority-class baselines during GW2.

The unusual scoreline behaviour nevertheless continued.

Eight of the ten predictions again had **1-1 as their modal exact scoreline**.

---

## Position after two completed Gameweeks

After 20 prospective fixtures:

- 10 correct 1X2 predictions
- **50.0% cumulative Accuracy**
- **1.0414 cumulative Log Loss**
- **0.6243 cumulative Brier Score**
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

This triggered a series of controlled challenger experiments.

---

# Gameweek 3

Following completion of Models 3A through 5, development returned to the prospective experiment.

Model 2 remained completely unchanged.

The official GW3 predictions were generated and frozen on **3 September 2026**, before the first fixture.

During preparation, the prediction pipeline initially detected a stale GW2 fixture snapshot.

The run was stopped before any official predictions were created.

The correct GW3 fixtures were then retrieved and validated, followed by a dry run before the official snapshot was generated.

The frozen GW3 snapshot contains:

- 10 fixtures
- 10 successful predictions
- 0 failures
- 3 fixtures using promoted-team cold-start priors
- 0 predicted 1X2 draws
- 6 modal 1-1 scorelines

The official snapshot is:

`data/live/predictions/2026_27_gw03_predictions.csv`

It was committed and pushed to GitHub before GW3 began, creating an auditable prospective record.

GW3 will not be evaluated until the matches have been completed.

---

# Model Development Approach

The live experiment is **not** being used to tune Model 2 after every Gameweek.

Instead:

**Observe → Hypothesise → Test → Evaluate → Decide**

Unusual behaviour observed prospectively can generate a modelling hypothesis.

That hypothesis is then investigated separately against historical unseen data.

Only evidence of genuine improvement can justify replacing the frozen baseline.

This allows model research to continue without contaminating the prospective experiment.

---

# Model 2 - Frozen Champion

Model 2 remains the official prediction model.

It uses engineered features covering:

- recent team performance
- longer-term form
- venue-specific form
- season-to-date performance
- attacking and defensive performance
- relative team strength

Separate Poisson regression models estimate expected home and away goals.

These estimates create a score-probability matrix which is aggregated into:

- Home probability
- Draw probability
- Away probability

The highest probability becomes the predicted 1X2 result.

Separately, the individual score cell with the highest probability becomes the modal exact scoreline.

This explains why **1-1 can be the most likely individual scoreline while Home or Away remains the predicted overall result**.

---

# Challenger Experiments

Following the behaviour observed during GW1 and GW2, four challenger experiments were completed.

They deliberately tested increasingly different explanations for Model 2's limitations.

---

# Model 3A - Dixon-Coles

## Question

Could Model 2's independent Poisson assumptions be causing the unusual concentration of low-scoring results and its failure to predict draws?

A Dixon-Coles correction was added while keeping Model 2's underlying expected-goal estimates unchanged.

This created a controlled experiment in which the main change was the treatment of low-scoring results such as:

- 0-0
- 1-0
- 0-1
- 1-1

## Historical result

Across 1,100 unseen historical fixtures:

| Metric | Model 2 | Model 3A |
| --- | ---: | ---: |
| Accuracy | 52.18% | 52.18% |
| Log Loss | 1.0037 | 1.0041 |
| Brier Score | 0.5999 | 0.6001 |
| Predicted draws | 0 | 0 |
| Modal 1-1 rate | 71.18% | 64.55% |

Dixon-Coles reduced the excessive concentration of modal 1-1 predictions.

However, it did not improve Accuracy, Log Loss, Brier Score or Draw classification.

**Decision: REJECT Model 3A.**

---

# Draw Diagnostic

The Model 3A result led to a deeper investigation of Model 2's draw probabilities.

Across the same 1,100 historical fixtures:

- actual Draw rate: **24.36%**
- mean predicted Draw probability: **22.81%**
- predicted Draw outcomes: **0**

This revealed an important distinction.

Model 2 was not dramatically underestimating the **aggregate probability** of draws.

The bigger problem was **discrimination**.

Draw probability rarely became larger than both Home and Away probability for an individual fixture.

This suggested that simply increasing Draw probabilities might not solve the problem.

---

# Model 3B - Draw Calibration

## Question

Were Model 2's Draw probabilities systematically too low?

Model 3B fitted a multiplier to Model 2's Draw probability using historical training data only.

The average fitted multiplier was approximately:

**0.992**

In other words, the optimisation process effectively said:

> Do not materially adjust the Draw probability.

Across 1,100 historical fixtures:

| Metric | Model 2 | Model 3B |
| --- | ---: | ---: |
| Accuracy | 52.18% | 52.18% |
| Log Loss | 1.0037 | 1.0037 |
| Brier Score | 0.5999 | 0.5999 |
| Predicted draws | 0 | 0 |

**Decision: REJECT Model 3B.**

Artificially increasing Draw probabilities was not supported by the historical evidence.

---

# Model 4 - Direct 1X2 Gradient Boosting

## Question

Was the Poisson architecture itself the constraint?

Model 4 made a much larger structural change.

Instead of:

**football features → expected goals → Poisson → Home / Draw / Away**

Model 4 attempted:

**football features → direct Home / Draw / Away prediction**

A gradient-boosted classifier was used with additional engineered information including:

- leakage-safe Elo
- Elo difference
- relative team strength
- form acceleration
- attack and defence trends
- nonlinear feature interactions

## Pre-agreed success hurdle

Before testing Model 4, the required performance was defined as:

| Metric | Required |
| --- | ---: |
| Accuracy | >= 54.00% |
| Log Loss | <= 0.980 |
| Brier Score | <= 0.585 |

## Result

Across the controlled 1,100-match walk-forward test:

| Metric | Model 2 | Model 4 |
| --- | ---: | ---: |
| Accuracy | **52.18%** | 51.27% |
| Log Loss | **1.0037** | 1.0319 |
| Brier Score | **0.5999** | 0.6158 |

Model 4 did begin predicting some draws:

- 268 actual draws
- 24 predicted draws
- 7 correctly identified
- 2.61% Draw recall
- 29.17% Draw precision

However, overall predictive performance deteriorated.

**Decision: REJECT Model 4.**

This suggested that continuing to change algorithms while using essentially the same underlying football information was unlikely to deliver the required improvement.

---

# Model 5 - Observed xG Enrichment

Model 5 therefore changed the research question.

Instead of asking:

> Which algorithm should we try next?

the project asked:

> Can genuinely better football information improve Model 2?

Model 5 retained the existing Model 2 Poisson architecture but enriched it with genuine observed expected-goals data.

---

## Building the xG data pipeline

The historical xG source was a free **Kaggle dataset containing FBref-derived Premier League match data** covering 2021/22 through 2024/25.

The historical pipeline was:

**FBref-derived data**

↓

**Kaggle dataset**

↓

**Football Copilot fixture reconciliation**

↓

**Leakage-safe xG feature engineering**

↓

**Model 5**

All **1,520 Premier League fixtures** across those four seasons were successfully reconciled with Football Copilot's existing match history.

The xG data was then converted into 14 pre-match features covering areas including:

- 5-match xG created
- 5-match xG conceded
- 10-match xG created
- 10-match xG conceded
- xG difference
- attacking xG trends
- defensive xG trends

Every rolling feature was shifted so that the xG generated in the match being predicted could **never** be used to predict that match.

Model 5 therefore became:

**Model 2's existing 25 features + 14 observed-xG features → existing Poisson architecture**

This allowed the project to isolate the value of **better information** rather than simultaneously changing both the data and modelling algorithm.

---

# Model 5 Historical Test

Model 5 was first evaluated across a controlled 730-fixture historical cohort.

Before testing, the promotion hurdle was defined as:

- Accuracy >= 54.5%
- Log Loss <= 0.975
- Brier Score <= 0.580
- improve both Log Loss and Brier Score versus Model 2

## Result

| Metric | Model 2 | Model 5 |
| --- | ---: | ---: |
| Accuracy | 53.5616% | **54.5205%** |
| Log Loss | 0.9867 | **0.9731** |
| Brier Score | 0.5881 | **0.5786** |

Model 5 passed every historical promotion criterion.

**Decision: PROMOTE Model 5 to stronger out-of-time validation.**

Crucially, it was **not** immediately declared the new production model.

---

# Model 5 Out-of-Time Test

The next test was deliberately harder.

The entire **2025/26 Premier League season** was treated as future data that had not been used in the historical Model 5 evaluation.

The original Kaggle/FBref-derived xG dataset ended at 2024/25.

A second free source was therefore required.

Football Copilot used **Understat** to obtain xG for all 380 Premier League matches in 2025/26.

---

## FBref / Understat bridge

FBref and Understat do not calculate xG identically.

Simply joining the two sources would therefore have introduced a change in measurement scale between the historical and future datasets.

The overlapping 2024/25 season was used as a calibration bridge.

The relationship between Understat and the FBref-derived historical xG was estimated using 2024/25 only.

The resulting transformation was then frozen and applied to the 2025/26 Understat data.

The pipeline therefore became:

**2021/22–2024/25**

FBref-derived xG via Kaggle

↓

historical xG feature engineering

↓

Model 5 development

and:

**2025/26**

Understat xG

↓

FBref/Understat calibration bridge

↓

cross-season team history

↓

leakage-safe xG features

↓

untouched out-of-time Model 5 evaluation

The feature pipeline also preserved legitimate previous-season team history rather than incorrectly resetting rolling xG information at the season boundary.

---

# Model 5 Final Result

The locked 2025/26 evaluation cohort contained **370 fixtures**.

The pre-agreed out-of-time criterion required Model 5 to:

- improve Log Loss
- improve Brier Score
- avoid an Accuracy deterioration greater than 1 percentage point

The result was:

| Metric | Model 2 | Model 5 |
| --- | ---: | ---: |
| Accuracy | **49.4595%** | 47.8378% |
| Log Loss | 1.0375 | **1.0323** |
| Brier Score | 0.6233 | **0.6196** |

Model 5 continued to produce slightly better probability estimates.

However, Accuracy deteriorated by:

**1.62 percentage points**

This exceeded the pre-agreed tolerance.

**Decision: FAIL OUT-OF-TIME PROMOTION.**

**Model 5 is not promoted over Model 2.**

The 2025/26 holdout will not now be repeatedly tuned against and subsequently presented as untouched validation.

---

# What Model 5 taught us

Model 5 was important despite being rejected.

It demonstrated that observed xG contains **incremental predictive information**.

It improved all three primary metrics historically and continued to improve Log Loss and Brier Score on genuinely future data.

However, that improvement did not translate into sufficiently robust 1X2 classification accuracy.

This demonstrates why:

> A better historical backtest is not sufficient evidence to replace a production model.

Model 5 also established an end-to-end external football-data pipeline incorporating:

- free external data acquisition
- Kaggle
- FBref-derived data
- Understat
- fixture reconciliation
- cross-source calibration
- feature engineering
- leakage prevention
- cross-season history
- historical validation
- out-of-time validation

---

# What Models 3A–5 Have Taught Us

The challenger programme tested progressively different explanations for Model 2's limitations.

### Model 3A

**Question:** Is low-score Poisson dependence the problem?

**Result:** Scoreline shape changed, but predictive performance did not improve.

**Decision:** Rejected.

### Model 3B

**Question:** Are Draw probabilities simply too low?

**Result:** The data did not support a meaningful Draw adjustment.

**Decision:** Rejected.

### Model 4

**Question:** Is the Poisson architecture itself the problem?

**Result:** Direct gradient-boosted 1X2 prediction performed worse.

**Decision:** Rejected.

### Model 5

**Question:** Does genuinely richer xG information improve Model 2?

**Result:** Strong historical improvement and modest future probability improvement, but insufficient out-of-time 1X2 accuracy.

**Decision:** Not promoted.

---

# Current Modelling Decision

The conclusion is **not** to immediately create Model 6.

Models 3A through 5 provide increasing evidence that repeatedly changing algorithms or adding features until a backtest improves risks overfitting rather than producing a model that genuinely generalises.

Model 2 therefore remains the:

**Frozen Champion**

through Gameweek 5.

The immediate priority returns to the prospective 2026/27 experiment.

---

# What Happens After Gameweek 5?

After GW5, Football Copilot will have approximately **50 genuinely prospective Premier League predictions**.

Instead of immediately asking:

> What model should we try next?

the project will ask:

> Where specifically does Model 2 succeed and fail?

A structured failure analysis will examine areas such as:

- prediction confidence
- close Home/Away probabilities
- Draw behaviour
- promoted teams
- home and away effects
- predicted xG differences
- disagreement with market benchmarks
- situations where xG changes the probability distribution
- other identifiable match characteristics

This creates an evidence-based **failure map**.

Only then will the next modelling hypothesis be selected.

---

# Future Data Enrichment

If the GW1–GW5 evidence indicates that additional information is required, Football Copilot will prioritise **free and reproducible data**.

Potential future enrichment includes:

- rest days
- fixture congestion
- matches played over previous 7/14 days
- richer home/away form
- shots
- shots on target
- richer xG signals
- Elo and other team-strength measures
- player-level xG where reliable free coverage exists
- player availability where reliable free coverage exists

Paid football-data feeds are not currently part of the project.

A core design constraint remains:

> Can a credible football AI system be built using free data, open-source software and local AI?

Any future challenger must therefore be based on:

**clear hypothesis + genuinely new information + leakage-safe testing + out-of-sample evidence**

rather than model complexity for its own sake.

---

# Experimental Methodology

Each live Gameweek follows the same process:

1. Retrieve upcoming Premier League fixtures.
2. Validate teams against the Football Copilot data model.
3. Generate Model 2 predictions.
4. Run validation/dry-run checks.
5. Freeze the official prediction snapshot before matches are played.
6. Publish and commit the predictions.
7. Retrieve actual results after the Gameweek.
8. Evaluate the frozen predictions.
9. Calculate Accuracy, Log Loss, Brier Score and goal prediction errors.
10. Compare Model 2 against simple baselines.
11. Update cumulative season performance.
12. Record diagnostics and modelling hypotheses.

This maintains an auditable separation between **prediction** and **evaluation**.

---

# Development Roadmap

## V1 - Football Copilot

**Status: In progress**

Build the football analytics copilot from first principles, including:

- historical analytics
- conversational football queries
- prediction capability
- probabilistic score modelling
- promoted-team cold-start handling
- validation
- frozen live predictions
- prospective evaluation
- benchmark comparison

The immediate V1 priority is completing the initial **GW1–GW5 prospective monitoring period** using frozen Model 2.

---

## V1.5 - Model Improvement & Data Enrichment

**Status: In progress**

Completed experiments:

- Model 3A - Dixon-Coles: **Rejected**
- Model 3B - Draw calibration: **Rejected**
- Model 4 - Direct 1X2 gradient boosting: **Rejected**
- Model 5 - Observed xG enrichment: **Historical pass / out-of-time fail**

The next modelling decision will be made **after GW5 failure analysis**, rather than selecting Model 6 in advance.

---

## V2 - Agent Orchestration

Refactor Football Copilot using technologies such as **LangChain and LangGraph**.

The objective is to explore:

- structured tool orchestration
- state management
- persistent analytical state
- specialised football analytics agents
- execution flows
- retries
- human-in-the-loop capabilities

The existing football analytics and prediction tools remain reusable components rather than being replaced by the orchestration layer.

---

## V3 - Deployment

Containerise the appropriate application services and deploy them to a cloud environment.

The architecture should treat the LLM as a **replaceable inference service** rather than tightly coupling Football Copilot to a particular model.

The project should continue to favour open-source and free/low-cost technology wherever practical.

---

## V4 - FPL Extension

A possible later extension is an FPL advisory capability.

This could introduce player-level information covering:

- player performance
- fixtures
- expected minutes
- transfers
- captaincy
- squad optimisation
- fixture difficulty

The FPL capability should consume the core Football Copilot analytics and forecasting platform rather than becoming an unrelated application.

---

# Documentation

The project documentation is split between the GitHub repository, public development journal and Wiki.

**Repository**

Contains implementation, modelling code, data pipelines, prediction pipeline and evaluation scripts.

**Development journal**

Records the live 2026/27 experiment Gameweek by Gameweek.

**Wiki**

Explains the concepts, modelling decisions, experiments and terminology behind the project.

This separation keeps the auditable live record distinct from the more permanent technical explanation.

---

# Design Principle

Football Copilot is deliberately being developed incrementally.

The objective is not to add complexity for its own sake.

Every significant change should follow:

**Observation**

↓

**Hypothesis**

↓

**Controlled experiment**

↓

**Out-of-sample evaluation**

↓

**Evidence**

↓

**Decision**

A more sophisticated model is not automatically a better model.

A better historical backtest is not automatically a model that will generalise.

And a failed experiment is still valuable when it narrows the problem and informs the next decision.

The same evidence-led process will continue to guide Football Copilot.