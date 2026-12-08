# Data: National Job Corps Study

`JobCorps.csv` has 9,240 observations and 46 variables (the first, unnamed column is a row number) from the experimental evaluation of Job Corps described in:

> Schochet, P. Z., Burghardt, J. and McConnell, S. (2008). Does Job Corps Work? Impact Findings from the National Job Corps Study. *American Economic Review*, 98(5), 1864–1886.

The file is the version distributed in the `causalweight` R package.

## Variables

**Treatment**
- `assignment`: 1 = randomly assigned to Job Corps, 0 = randomised out

**Measured at assignment**
- `female`: 1 = female
- `age`: age in years
- `white`, `black`, `hispanic`: ethnicity indicators
- `educ`: years of education (`educmis` = 1 if missing)
- `geddegree`: 1 = has a GED
- `hsdegree`: 1 = has a high-school degree
- `english`: 1 = English is mother tongue
- `cohabmarried`: 1 = cohabiting or married
- `haschild`: 1 = has at least one child
- `everwkd`: 1 = has ever worked
- `mwearn`: average weekly gross earnings
- `hhsize`: household size (`hhsizemis` = 1 if missing)
- `educmum`, `educdad`: mother's and father's years of education (`educmummis`, `educdadmis` = 1 if missing)
- `welfarechild`: welfare receipt during childhood, categories 1–4 (`welfarechildmis` = 1 if missing)
- `health`: general health, 1 (excellent) to 4 (poor) (`healthmis` = 1 if missing)
- `smoke`, `alcohol`: extent of smoking and alcohol use, categories 1–4 (`smokemis`, `alcoholmis` = 1 if missing)

**Measured after assignment**
- `everwkdy1`: 1 = has ever worked one year after assignment
- `earnq4`: weekly earnings in the fourth quarter (`earnq4mis` = 1 if missing)
- `pworky1` … `pworky4`: percentage of weeks employed (0–100) in years 1–4 (`pworky1mis` = 1 if missing)
- `earny2`, `earny3`, `earny4`: weekly earnings in years 2–4
- `trainy1`, `trainy2`: 1 = in education or vocational training in year 1 / year 2
- `health12`, `health30`, `health48`: general health 12, 30 and 48 months after assignment (`health12mis` = 1 if missing)

In the education, household size, welfare and health variables, missing values are coded 0 and flagged by the matching `*mis` variable.
