# Is it the game or the bedtime? 🏀🎾😴
### 120 days of my Whoop data

**DSA 210 – Introduction to Data Science · Term Project · Polat Aksoy**

> 🚧 Work in progress. EDA and hypothesis tests are done. A simple prediction model is coming next.

---

## The question

I play basketball for my university team, I play padel with friends, and I go to the gym.
I have worn a Whoop band since August 2026. Every morning it gives me a **recovery score (0–100%)**.

I want to find out:

> **What lowers my recovery more: the sport I play, or the time I go to bed?**

## Short answer

**The bedtime.** My recovery is clearly linked to **when** and **how long** I sleep.
The **type of sport** and **how hard my day was** did not make a significant difference.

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
| H4 | Does a harder day (strain) lower next-day recovery? | Spearman ρ | ρ ≈ −0.10, p ≈ 0.30 | ❌ Fail to reject |

α = 0.05. H1 and H2 also pass the Bonferroni limit (0.05 / 4 = 0.0125).

### 3. The padel story 🎾

My recovery after padel days is the lowest (57.5%), but padel games usually start after 9 PM or after midnight.
After padel I fell asleep after 4 AM on **56%** of nights, compared with **30%** after other days.
A chi-square test for this link is **borderline** (p ≈ 0.08, or 0.04 without continuity correction), so it is only a hint.

![Padel and bedtime](figures/padel_bedtime_recovery.png)

When I still slept before 4 AM after padel, my recovery was high (~71%, n = 7).
When padel ended with a late night, it was low (~47%, n = 9).
The groups are small, but it fits the main result: **it's the bedtime, not the game.**

---

## Limitations

- Data from **one person** over **120 days**: the results are about me.
- **Observational** data: I can show relationships, not causes.
- Whoop scores are **estimates** from a wrist sensor.
- Some groups are small (16 padel days).

---

## Project plan

- [x] Export my Whoop data
- [x] Clean the data and do EDA
- [x] Hypothesis tests
- [ ] Simple model to predict next-day recovery
- [ ] Final summary and conclusions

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
├── notebooks/     # 01_eda.ipynb, 02_hypothesis_tests.ipynb
├── figures/       # saved plots
├── requirements.txt
└── README.md
```

*Note: The Whoop journal export is not included because it contains private answers and only covers a few days.*
