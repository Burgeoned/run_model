# methodology

the question was simple: what's the running equivalent of bench 225?

defining "equivalent" is the first real decision. you could match by feel, by training
demand, by physiological stress. we matched by worldwide rarity -- find the 5K time
where the same count of people qualify globally as can bench 225. it's defensible,
reproducible, and sidesteps the incommensurability problem (a 1-rep max and 20 minutes
of sustained aerobic output are not the same thing and shouldn't be compared directly).

---

## the denominator

**4.674 billion people, ages 16-70.**

source: UN World Population Prospects 2024, 16-70 age band by region -- the same base
`bench_model` and `sbd_final` use, so bench counts and run counts are directly comparable.
we exclude under-16 and over-70 because both strength and running performance decline
sharply in the elderly tail, and participation rates from every survey we used are
reported for working-age adults.

this is not world population (~8.1B). it's the training-age slice.

> **Correction, 2026-09-23.** this said 4.1B (18-65), and the regional table applied an
> adult fraction to populations that were *already* 16-70 figures taken from
> `bench_model` (north america: 210M x 0.53 = 111M). the result was a runner pool roughly
> half what it should be, and every count in this notebook was understated. the region
> populations below are now `bench_model`'s verbatim.

---

## running data

### the speed distribution -- Parkrun 2023

Parkrun is a free weekly timed 5K held in parks worldwide. 8M+ participants, 23 countries.
they publish an annual global statistics report with percentile breakdowns by sex.

we used the 2023 report. the exact percentiles:

```
male:   P10 = 20.5 min   P50 = 26.5 min   P90 = 37.0 min
female: P10 = 24.5 min   P50 = 31.5 min   P90 = 44.5 min
```

source: parkrun.com/statistics (2023 global report, published Feb 2024).

from three percentiles, we fit a log-normal distribution. the math:

```python
sigma = (log(P90) - log(P10)) / (2 * norm.ppf(0.90))
mu    = log(median)
```

`norm.ppf(0.90)` is 1.2816 -- the z-score at the 90th percentile of a standard normal.
dividing the log-range by twice that gives you sigma directly. this is standard
moment-matching for log-normals given two tail percentiles.

results:
```
male sigma   = 0.2304
female sigma = 0.2328
```

the sigmas are nearly identical for male and female, which makes sense -- the spread
in the distribution (how much faster the fast are vs the slow) is about the same
regardless of sex. only the median shifts.

**why Parkrun and not something else:**
Parkrun is the only openly published, multi-country, standardized 5K dataset available
at scale. RunRepeat has 35M results but doesn't publish global distribution data.
race databases like athlinks or USATF are US-skewed. Parkrun skews UK/Australia/Ireland
but it's the best proxy we have for "person who runs regularly and goes to a timed
effort." that's the casual practitioner baseline we wanted.

**known bias:** Parkrun participants self-select -- you have to show up, register, and
run a timed effort. it's not a random sample of everyone who jogs occasionally. the
distribution is probably slightly faster than "all regular runners worldwide" because
Parkrun regulars are more committed than average. we treat it as the casual practitioner
baseline, not the general adult population.

### competitive runner distribution

for the competitive tier (road race entrants who train specifically and race 4-6x/year),
we used a separate distribution fit from RunRepeat 2023 US 5K analysis (~1.2M finishers):

```
male:   P10 = 15.0 min   P50 = 20.5 min   P90 = 28.5 min
female: P10 = 19.0 min   P50 = 25.0 min   P90 = 34.5 min
```

this is a faster, tighter distribution than Parkrun. median 20.5 min vs 26.5 min.
the competitive tier is used only for the same-rank comparison charts, not for the
worldwide count-matching.

---

## lifting data

### casual gym-goer -- NSCA normative data

the casual lifting baseline uses NSCA (National Strength and Conditioning Association)
normative data for gym-going adults. north america male median: 163 lbs bench press.
north america female median: 83 lbs. these are the values used in the companion bench
model for regional baseline calibration.

the sigma values (0.33 male, 0.345 female) were fit from the NSCA percentile tables
using the same two-percentile method as the running fit.

**important:** these are north america baselines. the bench model applies regional
adjustments for East Asia (128 lbs median), South Asia (113 lbs), etc. those
adjusted regional medians feed into the bench world counts, which we import here
rather than recompute.

### competitive lifter -- OpenPowerlifting

OPL is the open-access powerlifting database. 3.9M records, nightly updates,
public domain / CC BY 4.0. openpowerlifting.org.

we fit a log-normal to the raw bench records (open category, male and female
separately). fitted parameters:

```
male:   median = 282.4 lbs   sigma = 0.3126
female: median = 135.0 lbs   sigma = 0.2987
```

OPL is not a random sample. it's everyone who entered an open powerlifting meet
and didn't bomb out. self-selection is real -- nobody walks into their first meet
at 135 lbs. the OPL distribution is faster/stronger than "all gym-goers who bench"
for this reason. we use it only for the competitive comparison tier.

---

## regional participation rates

this is where most of the modeling judgment lives. we split the world into 10 regions.
for each one we need: (1) the 18-65 population, and (2) the fraction who run regularly.

**population by region** comes from UN WPP 2022 18-65 estimates directly.

**participation rates** are the harder part. there is no single global survey that
asks "do you run a timed 5K at least weekly?" so we use the best available proxy
for each region and document the reasoning.

the rate is modeled as a triangular distribution with a mode (best estimate), a low
(conservative case), and a high (optimistic case). the MC samples from this triangle
100,000 times per region, so the uncertainty in participation rate propagates all
the way through to the final count.

| region | pop (M, 16-70) | mode | low | high | source and reasoning |
|---|---|---|---|---|---|
| north america | 210 | 12% | 8% | 17% | SFIA 2022: ~27M "core" runners out of ~260M adults (~10%). running USA 2022: ~13M road race finishers (~5% of adults in formal events). informal 5K runners roughly 2x race participants. settled on 12%. prior estimate of 18% was "ran at any point" which is too loose. |
| europe | 450 | 14% | 10% | 19% | Eurobarometer 2022: 13-15% of EU adults run regularly. UK Sport England Active Lives 2022: ~15%. prior estimate of 20% was the high end of surveys that don't separate running from walking. |
| russia / c. asia | 165 | 8% | 5% | 12% | no clean survey data. blended estimate: real fitness culture in Moscow/St. Petersburg, much lower outside urban areas. central asia (Kazakhstan, Uzbekistan) very low. treated as mid-point between EU urban and rural rates. |
| east asia | 950 | 11% | 7% | 16% | China Athletics Association: 7M+ race entrants in 2019, up from 400K in 2011 -- genuine running boom in tier-1/2 cities. Japan and South Korea have strong running cultures. but 570M people weighted toward rural China -- the urban running scene is a thin layer. |
| latin america | 380 | 7% | 4% | 11% | IBGE Brazil 2022 physical activity survey: running/jogging at ~8% of *active* adults, not total population. concentrated in Sao Paulo, Rio, Bogota, Mexico City. drops sharply outside major metros. prior 12% was too high. |
| middle east / n. africa | 310 | 4% | 2% | 7% | no regional survey. estimated low: women's outdoor running is socially constrained across several countries. extreme heat limits year-round participation. GCC gym culture is real but mostly indoor, not 5K running. |
| south asia | 1080 | 3% | 2% | 6% | WHO SEARO physical activity surveys: regular exercise at 4-6% of south asian adults. running specifically is a fraction of that -- Mumbai Marathon draws 60K+ but that's out of 1.4B people. Pakistan and Bangladesh lower. prior 9% was wrong. 3% might still be generous. |
| SE asia | 500 | 6% | 4% | 10% | Singapore and Malaysia have real running cultures (SCSM, Penang Bridge Marathon) but small populations. Indonesia, Philippines, Vietnam drag the average -- running is growing but from a very low base. |
| sub-saharan africa | 610 | 3% | 2% | 5% | the elite distance running reputation (Kenya, Ethiopia) does not reflect general population fitness running. most running in the region is transport or work, not timed 5Ks. urban fitness culture emerging in Nairobi, Lagos, Johannesburg -- still a tiny fraction of 610M people. |
| oceania | 19 | 16% | 12% | 21% | Running Australia surveys: regular participation at 15-18%. Parkrun is structurally embedded here -- events sell out, it's culturally normal. genuine outlier region. |

**total point estimate: ~329M regular runners worldwide** (sum of pop x mode rate).

the MC gives a range around this, reflecting the real uncertainty in participation rates.

**coverage note:** these 10 regions sum to 4,674M -- the whole 16-70 denominator.
an earlier version of this section reported that they covered only 2,503M of a
4.1B denominator (61%) and explained the gap as uncovered low-participation
regions. that gap was not real: it was the double-applied adult fraction.

---

## the monte carlo

100,000 simulations. numpy random seed 42.

in each simulation:

1. each region's participation rate is drawn from its triangular distribution
   (low, mode, high from the table above)
2. the global running median is drawn from Uniform(median x 0.92, median x 1.08)
   -- a +/-8% band to capture genuine regional speed variation we can't model precisely
3. the global sigma is drawn from Uniform(sigma x 0.85, sigma x 1.15)
   -- +/-15% on spread, reflecting uncertainty in how fat the tails are globally
4. male/female split: 50.4% male, 49.6% female (UN WPP 2022 sex ratio, ages 18-65)
5. for each sex and region: runners = pop x participation_rate x sex_fraction
6. P(faster than T) = norm.cdf((log(T) - log(median)) / sigma)
7. count at T = sum over all regions of (runners x P(faster than T))

after 100,000 simulations we take:
- median = headline number
- 2.5th and 97.5th percentile = 95% CI

```python
N_SIM = 100_000
run_s   = rng.triangular(lo, mode, hi, size=(N_SIM, 10))  # participation draws
mmed_s  = rng.uniform(pkr_m_med * 0.92, pkr_m_med * 1.08, size=(N_SIM, 1))
m_sig_s = rng.uniform(pkr_m_sig * 0.85, pkr_m_sig * 1.15, size=(N_SIM, 1))
male_cnt   = pop * run_s * FRAC_MALE
pm = norm.cdf((log(T) - log(mmed_s)) / m_sig_s)
counts = (male_cnt * pm + female_cnt * pf).sum(axis=1)  # shape: (100_000,)
```

**why triangular for participation rates:** it's the simplest distribution that
captures a mode, a floor, and a ceiling. we don't have enough data to justify a
more sophisticated prior. the triangular is honest about the shape of our uncertainty.

**why uniform for speed uncertainty:** we have Parkrun data for the median and sigma
but not for how much those vary by region. uniform is the max-entropy prior when
you only know the bounds. the +/-8% and +/-15% bounds were calibrated by checking
that the range of simulated global counts matched what you'd expect if regional
running speeds differed by the amount we see across the Parkrun countries that
do publish regional data.

---

## bench counts -- imported, not recomputed

we do not recompute bench counts from scratch in this notebook. that work lives in
the companion bench model, which runs the same MC structure but calibrated to OPL
data and NSCA gym-goer normatives, with separate male and female bench-press fractions
per region.

the key reason to import rather than recompute: the bench model handles something
the run model doesn't need to -- the difference between "goes to the gym" and
"does barbell bench press." only 20-32% of female resistance trainers do barbell
bench. that fraction is modeled per region in the bench model. trying to replicate
that here would be error-prone and would just be copying code.

counts used in this notebook (`sbd_final` MC output, 100k trials, updated 2026-09-23):

| milestone | total | male | female | 95% CI |
|---|---|---|---|---|
| 225 lbs | 10.28M | 10.22M | 0.04M | 6.10-15.20M |
| 315 lbs | 1.18M | 1.174M | 0.001M | 0.37-2.65M |
| 405 lbs | 0.135M | 0.134M | <0.001M | 0.02-0.50M |

this repo shipped in Aug 2026 quoting `bench_world_model`'s earlier figures
(9.27M / 1.08M / 0.12M). `sbd_final` re-adjusted bench after that and is the portfolio's
source of truth.

**why female bench 225 is 0.035M (not 3-4M):** two effects compound. female median
bench is ~83 lbs (NA) vs 163 lbs for men. and only ~20-32% of female resistance
trainers do barbell bench at all -- the rest use dumbbells or machines. both effects
are regional and are modeled per region in the bench model. the combined result is
that the female share of bench 225 is less than 0.4% of total, not 30-50% as you'd
naively expect from the sex ratio.

**note for hybrid_model:** sbd_final (the most recent combined model) has slightly
higher bench counts (225: 10.28M). the run model was shipped with the bench_world_model
numbers above. if you rebuild equivalence figures, use sbd_final.

---

## count-matching -- how we find the equivalent time

with bench counts established, we scan run thresholds in 0.05-minute (3-second) steps and
take the time whose worldwide runner count is closest to the bench count. the scan runs
inside the notebook and the chart labels read from its output.

> **Correction, 2026-09-23.** these numbers were previously hardcoded into the chart
> labels, and they went stale when the population base was fixed. they are now computed.
> the published figure was sub-19:03. with corrected populations and `sbd_final` bench
> counts it is sub-18:03 on the same (mixed-sex) basis, and sub-18:27 matching men to men.

**two versions, because the two sides are not the same population.** the bench 225 count is
10.28M of which 10.22M are men -- barbell bench is a mostly-male movement and the bench model
says so. matching that against a runner count that includes women compares unlike things.

```
mixed-sex (as originally published):
  bench 225 = 10.28M  -->  sub-18:03 = 10.32M
  bench 315 =  1.18M  -->  sub-14:48 =  1.20M
  bench 405 =  0.14M  -->  sub-12:36 =  0.13M

men vs men (the like-for-like comparison):
  bench 225 = 10.22M  -->  sub-18:27 = 10.25M
  bench 315 =  1.17M  -->  sub-14:57 =  1.16M
  bench 405 =  0.13M  -->  sub-12:45 =  0.13M
```

bench counts are `sbd_final`'s (Jul 2026), not the `bench_world_model` figures this repo
shipped with (9.27M / 1.08M / 0.12M). CLAUDE.md §2 makes `sbd_final` the source of truth
for lift counts, and it predicted this direction: higher bench counts push the matched run
times slower.

the mixed-sex version is faster because the model puts ~1.5% of female regular runners
under 19 minutes, which adds over a million women to the runner side of the comparison
while the bench side stays male. that female tail is the softest input in the model.

### isolating sex entirely

matching women against women has no answer at all:

| bench | mixed-sex | men vs men | women vs women |
|---|---|---|---|
| 225 | sub-18:03 (10.32M) | sub-18:27 (10.25M) | **no equivalent** |
| 315 | sub-14:48 (1.20M) | sub-14:57 (1.16M) | **no equivalent** |
| 405 | sub-12:36 (0.13M) | sub-12:45 (0.13M) | **no equivalent** |

bench 225 is ~256x more common among men than women in the bench model -- female median
bench is ~83 lb, and only 20-32% of female resistance trainers barbell bench at all. the
count to match is ~0.04M, and the 5K time that rare among female runners lands below the
women's world record (14:05). so for women there is no 5K time as rare as a 225 bench.

that is a statement about *this pair of milestones*, not about women: 225 lb is an
arbitrary plate count, and it sits in a completely different part of the female
distribution. the honest fix is to pick sex-appropriate milestones (`sbd_final` uses
135 / 225 / 315 for women), not to quote a cross-sex equivalence.

**why not invert analytically:** each MC simulation has different parameters, so there's no
clean closed-form inverse. the scan is exact and cheap.

---

## same-rank mapping (alternative equivalence)

count-matching is a worldwide comparison. for within-population comparisons we also
show same-rank mapping: find the run time that puts you at the same percentile among
Parkrun runners as bench 225 puts you among gym-goers.

```python
bench_pct  = lognorm.cdf(225, gym_m_sig, scale=gym_m_med)  # your percentile among gym-goers
# higher bench = better (right tail). faster run = better (left tail). so we flip:
equiv_time = lognorm.ppf(1 - bench_pct, pkr_m_sig, scale=pkr_m_med)
```

this is a different question. count-matching asks "same number of people worldwide."
same-rank mapping asks "same percentile within your sport's practitioner community."
both are valid. they give different answers because the populations are different sizes
and have different compositions.

---

## what this model does not claim

**not the same physical demand.** bench 225 is a peak 1-rep max effort. sub-19 is
sustained aerobic output over 19 minutes. they are not mechanically equivalent. the
comparison is about milestone rarity in each sport's culture.

**not deduplicated.** Parkrun counts the same person every week. OPL counts the same
lifter at multiple meets. neither is filtered to unique individuals. the bias goes
in different directions -- OPL duplicates are identical rows (same performance on the
same day), Parkrun duplicates are longitudinal (different days, different fitness).

**OPL filters failed lifts.** a lifter who bombs all three bench attempts gets a DQ
and is excluded from valid-lift statistics. Parkrun keeps everyone including people
who walked the back half. the OPL distribution is pre-filtered for baseline competency.
the casual-vs-competitive comparison is not perfectly symmetric at the low end.

**Parkrun skews toward UK/Australia/Ireland.** those three countries have the highest
Parkrun per-capita participation rates in the world. the global median we use (26:30
male) is probably slightly slower than the true global casual runner median, because
Parkrun over-represents regions where running culture is strongest. this means we
probably overstate how rare fast times are globally. the direction of bias makes the
equivalence conservative -- the true equivalent might be slightly faster still.

**log-normal fits break down at the extreme tails.** at bench 405+ or sub-17 5K,
EVT distributions (Frechet or Weibull) would be more accurate. we don't have raw
individual data to fit those, so log-normal is what we use. counts at the extremes
have wider uncertainty than the CI bands suggest.

**the +/-15% sigma bound is a heuristic.** it's a calibrated guess at how much the
speed distribution varies globally, not an empirically derived bound. regions with
thin athletic infrastructure (South Asia at 3%, MENA at 4%) probably have wider true
variance than well-tracked regions (Europe at 14%). we don't have regional sigma data,
so we apply one uniform bound across all regions. honest uninformative prior.
