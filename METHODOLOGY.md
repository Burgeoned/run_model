# Methodology — run_model

How we got from "what's the running equivalent of bench 225?" to a specific number,
and why each decision was made the way it was.

---

## 1. The question and why it's hard

"What's the running equivalent of bench 225?" sounds simple. The trap is assuming
there's one number you can look up. There isn't, for two reasons:

**The world isn't America.** Most fitness data is Western. But East Asia has a 128 lb
average bench (vs 163 lb in North America), South Asia is 113 lb. Running is the
same problem — 16% of Australians run regularly, 3% of South Asians. If you use
American numbers for a worldwide estimate, you're off by a factor of 2–4.

**"Equivalent" is ambiguous.** We could match by feel, by training demand, by
physiological stress. We chose to match by *worldwide rarity* — find the run time
where the same count of people qualify globally as can bench 225. This is
defensible, reproducible, and avoids the incommensurability problem of comparing
a 1-rep max to sustained aerobic output.

---

## 2. Choosing the running population

We use **Parkrun** as the baseline. Parkrun is a free weekly timed 5K run in
parks worldwide — 8M+ participants, 23 countries, 2023 global report publicly
available. It's the closest thing to a standardized global running dataset.

Parkrun skews toward regular, motivated runners (you have to show up, register,
and run a timed effort). It is not a random sample of all adults. We treat it as
the *casual practitioner* baseline — the running equivalent of someone who goes
to the gym consistently but doesn't compete.

**Parkrun 2023 global parameters used:**
- Male: P10 = 20.5 min, median = 26.5 min, P90 = 37.0 min
- Female: P10 = 24.5 min, median = 31.5 min, P90 = 44.5 min

For competitive runners (road race entrants), we used a separate, faster distribution
fit from RunRepeat 2023 US 5K data — median 20.5 min male, 25.0 min female.

---

## 3. Fitting a log-normal distribution

Both running times and bench press weights follow a **log-normal distribution**.
This means the log of the values is normally distributed, which is appropriate because:

- There's a hard physical floor (you can't run a negative time or lift negative weight)
- The right tail is long (a few people are dramatically better than average)
- It fits sports performance data well empirically

**How we fit it:** given three percentiles (P10, P50, P90), we solve for the two
log-normal parameters (mu = log of median, sigma = spread in log-space):

```python
sigma = (log(P90) - log(P10)) / (2 * norm.ppf(0.90))
mu    = log(median)
```

`norm.ppf(0.90)` is the 90th percentile of a standard normal (≈ 1.282). This gives
us sigma directly from the spread between the 10th and 90th percentiles. Mu is just
the log of the median.

Once we have mu and sigma, the fraction of people who run faster than time T is:

```python
P(time <= T) = norm.cdf((log(T) - mu) / sigma)
```

---

## 4. Regional structure

A single global distribution would be wrong because participation rates and speed
distributions vary dramatically by region. We split into 10 regions:

| Region | Population (18-65) | Run participation | Source |
|---|---|---|---|
| North America | 111M | 12% | SFIA 2022 active runner estimates |
| Europe | 252M | 14% | Eurobarometer 2022 |
| Russia / C. Asia | 92M | 8% | estimated blend of urban/rural |
| East Asia | 570M | 11% | China Athletics Association + Japan/Korea data |
| Latin America | 201M | 7% | IBGE Brazil 2022 |
| Middle East / N. Africa | 161M | 4% | WHO EMRO physical activity data |
| South Asia | 562M | 3% | WHO SEARO physical activity surveys |
| SE Asia | 275M | 6% | Singapore/Malaysia race data, broader regional estimates |
| Sub-Saharan Africa | 268M | 3% | urban fitness culture only, transport running excluded |
| Oceania | 11M | 16% | Running Australia + Parkrun density |

**Participation rate** = fraction of the regional adult population who run regularly
(consistent weekly running, not just "ran once"). Modeled as a triangular distribution
with a mode (best estimate), low, and high to capture uncertainty.

**Speed distribution:** we use the global Parkrun parameters for all regions, with
±8% uncertainty on the median and ±15% on sigma. This is a simplification — regional
speed distributions likely differ somewhat — but we don't have regional Parkrun
breakdowns, and the ±8% uncertainty captures the plausible range.

---

## 5. Monte Carlo simulation

Instead of computing a single point estimate, we run **100,000 simulations**. In each
simulation:

1. Each region's participation rate is drawn from its triangular distribution
2. The global median run speed is drawn from Uniform(median × 0.92, median × 1.08)
3. The global sigma is drawn from Uniform(sigma × 0.85, sigma × 1.15)
4. For each region: `runners = population × participation_rate × sex_fraction`
5. `P(faster than T) = norm.cdf((log(T) - log(median)) / sigma)`
6. `count_at_T = sum over regions of (runners × P(faster than T))`

After 100,000 simulations, we report:
- **Median** of the 100,000 counts — our headline number
- **2.5th and 97.5th percentiles** — the 95% confidence interval

This approach is honest: instead of pretending we know participation rates exactly,
we propagate the uncertainty through to the final count.

```python
N_SIM = 100_000
# draw participation rates per region per simulation
run_s = rng.triangular(lo, mode, hi, size=(N_SIM, n_regions))
# draw speed distribution uncertainty
mmed_s = rng.uniform(pkr_m_med * 0.92, pkr_m_med * 1.08, size=(N_SIM, 1))
m_sig_s = rng.uniform(pkr_m_sig * 0.85, pkr_m_sig * 1.15, size=(N_SIM, 1))
# compute counts
pm = norm.cdf((log(T) - log(mmed_s)) / m_sig_s)
counts = (male_runners * pm + female_runners * pf).sum(axis=1)
```

---

## 6. Bench counts — where they come from

We do **not** recompute bench counts from scratch here. That work was done in
`bench_world_model` (companion repo), which uses the same 10-region MC structure
but calibrated to OpenPowerlifting data and NSCA gym-goer normative data, with
separate male and female bench-press fractions per region.

The bench counts used in this notebook:

| Milestone | Total | Male | Female | 95% CI |
|---|---|---|---|---|
| 225 lbs | 9.27M | 9.22M | 0.035M | 5.4–13.8M |
| 315 lbs | 1.08M | 1.075M | 0.001M | 0.33–2.42M |
| 405 lbs | 0.12M | 0.123M | <0.001M | 0.02–0.44M |

The female count at 225 lbs is tiny (0.035M) because two factors compound: women's
median bench press is ~83 lbs (vs 163 lbs for men), AND only 20–32% of female
resistance trainers do barbell bench press (most use dumbbells or machines). Both
effects are modeled in the companion bench model.

---

## 7. Count-matching — finding the run equivalent

With bench counts established, finding the running equivalent is a scan:

```python
for T in np.arange(14.0, 25.0, 0.05):   # scan in 3-second steps
    pm = norm.cdf((log(T) - log(mmed_s)) / m_sig_s)
    pf = norm.cdf((log(T) - log(fmed_s)) / f_sig_s)
    runner_count = median((male_cnt * pm + female_cnt * pf).sum(axis=1))
    if abs(runner_count - bench_count) < tolerance:
        equivalent_time = T
        break
```

We scan from 14 minutes to 25 minutes in 0.05-minute (3-second) steps and find
the threshold where the worldwide runner count is closest to the bench count.

**Why not just invert analytically?** The MC structure means there's no clean
closed-form inversion — each simulation has slightly different parameters. The scan
over pre-computed MC results is fast (milliseconds) and exact.

**Results:**
- bench 225 (9.27M) → **sub-19:03** (19.05 min, 9.21M runners)
- bench 315 (1.08M) → **sub-15:35** (15.58 min)
- bench 405 (0.12M) → **sub-14:50** (14.83 min)

---

## 8. Same-rank mapping (alternative equivalence)

Count-matching gives worldwide equivalence. For a within-population comparison
(same-rank mapping), we use a different approach: find the run time that puts you
at the same percentile among runners as bench 225 puts you among gym-goers.

```python
# bench percentile among gym-goers
bench_pct = lognorm.cdf(225, gym_m_sig, scale=gym_m_med)

# find run time at that same percentile among Parkrun runners
# note: higher bench is better (right tail), faster run is better (left tail)
# so we flip: run at percentile (1 - bench_pct)
equiv_time = lognorm.ppf(1 - bench_pct, pkr_m_sig, scale=pkr_m_med)
```

This is a different question than count-matching — it compares *within each sport's
practitioner population* rather than against all people worldwide. The notebook
shows both.

---

## 9. What we're not claiming

- **Not the same physical demand.** Bench 225 is a peak 1-rep max. Sub-19 is
  sustained aerobic output over ~20 minutes. The comparison is about milestone
  rarity in each sport's culture, not physiological equivalence.

- **Not deduplicated.** Parkrun counts the same person every week. OPL counts the
  same lifter at multiple meets. Neither dataset is filtered to unique individuals.

- **Parkrun skews UK/Australia/Ireland.** The global speed distribution may differ
  somewhat from what Parkrun data implies. We model this with ±8% uncertainty on the
  median, but the true regional variation in running speed could be larger.

- **Running counts are conservative.** Our MC covers 2,503M of the 4.1B denominator
  (61%). The 1.6B uncovered are predominantly low-participation regions. Applying a
  naive scale-up would overstate prevalence, so we don't.

---

## 10. Reproducing this

All distribution parameters are hardcoded from published sources. No raw data files
needed. Steps:

1. `pip install numpy pandas matplotlib scipy`
2. Open `run_world_model.ipynb`
3. Run all cells top to bottom
4. Charts save as `*.png` in the working directory

To change a parameter (e.g. update participation rates), edit the `REGIONS` list in
the regional participation cell. The MC and all downstream charts will update
automatically on re-run.

To re-run the count-match with different bench counts, update `bench_results` in the
worldwide rarity cell and re-run the equivalence scoreboard cell.
