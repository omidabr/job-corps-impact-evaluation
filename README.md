# Does Job Corps Work?

Estimating the effect of Job Corps, the largest US federal training programme for disadvantaged young people, on participants' earnings. The project uses data from a randomised experiment and combines machine learning models with econometric methods for causal inference.

Course project for *Machine Learning for Applied Economics*, MSc Applied Economics, University of Padova (2024). Submitted as a group project; I did the analysis and wrote the code.

## Question

Job Corps offers education, vocational training and job placement to people aged 16–24 from low-income backgrounds, mostly in residential centres. In 1995 it cost about $16,500 per participant. Applicants in the National Job Corps Study were randomly assigned to the programme or to a control group. This project asks:

- Does being assigned to Job Corps raise weekly earnings in the fourth year afterwards?
- Does the effect differ by gender, ethnicity and education?
- How well do standard machine learning models predict earnings?

## Data

The data come from the National Job Corps Study ([Schochet, Burghardt and McConnell, 2008, *American Economic Review*](https://www.aeaweb.org/articles?id=10.1257/aer.98.5.1864)), as distributed in the `causalweight` R package. It covers 9,240 people and 46 variables: the random assignment, 20 characteristics measured at assignment, 14 outcomes measured afterwards and 11 missing-value indicators. Variable definitions are in [`data/README.md`](data/README.md).

Cleaning steps:
- dropped people with missing education, household size or health
- dropped variables with many missing values (parents' education, childhood welfare, smoking, alcohol)
- removed outliers in prior weekly earnings (|z| ≥ 3)

The final sample has 8,875 people: 5,359 assigned to Job Corps and 3,516 controls.

![Weekly earnings by assignment](figures/earnings_by_assignment.png)

## Methods

1. **Descriptive analysis:** comparison of treatment and control group means, distributions and correlations.
2. **Prediction:** linear regression, Lasso (penalty chosen by 5-fold cross-validation) and regression trees (depth chosen by cross-validation) predict weekly earnings in year 4. Models are trained on 80% of the data and tested on the other 20%, for the full sample and for 10 subgroups (by gender, ethnicity, high-school degree and years of education).
3. **Causal effect of assignment:**
   - OLS with heteroskedasticity-robust standard errors, with and without controls
   - Post-Lasso OLS: a Lasso selects the regressors, then OLS estimates the effect
   - Double Machine Learning (`econml` `LinearDML`)

## Main results

- **Being assigned to Job Corps raised weekly earnings in year 4 by about $19** (OLS with controls: 18.8, SE 4.0; post-Lasso OLS: 18.8; Double ML: 18.9). The control-group average was $197 per week. The three estimates are nearly identical.
- **Subgroups:** point estimates are higher for white participants (about $32) and for those with a high-school degree (about $24–26), although differences between groups were not formally tested. The effect is not statistically significant for Hispanic participants or for those with 8 or fewer years of education.
- **Earnings are hard to predict:** on the test data, R² is about 0.05 for linear regression and Lasso, and lower for regression trees. Most of the variation in later earnings is left unexplained.
- **Put in context:** the gain is modest next to the cost of the programme. The original study found that all measured benefits over its four-year survey period were below $4,000, compared with a cost of about $16,500 per participant.

## Repository structure

```
├── data/
│   ├── JobCorps.csv              # National Job Corps Study data
│   └── README.md                 # variable definitions
├── figures/
│   └── earnings_by_assignment.png
├── notebooks/
│   └── job_corps_analysis.ipynb  # full analysis with outputs
└── requirements.txt
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/job_corps_analysis.ipynb
```

## Tools

Python (pandas, NumPy, scikit-learn, statsmodels, EconML, matplotlib, seaborn), Jupyter
