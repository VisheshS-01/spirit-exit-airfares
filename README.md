# What Happened to Airfares When Spirit Airlines Shut Down?

**Result:** After Spirit Airlines stopped flying on May 2, 2026, fares on its former routes rose about **15.5%** relative to comparable routes it never served (difference-in-differences, 95% CI 13–18%). The estimate holds between **13% and 17%** across an event study, seasonality and pre-trend checks, propensity-score matching, inverse probability weighting and a doubly robust DiD.

**Full report:** [reports/Spirit_Exit_Airfares_Report.pdf](reports/Spirit_Exit_Airfares_Report.pdf)

![Fares on former Spirit routes vs. control routes](figures/fig1_fares_by_month.png)

## Question

In January 2024 a federal judge blocked the JetBlue–Spirit merger, mainly because losing Spirit, an ultra-low-cost carrier, could raise fares. Spirit then went through two bankruptcies and shut down in May 2026. This project measures what actually happened to fares on the routes it used to fly: a merger-retrospective-style analysis.

## Data

| Source | Description | Used for |
|---|---|---|
| [BTS DB1C Market](https://www.bts.gov/topics/airlines-and-airports/origin-and-destination-survey-data-market) | 40% sample of U.S. airline tickets, Jul 2025 – Aug 2026 (~294M rows) | Fares, Spirit's market share, competition |
| [BTS T-100 Domestic Segment](https://transtats.bts.gov/Tables.asp?QO_VQ=EEE) | Flights and seats by airline, route and month | Competitor response (in progress) |
| [FRED MJFUELUSGULF](https://fred.stlouisfed.org/series/MJFUELUSGULF) | U.S. Gulf Coast jet fuel price, monthly | Fuel control |

Raw data are not included (several GB). Download them from the links above into `data/raw/` (see *Reproduce*).

## Approach

1. **Panel construction (DuckDB).** Filtered ~294M tickets to nonstop, lower-48 trips; removed award tickets (a $25 floor, after finding ~9% of tickets at the $5.60 TSA fee) and the top 1% of fares each month; aggregated to **3,318 city-pair routes × 14 months**.
2. **Treatment.** Treated routes: Spirit carried ≥ 10% of nonstop passengers in Jan–Apr 2026 (**162 routes**). Controls: no Spirit passengers before the exit (**3,156 routes**).
3. **Design.** Difference-in-differences with route and month fixed effects and a distance × jet-fuel control; standard errors clustered by route.
4. **Checks.** Event study; same-season comparison; Florida-specific month effects; Spirit-specific trend; propensity-score matching, IPW and doubly robust DiD on routes with comparable controls.

## Key results

| Specification | Estimate (log points) | % change |
|---|---|---|
| Naive post-exit comparison | −0.058 | −5.6% (misleading: selection bias) |
| **Main DiD** | **0.144** | **15.5%** |
| Summer only (Jul–Aug 2025 vs. 2026) | 0.139 | 14.9% |
| Florida × month fixed effects | 0.155 | 16.8% |
| Spirit-specific linear trend | 0.124 | 13.2% |
| Propensity-score matching | 0.137 | 14.7% |
| IPW (trimmed) | 0.148 | 16.0% |
| Doubly robust DiD (trimmed) | 0.150 | 16.1% |

Spirit routes were about 19% cheaper than similar routes before the exit and about 6% cheaper after it, so a simple post-exit comparison hides the increase.

![Event study](figures/fig2_event_study.png)

## Repository structure

```
├── notebooks/
│   ├── 01_build_panel.ipynb      DuckDB: raw tickets → route-month panel
│   ├── 02_add_variables.ipynb    treatment, fuel, logs, pre-exit controls
│   ├── 03_analysis.ipynb         description, naive comparison, DiD, event study, robustness
│   └── 04_matching_dr.ipynb      propensity score, matching, IPW, doubly robust DiD
├── figures/                      saved charts
├── reports/                      full write-up (PDF)
├── data/                         (not tracked) raw/, interim/, clean/
├── requirements.txt
└── README.md
```

## Reproduce

```bash
pip install -r requirements.txt
```

1. Download the DB1C Market files (Jul 2025 – Aug 2026) into `data/raw/db1c_market/YYYY_MM/`, and the FRED series into `data/raw/lookups/jet_fuel.csv`.
2. Run the notebooks in order (01 → 04). Notebook 01 takes several minutes; later notebooks run in seconds.

## Limitations

- Routes that lost all nonstop service after the exit (19 of 181 Spirit routes) are excluded, so the estimate is likely conservative.
- The pre-period starts in July 2025, when Spirit was already shrinking; the estimate reflects losing a weakened Spirit.
- Nonstop trips in the lower 48 only.

## Next steps

Heterogeneity (where Spirit's share was larger, where no other low-cost carrier remained, cheap vs. expensive fares), competitor capacity response with T-100, and a synthetic-control case study of the Miami market.

---

*Methods follow Matheus Facure, Causal Inference in Python (O'Reilly).*
