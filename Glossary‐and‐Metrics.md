# Football Copilot: Glossary & Metrics

This page explains the main football, statistical and machine-learning terminology used throughout Football Copilot.

The purpose is to make the model evaluation understandable without assuming a specialist data-science background.

---

# 1X2 Prediction

The standard football match-outcome classification:

- **1 / H** = Home win
- **X / D** = Draw
- **2 / A** = Away win

Football Copilot calculates a probability for each outcome:

**P(Home) + P(Draw) + P(Away) = 100%**

The outcome with the highest probability becomes the model's predicted 1X2 result.

Example:

- Home: 46%
- Draw: 25%
- Away: 29%

Predicted result:

**Home**

---

# Prediction Accuracy

The percentage of matches where the model's highest-probability 1X2 prediction matches the actual result.

Formula:

**Accuracy = Correct predictions / Total predictions**

For example:

5 correct predictions from 10 matches = **50% accuracy**.

Accuracy is easy to understand but does not measure how good the underlying probabilities were.

A model predicting a result with 35% confidence and one predicting it with 80% confidence receive the same accuracy score if both are correct.

This is why Football Copilot also measures Log Loss and Brier Score.

---

# Random Baseline

A simple reference point representing prediction without meaningful football information.

With three possible 1X2 outcomes, a completely uniform prediction would assign approximately:

- Home 33.3%
- Draw 33.3%
- Away 33.3%

A useful model should ultimately demonstrate value beyond trivial or naive alternatives.

---

# Log Loss

Log Loss evaluates the quality of the full probability prediction rather than only whether the highest probability was correct.

It penalises models particularly heavily when they are very confident about an outcome that turns out to be wrong.

**Lower is better.**

For example, suppose the actual result is Away.

Model A:

- Home 34%
- Draw 31%
- Away 35%

Model B:

- Home 80%
- Draw 15%
- Away 5%

Both models might have selected different outcomes, but Model B receives a particularly large penalty because it assigned only 5% probability to what actually happened.

## Football Copilot reference

Historical Model 2 performance used for the live experiment is approximately:

**Log Loss: 0.993**

In the controlled Model 3A historical comparison:

- Model 2: **1.0037**
- Model 3A: **1.0041**

Model 3A therefore did not improve Log Loss.

---

# Brier Score

Brier Score measures the squared difference between predicted probabilities and what actually occurred.

For a three-outcome football prediction, the model predicts probabilities for:

- Home
- Draw
- Away

The actual result can be represented as 1 for what occurred and 0 for the other outcomes.

The differences between the predicted probabilities and actual outcome are squared and combined.

**Lower is better.**

Brier Score therefore evaluates the quality of the probability distribution rather than only the winning classification.

## Football Copilot reference

Historical Model 2 performance used for the live experiment is approximately:

**Brier Score: 0.593**

In the controlled Model 3A historical comparison:

- Model 2: **0.5999**
- Model 3A: **0.6001**

Model 3A therefore did not improve Brier Score.

---

# Expected Goals / xG

Within Football Copilot, expected goals refers to the number of goals the statistical model expects each team to score.

For example:

**Home xG: 1.70**

**Away xG: 1.20**

These values are then used to construct a probability distribution over possible exact scores.

## Important distinction

Football Copilot's model-generated expected goals should not automatically be interpreted as the same thing as event-level xG produced by specialist football-data providers.

Event-level xG normally estimates the probability of individual shots becoming goals using information about the shot itself.

Football Copilot currently predicts expected match goals from historical team-performance features.

The term xG is therefore being used as a convenient description of the model's expected-goal output.

---

# Poisson Model

The Poisson distribution is commonly used to model the number of events occurring during a fixed period.

In football modelling, it can be used to estimate probabilities for the number of goals scored by each team.

If the model estimates:

**Home xG = 1.7**

it can calculate probabilities for the home team scoring:

- 0 goals
- 1 goal
- 2 goals
- 3 goals
- etc.

The same process is applied to the away team's expected goals.

Model 2 combines these distributions to produce a score probability matrix.

---

# Score Probability Matrix

A matrix containing the estimated probability of each possible exact score.

Conceptually:

| | Away 0 | Away 1 | Away 2 |
|---|---:|---:|---:|
| Home 0 | P(0-0) | P(0-1) | P(0-2) |
| Home 1 | P(1-0) | P(1-1) | P(1-2) |
| Home 2 | P(2-0) | P(2-1) | P(2-2) |

The matrix can be used for two different calculations:

1. finding the single most likely exact score
2. aggregating score probabilities into Home, Draw and Away outcomes

This distinction is important.

---

# Most Likely Scoreline / Modal Scoreline

The individual scoreline with the highest probability in the score probability matrix.

For example:

**1-1**

might be the single score cell with the highest probability.

This does **not** necessarily mean Draw is the model's predicted 1X2 outcome.

"Most likely scoreline" and "modal scoreline" refer to the same concept in Football Copilot.

---

# Modal Scoreline vs 1X2 Prediction

These are different calculations.

The modal scoreline asks:

> Which single exact score has the highest probability?

The 1X2 prediction asks:

> Which group of scorelines has the highest combined probability?

For Draw:

**P(Draw) = P(0-0) + P(1-1) + P(2-2) + P(3-3) + ...**

For Home, many possible home-winning scorelines are combined.

For Away, many possible away-winning scorelines are combined.

Therefore it is mathematically possible for:

**1-1 to be the most likely individual score**

while:

**Home is the most likely overall 1X2 outcome.**

This distinction became a major diagnostic area after the first two Gameweeks of the 2026/27 live experiment.

---

# Draw Probability

The combined probability of every scoreline where home goals equal away goals.

For example:

**P(Draw) = P(0-0) + P(1-1) + P(2-2) + P(3-3) + ...**

A model can therefore assign a substantial probability to Draw without Draw becoming its highest-probability 1X2 outcome.

During the Model 3A historical experiment, Model 2 assigned an average Draw probability of approximately **22.81%**, but Draw was never the highest-probability outcome across the 1,100 test matches.

---

# Draw Prediction Rate

The percentage of matches for which Draw is the model's highest-probability 1X2 outcome.

This is different from average Draw probability.

In the Model 3A historical experiment:

**Model 2 predicted Draw rate: 0.00%**

**Model 3A predicted Draw rate: 0.00%**

The actual historical Draw rate was:

**24.36%**

This discrepancy is now an active area of investigation.

---

# Draw Recall

Draw Recall measures how many actual draws were successfully classified as Draw.

Formula:

**Draw Recall = Correctly predicted draws / Actual draws**

During the Model 3A historical experiment there were:

**268 actual draws**

Model 2 correctly classified:

**0**

Model 3A correctly classified:

**0**

Therefore both had:

**Draw Recall = 0%**

This does not mean the models assigned zero probability to draws.

It means Draw never became the highest of the three Home/Draw/Away probabilities.

---

# Mean Absolute Error / MAE

Mean Absolute Error measures the average absolute difference between a predicted numerical value and the actual value.

For goal prediction:

**MAE = average |predicted goals - actual goals|**

Lower is better.

During the Model 3A experiment, the expected-goal models were deliberately unchanged between Model 2 and Model 3A.

The shared historical MAEs were:

- Home goal MAE: **1.0121**
- Away goal MAE: **0.8792**
- Total goal MAE: **1.3037**

Because Model 3A only modified the probability matrix, improvement in these MAE values was not expected.

---

# Calibration

Calibration asks whether predicted probabilities correspond to observed frequencies over a sufficiently large sample.

For example:

If a well-calibrated model assigns approximately 30% Draw probability to a large group of comparable matches, approximately 30% of those matches should finish as draws.

Calibration therefore asks a different question from accuracy.

A model can have reasonable classification accuracy while still producing poorly calibrated probabilities.

Probability calibration is one of the areas being investigated following Model 3A.

---

# Dixon-Coles

Dixon-Coles is an extension to independent Poisson football score modelling.

Standard independent Poisson modelling treats home and away scoring distributions as independent when constructing the score probability matrix.

Dixon-Coles introduces a correction for specific low-scoring outcomes where football results may not behave exactly as that independence assumption implies.

The correction applies to:

- 0-0
- 1-0
- 0-1
- 1-1

Football Copilot tested this approach as **Model 3A**.

The experiment deliberately kept Model 2's expected-goal estimates unchanged so the effect of the Dixon-Coles correction could be isolated.

---

# Rho

Rho, normally represented by the Greek letter **ρ**, is the Dixon-Coles parameter controlling the low-score probability adjustment.

Football Copilot estimated rho independently for each historical walk-forward training period.

The values were:

| Test Season | Training-derived Rho |
|---|---:|
| 2023/24 | 0.03331 |
| 2024/25 | 0.01572 |
| 2025/26 | 0.01519 |

Importantly, rho was estimated from training data only.

The test season was not used to fit the parameter.

---

# Walk-Forward Validation

A validation method designed to simulate predicting genuinely unseen future data.

Rather than randomly splitting football matches into training and test sets, the model trains on earlier seasons and predicts a later season.

For example:

**Train: 2021/22 + 2022/23**

**Test: 2023/24**

The training window then expands:

**Train: 2021/22 + 2022/23 + 2023/24**

**Test: 2024/25**

This respects the chronological nature of football data.

Football Copilot uses walk-forward validation as a key historical evaluation method.

---

# Data Leakage / Look-Ahead Bias

Data leakage occurs when information that would not genuinely have been available when making a prediction enters the model or evaluation.

For example, using end-of-season statistics to predict a match played near the start of that same season would introduce future information.

Look-ahead bias can make historical model performance appear artificially strong.

Football Copilot's walk-forward methodology is designed to reduce this risk by ensuring test seasons are not used to train the model predicting them.

---

# Frozen Prediction

A prediction saved before the actual match result is known and subsequently left unchanged.

Frozen predictions are central to the 2026/27 live experiment.

They provide evidence of what the model genuinely predicted at the time rather than allowing historical predictions to be regenerated after results become available.

---

# Frozen Model

A model whose official live specification is deliberately kept unchanged during an evaluation period.

Model 2 is currently the frozen official model for the 2026/27 prospective experiment.

Experimental challengers can be developed separately without rewriting the official predictions.

This separation protects the integrity of the live evaluation.

---

# Shadow Challenger

A candidate model evaluated separately from the official production model.

A shadow challenger can generate predictions or undergo historical evaluation without replacing or modifying the official model.

The purpose is to compare a proposed improvement against the existing baseline before making a promotion decision.

Model 3A was built as a potential shadow challenger.

Historical testing did not meet the promotion criteria, so Model 3A was rejected before prospective shadow deployment.

---

# Cold Start

A cold-start problem occurs when a model needs to predict something for which it has insufficient historical information.

In Football Copilot, promoted Premier League teams create a cold-start problem because they may have little or no recent Premier League history in the training data.

For 2026/27 the promoted teams are:

- Coventry City
- Hull City
- Ipswich Town

Football Copilot therefore introduced promoted-team priors rather than treating the absence of Premier League history as ordinary team form.

---

# Prior

A prior is an initial estimate used when direct evidence is limited.

For a newly promoted team, Football Copilot can use information derived from historical promoted-team behaviour and lower-division performance to create a more reasonable starting point.

As genuine Premier League observations accumulate, the importance of the prior can be reduced.

---

# Shrinkage

Shrinkage means pulling an uncertain estimate towards a more stable reference value.

This is particularly useful when only a small amount of data is available.

For example, after one Premier League match a promoted team's observed performance should not necessarily be treated as its true underlying ability.

Shrinkage can reduce the risk of overreacting to tiny samples.

---

# Backtesting

Testing a model against historical matches where the results are already known.

Backtesting helps answer:

> How would this model have performed if it had been used historically?

Backtesting is valuable, but it is not the same as genuine prospective evaluation.

That is why Football Copilot combines historical testing with frozen live predictions.

---

# Benchmark

A reference model or rule against which another model is compared.

A model should not be judged only by whether its accuracy sounds impressive.

It should be compared with simpler alternatives.

Football Copilot uses benchmarks including simple historical outcome frequencies and majority-class predictions.

---

# Market Benchmark

Bookmaker probabilities provide a particularly demanding benchmark because betting markets incorporate large amounts of information.

Historical Football Copilot analysis found that the market benchmark outperformed the current statistical model.

This is useful rather than problematic.

The purpose of the project is to understand where predictive value exists and where a relatively simple statistical model does not yet capture all available information.

---

# Historical Validation

Evaluation using previously completed matches.

Football Copilot uses historical validation to:

- compare model versions
- test hypotheses
- identify weaknesses
- evaluate probability quality
- compare against benchmarks

Historical results should not be confused with live prospective results.

---

# Model 2

Model 2 is the current frozen production prediction model.

It extends the earlier football model with a broader set of engineered features covering areas including:

- recent form
- ten-match form
- venue form
- season-to-date performance
- relative strength
- attacking and defensive performance

Separate Poisson regressors estimate home and away expected goals.

An independent Poisson score matrix then produces:

- exact-score probabilities
- Home probability
- Draw probability
- Away probability

Model 2 remains the official model for the current live experiment.

---

# Model 3A

Model 3A is the first formal challenger created from behaviour observed during the 2026/27 live experiment.

It applies a Dixon-Coles low-score correction while keeping Model 2's expected-goal estimates unchanged.

Historical walk-forward testing covered 1,100 matches.

Results:

| Metric | Model 2 | Model 3A |
|---|---:|---:|
| Accuracy | 52.18% | 52.18% |
| Log Loss | 1.0037 | 1.0041 |
| Brier Score | 0.5999 | 0.6001 |
| Predicted Draw Rate | 0.00% | 0.00% |
| Modal 1-1 Rate | 71.18% | 64.55% |

Model 3A reduced the modal 1-1 concentration but did not solve the Draw classification problem and did not improve the primary probability-quality metrics.

**Status: Rejected for shadow promotion.**

---

## Draw Calibration

A method for adjusting a model's predicted probability of a Draw after the underlying probabilities have been generated.

Football Copilot Model 3B tested whether Model 2 systematically positioned Draw too low relative to Home and Away.

The adjustment was fitted from historical training data rather than manually selected.

The resulting multiplier averaged approximately 0.992, indicating that a simple global increase in Draw probability was not supported by the historical evidence.

---

## Model 3B

A controlled challenger designed to test whether Model 2's unusual draw classification behaviour could be improved through probability calibration.

Model 3B retained Model 2's expected-goal and Poisson architecture but applied a training-fitted adjustment to the Draw probability.

Historical controlled results:

- Accuracy: 52.18%
- Log Loss: 1.0037
- Brier Score: 0.5999
- Predicted draws: 0

The model produced no practical improvement and was rejected.

---

## Gradient Boosting

A machine-learning approach that builds a sequence of decision trees, with later stages attempting to improve errors made by earlier stages.

Football Copilot Model 4 used gradient boosting to predict Home / Draw / Away probabilities directly rather than deriving those probabilities from independent Poisson goal distributions.

---

## Elo Rating

A dynamic rating representing relative team strength.

In Football Copilot, Elo is calculated before each fixture and updated only after that fixture's result becomes known.

Model 4 included:

- Home Elo
- Away Elo
- Elo difference
- expected home result

This preserves the pre-match nature of the feature and prevents future results leaking into historical predictions.

---

## Direct 1X2 Model

A model that predicts Home / Draw / Away probabilities directly.

This differs from Model 2, which first predicts expected Home and Away goals and then derives 1X2 probabilities from a Poisson score matrix.

---

## Model 4

A direct gradient-boosted 1X2 challenger tested after Models 3A and 3B.

The model incorporated the existing Model 2 information alongside Elo, relative-strength and form-trend features.

Controlled historical results across 1,100 test fixtures:

- Accuracy: 51.27%
- Log Loss: 1.0319
- Brier Score: 0.6158
- Predicted draws: 24
- Correct draw predictions: 7
- Draw recall: 2.61%

It was rejected because it materially underperformed the controlled Model 2 benchmark.

---

## Data Enrichment

The process of introducing genuinely new predictive information into the modelling dataset rather than producing additional transformations of the same underlying information.

Following Models 3A, 3B and 4, data enrichment becomes the next Football Copilot modelling phase.

Expected-goals and related chance-quality data are the first priorities.

---

## Observed xG vs Model-Predicted Expected Goals

These are two different concepts and should not be confused.

**Model 2 expected goals** are goal expectations produced by Football Copilot's own Poisson regression models.

**Observed xG** refers to expected-goals measurements derived from the quality of actual scoring chances in historical matches.

The next data-enrichment phase will investigate observed historical xG as additional pre-match information.

Only information available before the fixture being predicted can be used as a model feature.

---

# Live Prospective Evaluation

Prospective evaluation means generating predictions before future results are known and evaluating them afterwards.

This provides stronger evidence than simply regenerating predictions against historical data.

Football Copilot began its live prospective evaluation with the 2026/27 Premier League season.

The predictions are frozen before results are evaluated.

---

# Current Live Experiment

After GW2 of the 2026/27 Premier League season:

- Matches evaluated: **20**
- Correct 1X2 predictions: **10**
- Accuracy: **50.0%**
- Log Loss: **1.0414**
- Brier Score: **0.6243**
- Exact scores: **2**
- Actual draws: **4**
- Predicted draws: **0**
- Modal 1-1 predictions: **16**
- Actual 1-1 results: **2**

These observations triggered the Model 3A investigation.

However, Model 2 has not been changed based on the first 20 live matches.

The official live experiment remains frozen while model-development experiments are conducted separately.