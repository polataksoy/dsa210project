# Is it the game or the bedtime? 🏀🎾😴
### 120 days of my Whoop data

**DSA 210 – Introduction to Data Science · Term Project · Polat Aksoy**

> 🚧 Work in progress. EDA is done. Hypothesis tests and a simple prediction model are coming next.

---

## The question

I play basketball for my university team, I play padel with friends, and I go to the gym.
I have worn a Whoop band since August 2026. Every morning it gives me a **recovery score (0–100%)**.

I want to find out:

> **What lowers my recovery more: the sport I play, or the time I go to bed?**

---

## The data

All data is **my own**, exported from the Whoop app (12 Aug – 9 Dec 2026, 120 days).

| File | What is inside |
|---|---|
| `data/physiological_cycles.csv` | One row per day: recovery, HRV, resting heart rate, strain, sleep |
| `data/sleeps.csv` | Sleep details: duration, sleep stages, efficiency |
| `data/workouts.csv` | Every workout: type (basketball, padel, gym…), time, strain, heart rate zones |

Activities in the data: 21 basketball, 17 padel, 45 gym and 59 walking sessions.

---

## First findings (EDA)

| | |
|---|---|
| ![Recovery over time](figures/recovery_over_time.png) | ![Sleep vs recovery](figures/sleep_vs_recovery.png) |
| ![Bedtime vs recovery](figures/bedtime_vs_recovery.png) | ![Sport vs next-day recovery](figures/sport_vs_next_recovery.png) |

- 😴 **More sleep → better recovery.**
- 🌙 **Late nights hurt.** Average recovery is **67%** when I fall asleep before 4 AM and **57%** when I fall asleep after 4 AM.
- 🎾 **Recovery is lowest after padel days (57.5%)**, but padel games are often played after midnight. After padel I fell asleep after 4 AM on 56% of nights, compared with 17–37% after other days.
- 🏀 Next-day recovery after basketball, gym and rest days is almost the same (~64–65%).

➡️ Full analysis: [`notebooks/01_eda.ipynb`](notebooks/01_eda.ipynb)

---

## Hypotheses (to be tested)

1. **H1:** My recovery is lower when I fall asleep after 4 AM.
2. **H2:** Longer sleep is related to higher recovery.
3. **H3:** My next-day recovery is different depending on the sport (rest / gym / basketball / padel).
4. **H4:** Day strain predicts next-day recovery.

---

## Project plan

- [x] Export my Whoop data
- [x] Clean the data and do EDA
- [ ] Hypothesis tests (`02_hypothesis_tests.ipynb`)
- [ ] Simple model to predict next-day recovery
- [ ] Final summary and conclusions

---

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_eda.ipynb
```

## Repo structure

```
dsa210project/
├── data/          # my Whoop export (CSV)
├── notebooks/     # analysis notebooks
├── figures/       # saved plots
├── requirements.txt
└── README.md
```

*Note: The Whoop journal export is not included because it contains private answers and only covers a few days.*
