# Sick-leave claims in France (2009–2024): claims experience and pricing of an income-protection cover

*Personal project – Nguyen Tien Trung, Master 1 in Actuarial Science (ISFA – Université Claude Bernard Lyon 1 / NEU), September–November 2026*

*Version française : [README_FR.md](README_FR.md)*

## 1. Objective

Sick leave paid by French Social Security has risen sharply over the last decade. For a protection insurer, this
trend directly affects short-term disability covers (supplementary daily allowances, *garanties IJ
complémentaires*). This project aims to:

1. describe the evolution of sick-leave claims using public data;
2. measure the effect of age, sex and time on the **severity** (duration) of sick leaves with a **GLM**;
3. build a **duration distribution** of sick leaves and derive the cost of a **waiting period**;
4. **price** a simple supplementary daily-allowance cover and test its **sensitivity** to the assumptions.

## 2. Data

Open data from the French National Health Insurance (CNAM, based on the SNDS), annual series
*"Indemnités journalières maladie (hors arrêts dérogatoires)"*:

| File | Breakdown | Period |
|---|---|---|
| by age – women / men | 9 age bands × year | 2009–2024 |
| by paid duration – women / men | 8 duration bands × year (leaves ended in the year) | 2012–2024 |
| by employer sector (NAF code) | 21 NAF sections × year | 2014–2024 |

Indicators: number of sick leaves, paid days, beneficiaries, amounts paid, mean duration.
Scope: general scheme (private-sector employees and public-sector contract staff), France.

**Points to keep in mind:**

- the 3 waiting days of Social Security (*délai de carence*) are not counted: a "duration" is a number of **paid days**;
- 2020–2022 are distorted by the Covid-19 crisis and 2024 is incomplete (two local funds missing): these years are
  excluded from the model estimation;
- the files do **not include headcounts**, so claim frequency by age cannot be estimated directly (see limitations).

Consistency check: the mean duration recomputed from the bands matches the published mean duration exactly.

## 3. Descriptive statistics

Between 2012 and 2023 (both sexes), the number of beneficiaries of at least one sick leave rose by **+28%**, paid days
by **+40%** and amounts paid by **+63%** (volume and wage effects). The increase started well before Covid (+20% of
paid days between 2012 and 2019).

![Evolution](figures/fig1_evolution.png)

Duration per leave rises sharply with age: in 2023, about 17 days per leave under 25 against 55 days over 60.

![Severity by age](figures/fig2_severity_by_age.png)

## 4. Severity model: quasi-Poisson GLM with offset

Let $Y$ be the number of paid days in the year for a cell (age × sex × year) and $E$ its number of sick leaves:

$$\log \mathbb{E}[Y] = \log E + \beta_0 + \beta_{\text{age}} + \beta_{\text{sex}} + \beta_{\text{trend}} \times (\text{year} - 2012)$$

The offset $\log E$ turns the model into a model of the **mean duration per sick leave**. It models severity, not
frequency. Since the data are aggregated, the variance far exceeds the mean, so a dispersion parameter $\varphi$ is
estimated (quasi-Poisson) to correct the standard errors. Estimation on 2012–2019 and 2023 (162 cells).

| Variable | exp(β) | 95% CI |
|---|---|---|
| Age < 25 (ref. 25–29) | 0.81 | [0.77 ; 0.84] |
| Age 40–44 | 1.43 | [1.38 ; 1.47] |
| Age 50–54 | 1.86 | [1.80 ; 1.91] |
| Age 60+ | 2.49 | [2.40 ; 2.58] |
| Male (ref. female) | 0.92 | [0.90 ; 0.93] |
| Annual trend | 1.0056 | [1.0034 ; 1.0078] |

- For a given sex and year, a sick leave of an employee aged 60+ lasts **2.5 times longer** than at age 25–29.
- Men's sick leaves are on average 8% shorter.
- At constant age and sex, the mean duration only grows by **+0.56% per year** outside the Covid period (about +6%
  over 2012–2023), while paid days rose by 40%. The increase therefore comes mainly from the **number of sick leaves**
  (frequency and headcount) and from the **ageing** of the workforce, much less from longer leaves at a given age.
- Fit: mean relative error of 4%. Dispersion $\varphi \approx 28{,}600$, which confirms the need for a quasi-Poisson model.

![GLM effects](figures/fig3_glm_effects.png)

## 5. Duration distribution and cost of a waiting period

From the sick leaves ended in 2023, we obtain the empirical survival function $S(d) = \mathbb{P}(D > d)$ at the band limits.
For a waiting period $f$ set on a band limit, the expected number of paid days per leave is **exact**:

$$\mathbb{E}\big[(D - f)_+\big] = \sum_{k \,:\, \text{band } k \,>\, f} p_k \, (m_k - f)$$

where $p_k$ is the share of leaves in band $k$ and $m_k$ their mean duration.

| Waiting period f (days) | P(D > f) | Paid days per leave | Share of cost without waiting period |
|---|---|---|---|
| 0 | 100% | 35.7 | 100% |
| 7 | 49% | 30.7 | 86% |
| 30 | 20% | 23.5 | 66% |
| 90 | 8% | 15.8 | 44% |
| 180 | 4% | 10.5 | 29% |

A 30-day waiting period removes 80% of claims but only 34% of the cost: the cost is concentrated on long absences.
The distribution is very stable between 2019 and 2023; women's leaves are slightly longer.

![Survival](figures/fig4_survival.png)

## 6. Pricing a supplementary daily-allowance cover

**Assumptions:** group cover paying $B$ = **€20 per day** paid by Social Security beyond the waiting period $f$; overall frequency =
sick leaves ended in 2023 (7.66 million) / covered population (≈ 21 million according to DREES)
≈ **0.365 leave per employee per year**; pure premium, no loadings, no discounting.

$$\text{Pure premium per employee} = \text{frequency} \times B \times \mathbb{E}\big[(D - f)_+\big]$$

| Waiting period | Pure premium 2023 (€/employee/year) | 2027 projection (duration trend) |
|---|---|---|
| 0 days | 260 | 266 |
| 30 days | 172 | 175 |
| 90 days | 115 | 117 |
| 180 days | 76 | 78 |

**Sensitivities (30-day waiting period):** frequency +10% → premium +10%; durations +10% → premium **+12.6%**
(+14.8% with a 90-day waiting period). The waiting period creates a **leverage effect**: longer durations increase
the cost of covers with long waiting periods more than proportionally.

![Premium by waiting period](figures/fig5_premium_by_waiting_period.png)

## 7. Sector comparison

Without headcounts by sector, only severity is compared. In 2023, paid days per leave range from 28 (information and
communication) to 35 (human health and social work, construction, real estate).

![Sectors](figures/fig6_sectors.png)

## 8. Limitations and next steps

- **Exposure:** without headcounts by age and sex, frequency is only estimated overall. Next step: add employee
  headcounts (INSEE), fit a Poisson frequency GLM with offset log(headcount), and price according to a company's age
  structure.
- **Durations:** sick leaves are reconstructed over at most three years, so the "732 days and more" band is truncated.
  The distribution is observed on leaves ended during the year, which assumes a roughly stationary regime.
- **Simplified cover:** flat daily amount, no transition to invalidity, no reserving. A natural extension would be an
  incapacity continuation table (Kaplan-Meier) on individual data, compared with the regulatory BCAC tables.

## 9. Repository structure

```
projet1/
├── projet1.ipynb      # main notebook (code, results, charts)
├── README.md          # this report (English)
├── README_FR.md       # French version
├── requirements.txt   # Python packages
├── data/              # the 5 CNAM .xlsx files
└── figures/           # charts generated by the notebook
```

## 10. Reproduce

```bash
pip install -r requirements.txt
```

Then open `projet1.ipynb` and run all cells. The GLM is fitted by iteratively reweighted least squares (IRLS);
the same results are obtained with `statsmodels`:

```python
import numpy as np
import statsmodels.api as sm, statsmodels.formula.api as smf
train["trend"] = train.year - 2012
model = smf.glm("n_days ~ C(age, Treatment('25-29')) + sex + trend", data=train,
                offset=np.log(train.n_leaves), family=sm.families.Poisson()).fit(scale="X2")
```

or in R with `glm(..., family = quasipoisson)`.

*Sources: Assurance Maladie – open data "Indemnités journalières", annual series 2009–2024; DREES, Études et Résultats
no. 1321 (Dec. 2024).*
