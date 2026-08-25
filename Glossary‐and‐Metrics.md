# Football Copilot: Glossary & Metrics

A quick-reference guide to the main football, statistical and machine-learning terminology used throughout Football Copilot.

The purpose is to make the live 2026/27 experiment understandable without requiring a background in data science.

---

## 1X2 Prediction

A standard way of representing the three possible outcomes of a football match:

- **1** = Home win
- **X** = Draw
- **2** = Away win

Football Copilot assigns a probability to each outcome.

Example:

| Outcome | Probability |
|---|---:|
| Arsenal win | 71.7% |
| Draw | 17.0% |
| Coventry win | 11.3% |

The probabilities should total approximately 100%.

The **predicted outcome** is normally the outcome with the highest probability.

---

## Prediction Accuracy

Accuracy measures how often the model's highest-probability 1X2 prediction was correct.

For example:

- 10 matches predicted
- 5 outcomes predicted correctly
- Accuracy = 50%

Formula:

`Accuracy = Correct Predictions / Total Predictions`

Accuracy is intuitive, but it does not tell us how confident the model was or how good the complete probability forecast was.

For that reason Football Copilot also measures Log Loss and Brier Score.

---

## Random Baseline

With three possible 1X2 outcomes, choosing completely at random with equal probability would have an expected accuracy of approximately 33.3%.

However, football outcomes are not equally distributed.

A better test of Football Copilot is therefore to compare it with sensible baselines such as:

- Always predicting a home win
- Historical outcome frequencies
- Bookmaker market probabilities

Simply beating 33.3% does not demonstrate that a football prediction model is useful.

---

## Log Loss

Log Loss measures the quality of the probabilities produced by the model.

It rewards the model for assigning high probability to events that actually happen and heavily penalises confident predictions that turn out to be wrong.

**Lower is better.**

Example:

If Football Copilot predicts:

`Arsenal win = 72%`

and Arsenal win, that is rewarded.

If Football Copilot predicts:

`Arsenal win = 90%`

but Arsenal lose, the model receives a much larger penalty because it was confidently wrong.

This makes Log Loss more informative than accuracy alone.

### Football Copilot reference

Historical Model 2 Log Loss:

`0.9927`

GW1 2026/27:

`1.0212`

---

## Brier Score

The Brier Score is another measure of probability accuracy.

It measures the squared difference between the probabilities predicted by the model and what actually happened.

**Lower is better.**

A model is rewarded when its probabilities are close to reality and penalised when they are badly calibrated.

Unlike simple prediction accuracy, the Brier Score considers all three Home / Draw / Away probabilities.

### Football Copilot reference

Historical Model 2 Brier Score:

`0.5927`

GW1 2026/27:

`0.6109`

---

## Expected Goals / xG

Expected Goals, normally abbreviated to **xG**, represents an estimate of the number of goals a team is expected to score.

In Football Copilot, the prediction model produces expected goal values for each team.

Example:

`Arsenal 2.37 - 0.83 Coventry`

This means the model estimates approximately:

- Arsenal expected goals: 2.37
- Coventry expected goals: 0.83

These values are then used by the Poisson model to calculate probabilities for different scorelines.

### Important distinction

Football Copilot's predicted expected goals should not automatically be confused with traditional **shot-based xG**.

Traditional xG models estimate the probability of individual shots becoming goals using information such as shot location, angle and type.

Football Copilot's current values are **model-predicted expected team goals for the fixture**.

---

## Poisson Model

The Poisson distribution is a statistical method commonly used for modelling the number of times an event occurs.

In Football Copilot it is used to estimate the probability of each team scoring different numbers of goals.

For example, if Arsenal have expected goals of 2.37, the model can estimate the probability of Arsenal scoring:

- 0 goals
- 1 goal
- 2 goals
- 3 goals
- 4 goals
- etc.

Combining the home and away goal distributions creates a score probability matrix.

---

## Most Likely Scoreline

The scoreline with the highest individual probability in the Poisson score matrix.

For example:

`Most likely scoreline: 2-0`

This does **not necessarily have to agree with the predicted 1X2 outcome**.

For example, Football Copilot could produce:

`Home win: 45%`
`Draw: 25%`
`Away win: 30%`

but:

`Most likely individual score: 1-1`

This is possible because the 45% home-win probability is spread across many scores such as 1-0, 2-0, 2-1, 3-1 etc., while 1-1 can still be the single most probable individual score.

---

## Mean Absolute Error / MAE

MAE measures the average size of prediction errors without considering whether the model predicted too high or too low.

**Lower is better.**

Football Copilot uses MAE when evaluating goal predictions.

For example:

`Predicted home goals = 1.7`
`Actual home goals = 3`

Absolute error:

`|1.7 - 3| = 1.3`

These errors are averaged across all fixtures.

GW1 currently tracks:

- Home Goals MAE
- Away Goals MAE
- Total Goals MAE

---

## Calibration

Calibration asks whether predicted probabilities correspond to how frequently events actually occur.

For example, across a sufficiently large sample:

> Teams given approximately a 70% probability of winning should win approximately 70% of those matches.

A model can have reasonable prediction accuracy while still being poorly calibrated.

This is one reason Football Copilot tracks probability metrics as well as simple accuracy.

---

## Walk-Forward Validation

Walk-forward validation evaluates a prediction model using only information that would have been available at the time of each prediction.

Conceptually:

`Train on past → predict future → move forward → repeat`

This is particularly important for football because using future information when predicting historical matches would create **data leakage**.

Football Copilot's historical Model 2 validation used 1,061 matches.

---

## Data Leakage / Look-Ahead Bias

Data leakage occurs when information unavailable at prediction time accidentally enters the model.

For example:

Using statistics calculated after a match to predict that same match would invalidate the experiment.

Football Copilot therefore freezes its live Gameweek predictions before matches are played.

---

## Frozen Prediction

A prediction snapshot saved before the relevant matches take place and subsequently left unchanged.

For the 2026/27 live experiment:

`Generate → Save → Freeze → Play matches → Evaluate`

This creates an auditable record and prevents predictions being retrospectively changed after results are known.

---

## Cold Start

A cold-start problem occurs when the model has insufficient historical data for something new.

For Football Copilot this is particularly relevant to teams newly promoted to the Premier League.

They do not have recent Premier League history that can be treated in exactly the same way as established teams.

Football Copilot therefore creates promoted-team priors using historical Championship-to-Premier-League translation.

---

## Prior

A prior is an initial estimate used before sufficient new evidence becomes available.

For newly promoted teams, Football Copilot uses translated Championship performance combined with a historical Premier League baseline.

As genuine 2026/27 Premier League matches accumulate, future versions of the system can progressively rely more heavily on current Premier League evidence.

---

## Shrinkage

Shrinkage combines an uncertain estimate with a more stable baseline.

Football Copilot's current promoted-team methodology uses:

`75% translated Championship performance`

plus

`25% historical Premier League baseline`

The 75/25 weighting was selected through historical backtesting rather than chosen arbitrarily.

---

## Backtesting

Backtesting means testing a methodology against historical situations where the eventual outcomes are already known.

Football Copilot used historical promoted teams to test different cold-start weighting strategies before applying the approach to the 2026/27 promoted teams.

Backtesting is different from the current live experiment because the live results are genuinely unseen when predictions are frozen.

---

## Benchmark

A benchmark provides something against which model performance can be compared.

Football Copilot uses or plans to use several benchmarks:

1. Historical Model 2 performance
2. Random baseline
3. Always-home baseline
4. Historical outcome-frequency baseline
5. Bookmaker market

The objective is not merely to achieve a high-looking accuracy number, but to determine whether the model provides predictive value compared with simpler alternatives.

---

## Market Benchmark

Bookmaker odds contain information about the market's collective assessment of match outcomes.

After adjusting for the bookmaker margin, odds can be converted into implied Home / Draw / Away probabilities.

Football Copilot historically compares Model 2 with this market benchmark.

### Historical validation

| Model | Accuracy |
|---|---:|
| Football Copilot Model 2 | 52.69% |
| Market benchmark | 54.48% |

The market therefore remains an important benchmark for future model development.

---

## Model 2

Model 2 is the current production prediction model used for the 2026/27 live experiment.

It is based on Poisson regression and uses football features including:

- Recent goals scored and conceded
- Recent points per game
- 10-match performance
- Home/away venue performance
- Season-to-date strength
- Goal difference
- Relative team strength
- Attack-versus-defence measures

The model is deliberately being kept stable during the initial live monitoring period so that its prospective performance can be evaluated fairly.

---

## Live Prospective Evaluation

Prospective evaluation means making predictions **before knowing the outcome** and evaluating them afterwards.

This is the central principle of the Football Copilot 2026/27 experiment.

Each Gameweek follows:

`Fixtures → Prediction → Freeze → Matches → Results → Evaluation`

This provides a stronger test than repeatedly modifying a model against historical data until its historical results look good.

---

## Current Live Experiment

After GW1 of the 2026/27 experiment:

| Metric | Model 2 Historical | GW1 |
|---|---:|---:|
| 1X2 Accuracy | 52.69% | 50.0% |
| Log Loss | 0.9927 | 1.0212 |
| Brier Score | 0.5927 | 0.6109 |

GW1 contains only 10 matches, so these figures should **not** be interpreted as evidence that model performance has materially improved or deteriorated.

The objective is to accumulate evidence across the season.