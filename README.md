# Credit Risk Scorecard in Python

Build an acquisition credit scorecard end to end in Python: bureau variable engineering, information value (IV), variable selection, an XGBoost probability of default (PD) model, and PDO score scaling. Built on synthetic data modeled on an Indian NBFC lending portfolio.

These notebooks are Modules 5 and 6 of my Udemy course **[Credit Risk Modeling in Python 2026: Scorecard, ECL, IFRS 9](https://www.udemy.com/course/credit-risk-modeling-in-python-2026-scorecard-ecl-ifrs-9/)**.

## What you will build

### Module 5: Scorecard build

1. **Tradeline variables:** 221 variables engineered from bureau tradeline data
2. **Enquiry variables:** 117 variables engineered from bureau enquiry history
3. **Model base:** 6,339 applications x 355 columns, bad rate 11.45% (good:bad about 7.7:1)
4. **Variable selection:** IV, stability ratio, correlation pruning and XGBoost gain ranking, down to 15 final variables
5. **PD model:** XGBoost (max depth 2, 200 trees), validated on an out-of-time sample split by login date

Leakage controls used throughout:
- Proxy loans excluded by exact match
- The lender's own bureau pull on login day removed
- Variables anchored to each customer's own observation date

### Module 6: Scorecard scaling

XGBoost has no coefficients, so the scaling is applied to the log odds of the predicted probabilities. You lose the per-variable points table, but the score keeps full PDO behaviour.

| Parameter | Value |
|---|---|
| Points to double the odds (PDO) | 40 |
| Base score | 750 |
| Base odds (good:bad) | 10:1 |
| Score range | 600 to 900 |


The module ends with a score grid across bureau profiles: NTC, GL/EL only, Thin, Thick and Super Thick.

## Data

All data is synthetic, modeled on the structure of an Indian NBFC lending book. It contains no real customer information.

## How to run

```bash
pip install pandas numpy scikit-learn xgboost matplotlib jupyter
jupyter notebook
```

Open the notebooks in order, starting with Module 5.

## The full course

This repo covers the scorecard build and scaling. The full course walks through the complete lending lifecycle on video:

- Lending fundamentals and bureau data
- Portfolio analytics: DPD buckets, roll rates and vintage curves
- Reject inference using the real bureau performance of rejected applicants
- IFRS 9 / Ind AS 109 ECL: staging, PD, LGD and EAD
- Collections

**[Credit Risk Modeling in Python 2026: Scorecard, ECL, IFRS 9](https://www.udemy.com/course/credit-risk-modeling-in-python-2026-scorecard-ecl-ifrs-9/)**

ECL only: **[IFRS 9 ECL Modeling in Python: Staging, PD, LGD, EAD](https://www.udemy.com/course/ifrs-9-ecl-modeling-in-python-staging-pd-lgd-ead/)**

## About

Built by Tushar Mahuri, credit risk practitioner with 3+ years in fintech NBFC lending.

[LinkedIn](https://www.linkedin.com/in/tushar-mahuri-84a3451aa/) | [Medium](https://medium.com/@tushar_datascience) | [bytesofdata.in](https://www.bytesofdata.in/)

## License

MIT
