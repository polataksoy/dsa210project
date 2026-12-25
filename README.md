# Is it the game or the bedtime? 🏀🎾😴
### 120 days of my Whoop data

**DSA 210 – Introduction to Data Science · Term Project · Polat Aksoy**

---

## The question

I play basketball for my university team, I play padel with friends, and I go to the gym.
I have worn a Whoop band since August 2026. Every morning it gives me a **recovery score (0–100%)**.

I want to find out:

> **What lowers my recovery more: the sport I play, or the time I go to bed?**

## Short answer

**Mostly the sleep length.** How long I sleep is the clearest factor: about **+7 recovery points per extra hour of sleep**.
Late nights go with lower recovery, but mostly because they are also **shorter nights**. The separate effect of bedtime is unclear.
I found **no clear effect** of the sport I played or of how hard my day was.

![Summary](figures/summary.png)

---

## The data

All data is **my own**, exported from the Whoop app (12 Aug – 9 Dec 2026, 120 days).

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
| H1 | Is recovery lower when I fall asleep after 4 AM? | Welch t-test + Mann-Whitney U | **67% vs 57%**, p < 0.01, d ≈ 0.58 | ✅ Reject H0 |
| H2 | Is more sleep related to higher recovery? | Spearman ρ | **ρ ≈ 0.39**, p < 0.001 | ✅ Reject H0 |
| H3 | Does next-day recovery depend on the sport (rest / gym / basketball / padel)? | ANOVA + Kruskal-Wallis | p > 0.4, η² ≈ 0.02 | ❌ Fail to reject |
| H4 | Does a harder day (strain) lower next-day recovery? | Spearman ρ | ρ ≈ −0.10, p ≈ 0.30 | ❌ No clear link found |
| H5 | Does bedtime still matter once sleep length is known? | Multiple linear regression | sleep **+7.2 / hour** (p < 0.001); bedtime −1.8 / hour (p ≈ 0.26) | Sleep: clear ✅ · Bedtime: unclear ⚠️ |

α = 0.05. H1, H2 and the sleep effect in H5 also pass the Bonferroni limit (0.05 / 5 = 0.01).

**Why H5 matters:** H1 and H2 look at bedtime and sleep **one at a time**, but they are connected:
when I go to bed late, I also sleep less (ρ = −0.46; 6.6 vs 7.1 hours on average).
In one regression with both, sleep length stays strong and the bedtime effect becomes small and not significant.
With a yes/no "after 4 AM" variable instead, late nights are about −6.5 points (p ≈ 0.045), which is only **borderline**.
So the bedtime effect may be small, but I cannot say it is zero.

### 3. The padel story 🎾

My recovery after padel days is the lowest (57.5%), but padel games usually start after 9 PM or after midnight.
After padel I fell asleep after 4 AM on **56%** of nights, compared with **30%** after other days.
A chi-square test for this link is **borderline** (p ≈ 0.08, or 0.04 without continuity correction), so it is only a hint.

![Padel and bedtime](figures/padel_bedtime_recovery.png)

When I still slept before 4 AM after padel, my recovery was high (~71%, n = 7).
When padel ended with a late night, it was low (~47%, n = 9).
The groups are small, but the low recovery seems linked to the **late nights after padel** (and the shorter sleep that comes with them), not to the game itself.

### 4. Can I predict my recovery? ([`03_model.ipynb`](notebooks/03_model.ipynb))

I tried to guess my morning recovery using only what I know when I wake up (last night's sleep, bedtime, and yesterday's sports).
I did **not** use HRV or resting heart rate, because Whoop calculates recovery from them (that would be cheating).
Models were tested in time order (time-series cross-validation), so they never learn from the future.

| Model | Inputs | Average error (CV MAE) |
|---|---|---|
| Baseline | always guess my average | 14.7 points |
| **A: Linear regression** | **sleep hours + bedtime** | **13.5 points** ✅ best |
| B: Linear regression | sleep + yesterday's strain, sport, recovery | 14.2 points |
| C: Random forest | sleep + yesterday's strain, sport, recovery | 14.4 points |

![Model predictions](figures/model_predictions.png)

- Recovery is **hard to predict** without HRV. **Sleep helps a bit**: the best model is about 1 point better than the baseline.
- In cross-validation, adding sport information did **not** improve the predictions.
- On a single test period (the last 20% of days), the random forest was a little better (MAE 13.8 vs 14.7 for Model A).
  This did not hold in cross-validation, and all the differences are small, so I do not treat it as a real improvement.

**What does the model really use?** (permutation importance, averaged over the 5 time-series folds)

<img src="figures/feature_importance.png" width="550">

- **Sleep hours** is by far the most important input. All sport columns are close to zero.
- **Bedtime** adds almost nothing once sleep length is known, which matches H5.

---

## Conclusions

1. **Sleep length is the clearest factor** for my recovery: about +7 points per extra hour of sleep, in both the tests and the model.
2. **Late nights go with lower recovery**, but mostly because they are shorter nights. Whether the time itself matters is **unclear**.
3. **I found no clear effect** of the type of sport or of how hard my day was. This does not prove there is no effect: some groups are small.
4. The **padel** result looks like a late-night effect, not a padel effect, but the sample is small.
5. **Predicting recovery without HRV is hard.** Sleep information helps a little; sport information did not help.

## Limitations

- Data from **one person** over **120 days**: the results are about me.
- **Observational** data: I can show relationships, not causes.
- Whoop scores are **estimates** from a wrist sensor.
- Some groups are small (16 padel days), so small effects may be missed.
- **"Not significant" does not mean "no effect"**: H3 and H4 only show that I could not find a clear effect in my data.
- The 4 AM cut-off was chosen after looking at the data (close to my median bedtime), so results based on it should be read with care.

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
├── notebooks/     # 01_eda, 02_hypothesis_tests, 03_model
├── figures/       # saved plots
├── requirements.txt
└── README.md
```

*Note: The Whoop journal export is not included because it contains private answers and only covers a few days.*
