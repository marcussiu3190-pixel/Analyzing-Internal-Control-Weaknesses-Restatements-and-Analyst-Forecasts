# Internal Control Weaknesses, Restatements, and Analyst Forecasts

ACCT 3112 final project, Group 14.

## Question

Do weak internal controls over financial reporting (SOX 404 material weaknesses) and financial restatements go together with lower-quality, less predictable and differently priced earnings? Can restatements be predicted in advance? We ask four research questions:

1. **RQ1:** Do firms with a material weakness, or with restated years, show more earnings management?
2. **RQ2:** Are analysts less accurate when they forecast these firms' earnings?
3. **RQ3:** Does the stock market react differently to earnings surprises from firms with weak internal controls?
4. **RQ4:** Can a firm's past financial and audit information predict a restatement in the next two years?

## Data

All data comes from four WRDS databases and covers US public companies, fiscal years 2005 to 2023:

- **Compustat:** annual financial statements, used for accruals, firm controls and the prediction variables. For RQ4 we use the "as first reported" snapshot, so the model only sees numbers that were public at the time.
- **Audit Analytics:** management and auditor SOX 404 internal control reports (which give the material weakness indicator), and restatement filings (when a restatement was filed and which periods were wrong).
- **I/B/E/S:** analyst consensus EPS forecasts and actual reported EPS, used for forecast errors and earnings surprises.
- **CRSP:** daily stock and market returns, used for abnormal returns around earnings announcements.

The databases are linked with firm identifiers: CIK, the CRSP/Compustat link table and the I/B/E/S-CRSP link table. They are never linked on ticker. Financial firms and utilities are excluded.

## Methods

- **RQ1 (58,279 firm-years):** we measure earnings management as absolute discretionary accruals from the modified Jones model. We compare firms with and without a material weakness or restatement, then regress on both indicators with controls, year and industry fixed effects, and firm-clustered standard errors. We also track accruals in the years around a firm's first material weakness.
- **RQ2 (43,299 firm-years):** analyst forecast error, dispersion, bias and coverage are compared with t-tests and regressions with controls and fixed effects. We also compare forecast errors before and after a restatement announcement.
- **RQ3 (184,921 quarterly announcements):** we measure the market reaction as the cumulative abnormal return from 3 trading days before to 5 days after the announcement. We regress it on beat/miss, material weakness and their interaction, with controls and fixed effects. We also run a ranked-surprise model and several robustness checks.
- **RQ4 (160,378 filings):** logistic regression predicts a restatement within 24 months of each annual filing. We split the data by time: we train on 2005-2017 and test on 2020-2023 (9,056 observations). We compare an initial model, a refined model and a model for serious "Big R" (reissuance) restatements by test AUC.

## Main findings

- **RQ1:** material weakness firms have much larger discretionary accruals (coefficient +0.094, significant at 1%). Accruals peak in the first weakness year (0.363, vs 0.209 before and 0.203 after). Restatements are not significant once material weakness is controlled for.
- **RQ2:** for material weakness firms, analysts are less accurate (forecast error 1.94 vs 0.57), disagree more, are more optimistic, and fewer analysts follow them (4.8 vs 8.3). These results hold after controls. Restatements show no consistent effect.
- **RQ3:** the market reacts more strongly to material weakness firms' earnings news in both directions. These firms lose an extra 0.54 percentage points on misses and gain an extra 0.57 points on beats. The response per unit of surprise does not differ.
- **RQ4:** past restatements, internal control weaknesses and leverage predict future restatements. Test AUC is 0.61 for the initial model, 0.63 for the refined model and 0.74 for the Big R model (0.5 is a random guess).

**Overall:** material weaknesses matter in all four questions, while restatements matter much less once weaknesses are controlled for. Internal control reports are disclosed at the time, so they are the more useful early warning sign. The results are associations, not causal effects.
