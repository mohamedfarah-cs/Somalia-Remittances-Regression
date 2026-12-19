# Do Remittances Raise Household Living Standards in Somalia?

**Econometrics research paper in R** · Mohamed Farah Mohamed · Bard College, ECON 229, Fall 2026

Using survey data from **6,824 Somali households**, I test whether households that receive
remittances have higher consumption and a lower chance of being poor. A small 4% consumption gap
appears at first, but it **disappears once location is controlled for**: remittance households
tend to live in better-off areas, a classic case of omitted variable bias.

📄 **[Read the full paper (PDF)](project.pdf)** · 💻 **[R / Quarto code](project.qmd)**

## Research question

Do Somali households that receive remittances have higher consumption per person and a lower
probability of being poor?

- **Outcomes:** log real consumption per person (USD per year), and poverty (0/1)
- **Main variable:** household receives remittances (0/1)
- **Controls:** household size, head's sex, age and schooling, displacement (IDP), urban/rural/nomadic, 17 regions
- **Hypothesis:** remittance households consume more and are less likely to be poor

## Data

**Somalia Integrated Household Budget Survey (SIHBS) 2022**, Somalia National Bureau of Statistics:
a nationally representative 2022 cross-section of urban, rural, nomadic and displaced households.
I merged three files by household ID (household, consumption and members files) and cleaned and
recoded the variables in R. The final sample is 6,824 households; 21.9% receive remittances.

## Methods

- **OLS regression** with heteroskedasticity-robust (HC1) standard errors
- **Three models**, adding controls step by step to see how the remittance effect changes:
  1. Simple regression
  2. Plus household and household-head controls
  3. Plus area-type and region dummy variables
- **Linear probability model** with poverty (0/1) as the outcome

## Key results

| | (1) Simple | (2) Controls | (3) Location |
|---|:---:|:---:|:---:|
| Receives remittances | 0.042** | 0.031* | −0.019 |
| R² | 0.001 | 0.097 | 0.390 |

*Dependent variable: log consumption per person. \*p < 0.1, \*\*p < 0.05.*

- The raw **4.2% consumption gap** shrinks to 3.1% with controls and **disappears** (−1.9%, not
  significant) once households in the same area and region are compared.
- Remittances are **not linked to poverty** (+0.5 percentage points, not significant).
- What matters much more:
  - **Household size:** each extra member is associated with about 8.6% lower consumption per person
  - **Displacement:** non-displaced households consume about 48% more
  - **Location:** urban households consume about 46% more than rural, and nomadic households about 36% less
- **Conclusion:** the hypothesis is not supported. The gap comes from where remittance households
  live, not from the remittances themselves.

## Limitations

These are associations, not causal effects: omitted variables (such as family wealth before
migration), reverse causality (families in hardship may ask relatives abroad for help) and
measurement error (remittances measured only as yes/no). Panel data, remittance amounts or an
instrumental variable such as exchange-rate shocks (Yang, 2008) would give stronger evidence.

## How to reproduce

1. Install R, Quarto and the packages:
   ```r
   install.packages(c("haven", "tidyverse", "modelsummary", "kableExtra",
                      "estimatr", "sandwich", "lmtest"))
   ```
2. Download the data. The survey data is not included here because its license requires each
   user to register. Go to the [SNBS Microdata Library](https://microdata.nbs.gov.so/index.php/catalog/59),
   create a free account, click *Get Microdata*, complete the public-use form, and download
   `hh`, `consagg` and `hhm` in Stata (.dta) format into a folder named `Data/` next to `project.qmd`.
3. Render the paper:
   ```bash
   quarto render project.qmd
   ```

## Skills shown

**R** (tidyverse, haven) · data cleaning and merging · **ggplot2** visualization ·
**OLS regression** · dummy variables · robust standard errors · linear probability models ·
causal inference reasoning · **Quarto / LaTeX** reproducible reporting

## Repository

| File | Contents |
|---|---|
| `project.qmd` | Full R code and paper text (Quarto) |
| `project.pdf` | Final paper with tables and figures |
| `Project.Rproj` | RStudio project file |

## References

- Adams, R. H., & Page, J. (2005). Do international migration and remittances reduce poverty in developing countries? *World Development*, 33(10), 1645–1669.
- Somalia National Bureau of Statistics. (2023). *Somalia Integrated Household Budget Survey (SIHBS) 2022*.
- World Bank. (2026). *World Development Indicators: Personal remittances, received (% of GDP), Somalia*.
- Yang, D. (2008). International migration, remittances and household investment. *The Economic Journal*, 118(528), 591–630.
