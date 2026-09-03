# Football Copilot: Glossary & Metrics

This page explains the main football, statistical, data-engineering and machine-learning terminology used throughout Football Copilot.

The purpose is to make the model development and evaluation understandable without assuming a specialist data-science background.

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

5 correct predictions from 10 matches = **50% Accuracy**.

Accuracy is easy to understand but does not measure how good the underlying probabilities were.

A model predicting a result with 35% confidence and one predicting it with 80% confidence receive the same Accuracy score if both are correct.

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

Model B receives a particularly large penalty because it assigned only 5% probability to what actually happened.

## Football Copilot reference

Historical Model 2 production validation performance used for the live experiment is approximately:

**Log Loss: 0.9927**

The separate controlled 1,100-match experiments used a recreated Model 2 reference of:

**Log Loss: 1.0037**

These are different evaluation cohorts and should not be conflated.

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

Historical Model 2 production validation performance used for the live experiment is approximately:

**Brier Score: 0.5927**

The separate controlled 1,100-match experiments used a recreated Model 2 reference of:

**Brier Score: 0.5999**

These are different evaluation cohorts.

---

# Expected Goals / xG

Expected goals requires an important distinction within Football Copilot.

There are now two different types of expected-goal information in the project:

1. **Model-predicted expected goals**
2. **Observed xG**

They should not be treated as the same thing.

---

## Model-Predicted Expected Goals

Model 2 predicts the number of goals each team is expected to score using Football Copilot's own engineered pre-match features and Poisson regression models.

For example:

**Predicted Home Goals: 1.70**

**Predicted Away Goals: 1.20**

These values are model outputs.

They are used to construct the probability distribution over possible exact scores.

---

## Observed xG

Observed xG represents expected-goals measurements derived from the quality of actual scoring opportunities created during historical matches.

It therefore provides information about the quality of chances a team historically created and conceded rather than simply the number of goals that were scored.

Model 5 introduced observed historical xG into Football Copilot as additional **pre-match features**.

The xG from the fixture being predicted is never available to that prediction.

---

# Poisson Model

The Poisson distribution is commonly used to model the number of events occurring during a fixed period.

In football modelling, it can be used to estimate probabilities for the number of goals scored by each team.

If the model estimates:

**Home expected goals = 1.7**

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

For Home, all home-winning scorelines are combined.

For Away, all away-winning scorelines are combined.

Therefore it is mathematically possible for:

**1-1 to be the most likely individual score**

while:

**Home or Away is the most likely overall 1X2 outcome.**

This distinction became a major diagnostic area after the first two Gameweeks of the 2026/27 live experiment.

---

# Draw Probability

The combined probability of every scoreline where home goals equal away goals.

For example:

**P(Draw) = P(0-0) + P(1-1) + P(2-2) + P(3-3) + ...**

A model can therefore assign a substantial probability to Draw without Draw becoming its highest-probability 1X2 outcome.

Across the controlled 1,100-match historical diagnostic, Model 2 assigned an average Draw probability of approximately:

**22.81%**

The actual Draw rate was:

**24.36%**

Yet Draw was never the highest-probability outcome.

This indicated that the problem was not simply that aggregate Draw probability was dramatically too low.

---

# Draw Prediction Rate

The percentage of matches for which Draw is the model's highest-probability 1X2 outcome.

This is different from average Draw probability.

Across the controlled 1,100-match experiment:

**Model 2 predicted Draw rate: 0.00%**

while the actual historical Draw rate was:

**24.36%**

The distinction between probability calibration and classification became an important part of the subsequent experiments.

---

# Draw Recall

Draw Recall measures how many actual draws were successfully classified as Draw.

Formula:

**Draw Recall = Correctly predicted draws / Actual draws**

Across the controlled Model 2 historical sample there were:

**268 actual draws**

Model 2 classified:

**0**

as Draw.

Therefore:

**Draw Recall = 0%**

This does not mean Model 2 assigned zero probability to draws.

It means Draw never became the highest of the three Home / Draw / Away probabilities.

---

# Mean Absolute Error / MAE

Mean Absolute Error measures the average absolute difference between a predicted numerical value and the actual value.

For goal prediction:

**MAE = average |predicted goals - actual goals|**

**Lower is better.**

Football Copilot uses goal MAE alongside its 1X2 probability metrics to understand how accurately the underlying goal models estimate scoring.

---

# Calibration

Calibration asks whether predicted probabilities correspond to observed frequencies over a sufficiently large sample.

For example:

If a well-calibrated model assigns approximately 30% Draw probability to a large group of comparable matches, approximately 30% of those matches should finish as draws.

Calibration therefore asks a different question from Accuracy.

A model can have reasonable classification Accuracy while still producing poorly calibrated probabilities.

It can also improve probability calibration without improving the highest-probability 1X2 classification.

This distinction became particularly important during Model 5.

---

# Probability Quality vs Classification Accuracy

Probability quality and classification Accuracy measure related but different aspects of prediction performance.

For example:

Model A:

- Home 42%
- Draw 27%
- Away 31%

Model B:

- Home 38%
- Draw 30%
- Away 32%

Suppose the actual result is Draw.

Model B has assigned more probability to the result that actually occurred.

However, both models still classify the fixture as Home because Home remains their highest individual probability.

Model B can therefore have a better Log Loss or Brier Score without producing a more accurate 1X2 classification.

This distinction was important in Model 5's out-of-time evaluation.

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

# Draw Calibration

Draw calibration is a method for adjusting a model's predicted probability of a Draw after the underlying probabilities have been generated.

Football Copilot Model 3B tested whether Model 2 systematically positioned Draw too low relative to Home and Away.

The adjustment was fitted from historical training data rather than manually selected.

The resulting multiplier averaged approximately:

**0.992**

This indicated that a simple global increase in Draw probability was not supported by the historical evidence.

---

# Gradient Boosting

Gradient boosting is a machine-learning approach that builds a sequence of decision trees, with later stages attempting to improve errors made by earlier stages.

Football Copilot Model 4 used gradient boosting to predict Home / Draw / Away probabilities directly rather than deriving those probabilities from independent Poisson goal distributions.

---

# Elo Rating

Elo is a dynamic rating representing relative team strength.

In Football Copilot, Elo is calculated before each fixture and updated only after that fixture's result becomes known.

Model 4 included information such as:

- Home Elo
- Away Elo
- Elo difference
- expected home result

This preserves the pre-match nature of the feature and prevents future results leaking into historical predictions.

Elo difference was one of Model 4's strongest features and therefore remains a candidate input for future data-enriched challengers.

---

# Direct 1X2 Model

A model that predicts Home / Draw / Away probabilities directly.

This differs from Model 2, which first predicts expected Home and Away goals and then derives 1X2 probabilities from a Poisson score matrix.

Model 4 tested this alternative architecture.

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

# Out-of-Time Validation

Out-of-time validation tests a model on a later period that was not used to develop or select it.

It provides a stronger test of generalisation than repeatedly evaluating alternative models against the same historical sample.

For Model 5:

**Development and historical validation**

used information through 2024/25.

The:

**2025/26 Premier League season**

was then used for a later out-of-time test.

The final locked evaluation cohort contained:

**370 fixtures**

after applying the pre-defined history requirements.

The purpose was to ask:

> Does the improvement found historically continue when the model encounters genuinely later data?

---

# Holdout Set

A holdout is a dataset deliberately kept separate from model development so it can provide a more independent test.

Once a holdout has been examined and its results have influenced modelling decisions, it should not continue to be described as untouched.

Football Copilot used 2025/26 as the Model 5 out-of-time holdout.

After Model 5 was evaluated against it, that season became:

**consumed as a holdout**

Football Copilot will therefore not repeatedly tune Model 5 against 2025/26 and subsequently present performance on that same season as fresh independent validation.

---

# Data Leakage / Look-Ahead Bias

Data leakage occurs when information that would not genuinely have been available when making a prediction enters the model or evaluation.

For example, using end-of-season statistics to predict a match played near the start of that same season would introduce future information.

Similarly, using a match's observed xG to predict the result of that same match would be leakage.

Look-ahead bias can make historical model performance appear artificially strong.

Football Copilot uses chronological training, shifted rolling features and frozen prospective predictions to reduce this risk.

---

# Leakage-Safe Rolling Feature

A rolling feature summarises a team's previous matches over a defined window.

For example:

**5-match average xG created**

can represent the average xG generated by a team across its previous five fixtures.

A rolling feature is leakage-safe only when the match being predicted is excluded from its own feature values.

Conceptually, when predicting Match 10:

**Allowed: Matches 5–9**

**Not allowed: Match 10**

Model 5's xG features were built using prior information only.

---

# Cross-Season History

Team information does not necessarily disappear because the season identifier changes.

For rolling features, Football Copilot can preserve legitimate information from the previous season when predicting early matches in the following season.

For example, an established Premier League team's first fixture of 2025/26 can legitimately use information from its final fixtures of 2024/25.

Those previous-season matches had already occurred and would have been available at prediction time.

This is therefore not future leakage.

Promoted teams remain a special case because equivalent recent Premier League history may not exist.

---

# Fixture Reconciliation

External football datasets may use different:

- team names
- date formats
- identifiers
- competition structures
- season representations

Fixture reconciliation is the process of matching those external records to Football Copilot's canonical match history.

For Model 5, the historical observed-xG source contained FBref-derived Premier League data obtained through a free Kaggle dataset.

Football Copilot successfully reconciled:

**1,520 / 1,520 Premier League fixtures**

across 2021/22 through 2024/25.

This produced a consistent historical match/xG dataset before feature engineering.

---

# Cross-Source Calibration

Different xG providers can produce different numerical estimates for the same match because their underlying expected-goals models differ.

Therefore:

**1.5 xG from Provider A**

should not automatically be assumed to be directly equivalent to:

**1.5 xG from Provider B**

Model 5 encountered this because the historical Kaggle/FBref-derived dataset ended at 2024/25 while Understat was used for the 2025/26 out-of-time season.

The overlapping 2024/25 season was used to estimate the relationship between the two xG scales.

The resulting transformation was then frozen and applied to the 2025/26 Understat data.

This created a calibration bridge between the historical and future xG sources.

---

# Data Enrichment

Data enrichment means introducing genuinely new predictive information rather than repeatedly applying different algorithms or transformations to essentially the same underlying match-history information.

Following Models 3A, 3B and 4, Football Copilot changed the research question from:

> Which algorithm should be tried next?

to:

> Can genuinely richer football information improve predictive performance beyond Model 2?

Model 5 was the first formal data-enrichment experiment.

---

# Promotion Gate

A promotion gate is a performance requirement defined before a challenger is evaluated.

Its purpose is to reduce the temptation to reinterpret results after seeing them.

For Model 5's historical experiment, the pre-registered hurdle required:

- Accuracy >= 54.5%
- Log Loss <= 0.975
- Brier Score <= 0.580
- improvement in both Log Loss and Brier Score versus Model 2

Model 5 passed this historical gate.

That promoted it to stronger out-of-time validation rather than directly replacing Model 2.

For the 2025/26 out-of-time evaluation, Model 5 was required to:

- improve Log Loss
- improve Brier Score
- avoid an Accuracy deterioration greater than 1 percentage point

It failed this second promotion gate.

---

# Frozen Prediction

A prediction saved before the actual match result is known and subsequently left unchanged.

Frozen predictions are central to the 2026/27 live experiment.

They provide evidence of what the model genuinely predicted at the time rather than allowing historical predictions to be regenerated after results become available.

---

# Prospective Snapshot

A prospective snapshot is the saved set of predictions created before the outcomes being predicted are known.

A Football Copilot snapshot can preserve information including:

- fixtures
- predicted probabilities
- predicted outcomes
- predicted expected goals
- modal scorelines
- cold-start status
- generation time

This makes it possible to demonstrate exactly what Football Copilot predicted before the matches took place.

For example, the official GW3 snapshot is:

`data/live/predictions/2026_27_gw03_predictions.csv`

It was committed before the first GW3 fixture.

---

# Frozen Model

A model whose official live specification is deliberately kept unchanged during an evaluation period.

Model 2 is currently the frozen official model for the 2026/27 prospective experiment.

Experimental challengers can be developed separately without rewriting the official predictions.

This separation protects the integrity of the live evaluation.

---

# Champion Model

The Champion is the model currently retained as the official production baseline.

Football Copilot's current Champion is:

**Model 2**

It remains frozen through the initial five-Gameweek 2026/27 prospective evaluation period.

A challenger does not replace the Champion merely because it is more complex or because it performs better on one historical experiment.

---

# Challenger Model

A Challenger is an alternative model tested against the Champion.

Football Copilot has so far formally investigated:

- **Model 3A:** Dixon-Coles low-score correction
- **Model 3B:** Draw probability calibration
- **Model 4:** Direct 1X2 gradient boosting
- **Model 5:** Observed-xG enrichment

None has yet provided sufficient evidence to replace Model 2.

The purpose of a Challenger is to test a specific hypothesis, not simply to create another model.

---

# Shadow Challenger

A shadow challenger is a candidate model evaluated separately from the official production model.

It can undergo historical evaluation or potentially generate parallel prospective predictions without replacing the Champion.

This allows evidence to accumulate before a promotion decision is made.

Models 3A–5 did not produce sufficient evidence to replace Model 2.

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

# Prospective Evaluation

Prospective evaluation means generating predictions before future results are known and evaluating those exact frozen predictions afterwards.

This provides stronger evidence than simply regenerating predictions against historical data.

Football Copilot began its live prospective evaluation with the 2026/27 Premier League season.

The predictions are frozen before results are evaluated.

---

# Benchmark

A reference model or rule against which another model is compared.

A model should not be judged only by whether its Accuracy sounds impressive.

It should be compared with simpler alternatives.

Football Copilot uses benchmarks including simple historical outcome frequencies and majority-class predictions.

---

# Market Benchmark

Bookmaker probabilities provide a particularly demanding external benchmark because betting markets incorporate large amounts of information.

Historical Football Copilot analysis found that the market benchmark outperformed the current statistical model.

The market is therefore useful as an external comparison rather than automatically being incorporated into the prediction model.

This distinction allows Football Copilot to assess what predictive information its own football model captures independently.

---

# Model 2

Model 2 is the current frozen Champion.

It uses engineered features covering areas including:

- recent form
- longer-term form
- venue form
- season-to-date performance
- relative strength
- attacking performance
- defensive performance

Separate Poisson regressors estimate home and away expected goals.

An independent Poisson score matrix then produces:

- exact-score probabilities
- Home probability
- Draw probability
- Away probability

Its historical production validation reference is approximately:

- **Accuracy: 52.69%**
- **Log Loss: 0.9927**
- **Brier Score: 0.5927**

Model 2 remains the official model for the current live experiment.

---

# Model 3A

Model 3A tested whether low-score dependence in the independent Poisson architecture was responsible for the unusual Draw and modal-score behaviour.

It applied a Dixon-Coles low-score correction while keeping Model 2's expected-goal estimates unchanged.

Controlled historical testing covered 1,100 matches.

| Metric | Model 2 | Model 3A |
|---|---:|---:|
| Accuracy | 52.18% | 52.18% |
| Log Loss | 1.0037 | 1.0041 |
| Brier Score | 0.5999 | 0.6001 |
| Predicted Draws | 0 | 0 |
| Modal 1-1 Rate | 71.18% | 64.55% |

Model 3A reduced the modal 1-1 concentration but did not solve the Draw classification problem and did not improve the primary probability-quality metrics.

**Status: Rejected.**

---

# Model 3B

Model 3B tested whether Model 2's Draw probabilities were simply positioned too low relative to Home and Away.

It retained Model 2's expected-goal and Poisson architecture but applied a training-fitted adjustment to Draw probability.

The fitted multipliers were:

- 2023/24: 0.9824
- 2024/25: 0.9820
- 2025/26: 1.0117
- Mean: approximately 0.992

Controlled historical results:

- Accuracy: **52.18%**
- Log Loss: **1.0037**
- Brier Score: **0.5999**
- Predicted draws: **0**

The data did not support a material global Draw adjustment.

**Status: Rejected.**

---

# Model 4

Model 4 tested a substantially different architecture.

Rather than predicting expected goals and deriving outcomes through Poisson distributions, it used a gradient-boosted multiclass classifier to predict Home / Draw / Away directly.

It incorporated existing Model 2 information alongside:

- Elo
- relative-strength features
- form trends
- nonlinear interactions

Controlled historical results across 1,100 fixtures:

| Metric | Model 2 | Model 4 |
|---|---:|---:|
| Accuracy | 52.18% | 51.27% |
| Log Loss | 1.0037 | 1.0319 |
| Brier Score | 0.5999 | 0.6158 |

Model 4 predicted:

- 24 draws
- 7 correct draws
- 2.61% Draw recall
- 29.17% Draw precision

Changing the zero-draw behaviour did not improve overall predictive performance.

**Status: Rejected.**

---

# Model 5

Model 5 changed the research question from algorithm selection to data enrichment.

It retained Model 2's Poisson architecture but added **14 leakage-safe observed-xG features** to Model 2's existing 25 features.

The historical xG source was a free Kaggle dataset containing FBref-derived Premier League match data covering 2021/22 through 2024/25.

Football Copilot successfully reconciled:

**1,520 / 1,520 historical fixtures**

before constructing the xG features.

The locked xG feature set included information covering:

- 5-match xG created
- 5-match xG conceded
- 10-match xG created
- 10-match xG conceded
- xG difference
- attacking trends
- defensive trends

---

## Model 5 Historical Results

The controlled historical evaluation cohort contained:

**730 fixtures**

Results:

| Metric | Model 2 | Model 5 |
|---|---:|---:|
| Accuracy | 53.5616% | **54.5205%** |
| Log Loss | 0.9867 | **0.9731** |
| Brier Score | 0.5881 | **0.5786** |

Model 5 improved all three primary metrics and passed the pre-registered historical promotion gate.

**Historical status: PASS to out-of-time validation.**

Importantly, this did not automatically make Model 5 the new Champion.

---

## Model 5 Out-of-Time Results

The historical xG dataset ended at 2024/25.

Understat was therefore used as the free xG source for the untouched 2025/26 season.

Because FBref-derived and Understat xG are not directly identical, Football Copilot used the overlapping 2024/25 season to build a calibration bridge between the two sources.

The final locked 2025/26 evaluation cohort contained:

**370 fixtures**

Results:

| Metric | Model 2 | Model 5 |
|---|---:|---:|
| Accuracy | **49.4595%** | 47.8378% |
| Log Loss | 1.0375 | **1.0323** |
| Brier Score | 0.6233 | **0.6196** |

Model 5 continued to improve both probability-quality metrics.

However, Accuracy deteriorated by approximately:

**1.62 percentage points**

The pre-agreed tolerance allowed no more than a 1 percentage point deterioration.

**Final status: Out-of-time FAIL / Not promoted.**

Model 2 remains the Champion.

---

# What Models 3A–5 Tell Us

The challenger programme tested progressively different explanations for Model 2's limitations.

**Model 3A**

Question: Is low-score dependence the problem?

Result: Scoreline shape changed, but predictive performance did not improve.

**Decision: Rejected.**

**Model 3B**

Question: Are Draw probabilities simply too low?

Result: Historical evidence did not support a meaningful Draw adjustment.

**Decision: Rejected.**

**Model 4**

Question: Is the Poisson architecture itself the problem?

Result: Direct nonlinear 1X2 prediction performed worse.

**Decision: Rejected.**

**Model 5**

Question: Does genuinely richer observed-xG information improve Model 2?

Result: Strong historical improvement and modest future probability improvement, but insufficient out-of-time 1X2 Accuracy.

**Decision: Not promoted.**

The collective evidence does not support repeatedly creating new algorithms simply to search for a higher historical backtest score.

---

# Current Live Experiment

## Completed evaluation after GW2

After 20 genuinely prospective fixtures:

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

These observations generated the modelling questions investigated through Models 3A–5.

Model 2 was not retrospectively changed.

---

## GW3 Frozen, Awaiting Evaluation

The official Gameweek 3 prediction snapshot was frozen on:

**3 September 2026**

before the first GW3 fixture.

It contains:

- 10 fixtures
- 10 successful predictions
- 0 prediction failures
- 3 promoted-team cold-start fixtures
- 0 Draw selections as the highest-probability 1X2 outcome
- **7 modal 1-1 scorelines**

The official snapshot is:

`data/live/predictions/2026_27_gw03_predictions.csv`

GW3 has not yet been included in the live performance metrics because the Gameweek has not been evaluated.

This maintains the distinction between:

**predictions already made**

and:

**matches already evaluated**

---

# Initial Five-Gameweek Monitoring Period

Model 2 remains frozen through the first five Gameweeks of the 2026/27 live experiment.

At the end of GW5, Football Copilot should have approximately:

**50 genuinely prospective predictions**

available for analysis.

The next step will not automatically be another model.

Instead, Football Copilot will conduct a structured failure analysis.

---

# Failure Analysis

Failure analysis examines patterns in model errors rather than treating every incorrect prediction as equivalent.

The post-GW5 analysis will investigate areas including:

- prediction confidence
- close Home/Away probabilities
- Draw behaviour
- promoted teams and cold starts
- home/away effects
- market disagreement
- identifiable match characteristics
- situations where additional information may have changed the prediction

For example, it may investigate whether errors are concentrated among:

- low-confidence predictions
- evenly matched teams
- promoted teams
- particular probability ranges
- Draw-heavy situations
- fixtures where the model strongly disagrees with market expectations

The objective is to create an evidence-based **failure map**.

The next Challenger should then be selected because the evidence identifies a specific problem worth solving rather than because another machine-learning algorithm is available.

---

# Free and Reproducible Data

A core Football Copilot constraint is to build the project using free data and open-source/local technology wherever practical.

Potential future enrichment includes:

- Elo
- rest days
- fixture congestion
- matches played over previous 7/14 days
- richer home/away form
- goals
- shots
- shots on target
- corners
- observed xG
- richer team-strength measures

Player-level and availability information may also be investigated where a reliable, legal and reproducible free source can be established.

Paid football-data feeds are not currently part of the project.

This supports a broader Football Copilot research question:

> Can a credible football AI system be built using free data, open-source software and local AI?

---

# Current Modelling Position

As of the GW3 prediction freeze:

**Model 2 = Frozen Champion**

**Model 3A = Rejected**

**Model 3B = Rejected**

**Model 4 = Rejected**

**Model 5 = Historical pass / Out-of-time fail / Not promoted**

The next formal modelling decision point is:

**After Gameweek 5**

The guiding principle is:

> Model improvement should come from a clear hypothesis, genuinely useful information and out-of-sample evidence rather than repeated algorithm tuning.