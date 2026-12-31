# Is it the game or the bedtime?
### 120 days of my Whoop data

DSA 210 – Introduction to Data Science · Term Project · Polat Aksoy

---

## The question

I play basketball for my university team, I play padel with friends, and I go to the gym.
I have worn a Whoop band since August 2026. Every morning it gives me a recovery score (0–100%).

> What lowers my recovery more: the sport I play, or the time I go to bed?

## Short answer

**Mostly the sleep length.** Each extra hour of sleep goes with about +7 recovery points.
Late nights go with lower recovery too, but they are also shorter nights, and once sleep length is taken into account the bedtime effect is unclear.
I found no clear effect of the sport I played or of how hard my day was.

![Summary](figures/summary.png)

---

## The data

All data is my own, exported from the Whoop app (12 Aug – 9 Dec 2026, 120 days).

| File | What is inside |
|---|---|
| `data/physiological_cycles.csv` | One row per day: recovery, HRV, resting heart rate, strain, sleep |
| `data/sleeps.csv` | Sleep details: duration, sleep stages, efficiency |
| `data/workouts.csv` | Every workout: type (basketball, padel, gym…), time, strain, heart rate zones |

Workouts in the data: 21 basketball, 17 padel, 45 gym and 59 walking sessions.

---

## What I found

### 1. Exploring the data ([`01_eda.ipynb`](notebooks/01_eda.ipynb))

| | |
|---|---|
| ![Recovery over time](figures/recovery_over_time.png) | ![Sleep vs recovery](figures/sleep_vs_recovery.png) |
| ![Bedtime vs recovery](figures/bedtime_vs_recovery.png) | ![Sport vs next-day recovery](figures/sport_vs_next_recovery.png) |

### 2. Hypothesis tests ([`02_hypothesis_tests.ipynb`](notebooks/02_hypothesis_tests.ipynb))

| # | Question | Test | Result | Decision |
|---|---|---|---|---|
| H1 | Is recovery lower when I fall asleep after 4 AM? | Welch t-test + Mann-Whitney U | 67% vs 57%, p < 0.01, d ≈ 0.58 | Reject H0 |
| H2 | Is more sleep related to higher recovery? | Spearman ρ | ρ ≈ 0.39, p < 0.001 | Reject H0 |
| H3 | Does next-day recovery depend on the sport (rest / gym / basketball / padel)? | ANOVA + Kruskal-Wallis | p > 0.4, η² ≈ 0.02 | Fail to reject H0 |
| H4 | Does a harder day (strain) lower next-day recovery? | Spearman ρ | ρ ≈ −0.10, p ≈ 0.30 | Fail to reject H0 (no clear link) |
| H5 | Does bedtime still matter once sleep length is known? | Multiple linear regression | sleep +7.2 per hour (p < 0.001); bedtime −1.8 per hour (p ≈ 0.26) | Sleep: clear. Bedtime: unclear |

α = 0.05. H1, H2 and the sleep effect in H5 also pass the Bonferroni limit (0.05 / 5 = 0.01).

H1 and H2 look at bedtime and sleep one at a time, but the two are connected: when I go to bed late, I also sleep less (ρ = −0.46; 6.6 vs 7.1 hours on average).
H5 puts both into one regression. Sleep length stays strong, and the bedtime effect becomes small and not significant.
With a yes/no "after 4 AM" variable instead, late nights are about −6.5 points (p ≈ 0.045), which is borderline.
So the bedtime effect may be small, but I cannot say it is zero.

### 3. Padel and late nights

My recovery after padel days is the lowest (57.5%), but my padel games usually start after 9 PM or after midnight.
After padel I fell asleep after 4 AM on 56% of nights, compared with 30% after other days.
A chi-square test for this link is borderline (p ≈ 0.08, or 0.04 without continuity correction), so I treat it as a hint only.

![Padel and bedtime](figures/padel_bedtime_recovery.png)

When I still fell asleep before 4 AM after padel, my next-day recovery was about 71% (n = 7).
When padel ended with a late night, it was about 47% (n = 9).
The groups are small, but the low recovery seems to go with the late nights after padel and the shorter sleep that comes with them, not with the game itself.

### 4. Can I predict my recovery? ([`03_model.ipynb`](notebooks/03_model.ipynb))

I tried to guess my morning recovery using only what I know when I wake up: last night's sleep, my bedtime, and yesterday's sports.
I did not use HRV or resting heart rate, because Whoop calculates recovery from them, so using them would be cheating.

I followed the supervised learning workflow from class: I kept the last 24 days as a test set, chose the model with time-series cross-validation on the first 95 days only (so a model never learns from the future), and then tested once.

| Model | Inputs | CV MAE (training days) | Test MAE | Test R² |
|---|---|---|---|---|
| Baseline | always guess my average | 14.1 | 16.1 | −0.02 |
| A: Linear regression | sleep hours + bedtime | 12.8 (best, chosen) | 14.7 | 0.14 |
| B: Linear regression | sleep + yesterday's strain, sport, recovery | 14.4 | 14.8 | 0.12 |
| C: Random forest | sleep + yesterday's strain, sport, recovery | 14.0 | 13.8 | 0.21 |

![Model predictions](figures/model_predictions.png)

Recovery is hard to predict without HRV. The chosen model (sleep only) beats the baseline by about 1.4 points on the test days, and its R² is low.
In cross-validation, adding sport information made the predictions worse, not better.
The random forest was a little better on the 24 test days, but it was worse in cross-validation and all the differences are small, so I do not count it as a real improvement.

Permutation importance, averaged over the 5 time-series folds of the training days, shows which inputs the random forest uses:

<img src="figures/feature_importance.png" width="550">

Sleep hours is the most important input by a wide margin. All the sport columns are close to zero.
Bedtime adds almost nothing once sleep length is known, which matches H5.

### 5. My recovery as a time series ([`04_time_series.ipynb`](notebooks/04_time_series.ipynb))

My recovery is one value per day, so I also checked it with the time series tools from class.

| Check | Method | Result |
|---|---|---|
| Trend over 120 days? | Decomposition + Spearman (day number vs recovery) | No clear trend (ρ ≈ −0.11, p ≈ 0.25) |
| Memory from day to day? | ACF + Ljung-Box (lags 7 and 14) | No clear memory (p ≈ 0.29 and 0.21) |
| Stationary? | ADF + KPSS | Yes, both tests agree |
| Weekly pattern? | Kruskal-Wallis across days of the week | Saturday morning (after Friday night) is lowest, about 54.5% vs 61–69%, but not significant (p ≈ 0.18) |
| Can ARIMA forecast it? | Last 24 days as test, compared with baselines | No: ARIMA models (MAE ≈ 16.0) are no better than guessing the average (16.1) |

![Time series forecast](figures/ts_forecast.png)

My recovery moves from day to day without a clear pattern over time, so there is little for a time series model to use.
The missing memory also supports treating the days as independent in the hypothesis tests.
To explain my recovery I need information about each night, and that was mainly sleep length.

---

## Conclusions

1. Sleep length is the clearest factor for my recovery: about +7 points per extra hour of sleep, in both the tests and the model.
2. Late nights go with lower recovery, but a large part of this seems to come from the shorter sleep that goes with them. Whether the time itself matters is unclear.
3. I found no clear effect of the type of sport or of how hard my day was. This does not prove there is no effect, because some groups are small.
4. The padel result looks like a late-night effect rather than a padel effect, but the sample is small.
5. Predicting recovery without HRV is hard. Sleep information helps a little; sport information did not help.
6. As a time series, my recovery has no clear trend, memory or weekly pattern, and the ARIMA models I tried did not forecast it better than the average.

## Limitations

- The data comes from one person over 120 days, so the results are about me.
- It is observational data: it shows relationships, not causes.
- Whoop scores are estimates from a wrist sensor.
- Some groups are small (16 padel days), so small effects may be missed.
- A non-significant result does not mean there is no effect. H3 and H4 only show that I could not find a clear effect in my data.
- I chose the 4 AM cut-off after looking at the data (it is close to my median bedtime), so results based on it should be read with care.
- 120 days (about 17 weeks) is short for a time series, so a small weekly effect could be missed.

---

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

## Repo structure

```
dsa210project/
├── data/          # my Whoop export (CSV)
├── notebooks/     # 01_eda, 02_hypothesis_tests, 03_model, 04_time_series
├── figures/       # saved plots
├── requirements.txt
└── README.md
```

The Whoop journal export is not included because it contains private answers and only covers a few days.
