# run_model

**What's the running equivalent of bench 225?**

This repo answers that question using the same worldwide Monte Carlo methodology as the
[bench model](https://github.com/Burgeoned/bench_model). Instead of asking "what feels
equivalent," we ask: *at what 5K time do the same number of people qualify worldwide?*

The answer is **sub-19:03**. About 9.2 million people globally run faster than that —
nearly identical to the 9.3 million who can bench 225.

---

## What's in here

| File | What it is |
|---|---|
| `run_world_model.ipynb` | Main notebook — distributions, MC, equivalence, all charts |
| `METHODOLOGY.md` | Step-by-step walkthrough of every decision in the model |
| `*.png` | Output charts (run notebook to regenerate) |

---

## The approach in one paragraph

Running participation rates differ enormously by region — 16% of Australians run
regularly, 3% of South Asians. Speed distributions differ too. So we built 10
separate regional models, each with its own participation rate and its own log-normal
speed distribution anchored to Parkrun 2023 global data. Then we ran 100,000
Monte Carlo simulations, varying assumptions within each region's uncertainty range,
and took the median of all outcomes. To find the running equivalent of a bench
milestone, we scanned 5K thresholds in 0.05-minute steps until the worldwide runner
count matched the worldwide bench count from the companion bench model.

Full details → [METHODOLOGY.md](METHODOLOGY.md)

---

## Key numbers

| Bench milestone | Worldwide count | Running equivalent | Runner count |
|---|---|---|---|
| 225 lbs (2 plates) | 9.27M | sub-19:03 | 9.21M |
| 315 lbs (3 plates) | 1.08M | sub-15:35 | 1.08M |
| 405 lbs (4 plates) | 0.12M | sub-14:50 | 0.12M |

All counts are median estimates from 100,000 MC trials. Bench counts from
`bench_world_model` (companion repo). Denominator: 4.1 billion people aged 18–65.

---

## Data sources

- **Parkrun 2023 global report** — running speed distributions (male median 26:30, female 31:30)
- **OpenPowerlifting** — 3.9M bench records for competitive distribution fit
- **NSCA normative data** — casual gym-goer strength baseline
- **WHO / Strava / Eurobarometer / national sport surveys** — regional running participation rates
- **UN World Population Prospects 2022** — regional population denominators

---

## Reproducing the results

1. Clone the repo
2. Install dependencies: `pip install numpy pandas matplotlib scipy`
3. Open `run_world_model.ipynb` and run all cells in order
4. Charts save as `*.png` in the same directory

No external data files needed — all distribution parameters are hardcoded from
published sources (cited in notebook and METHODOLOGY.md).

---

## Part 2

[hybrid_model](https://github.com/Burgeoned/hybrid_model) — what fraction of people
can bench 225 AND run sub-19 simultaneously? The two fight each other. That repo
quantifies the gap (the "hybrid tax") using an analytical bivariate normal.
