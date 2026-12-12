# Public Education Spending in Africa

**How close are African governments to the 4–6% of GDP education benchmark?**

This project analyses government spending on education across all 54 African countries. It uses UNESCO Institute for Statistics data and tests the results against the Education 2030 Framework for Action (Incheon Declaration). Under that framework, every African state committed in 2015 to spend at least 4–6% of GDP and/or 15–20% of public expenditure on education.

**Tools:** Python · pandas · NumPy · matplotlib · seaborn · SciPy · Jupyter

![Country ranking](images/02_country_ranking.png)

---

## Research questions
1. How much do African governments spend on education relative to the size of their economies?
2. Which countries and regions meet the 4% and 6% of GDP benchmarks?
3. Do spending levels differ significantly between Africa's regions?
4. How has spending changed between 2021 and the latest year?
5. How complete and reliable is the data?

## Key findings

| | |
|---|---|
| **Median spending** | 3.7% of GDP, below the 4% minimum (49 countries with figures from 2018 or later) |
| **Meeting 4%** | 23 of 49 countries (47%) |
| **Meeting 6%** | 10 of 49 countries (about one in five) |
| **Highest** | Namibia 9.4% · Sierra Leone 8.5% · Botswana 8.1% |
| **Lowest** | Nigeria, Somalia, Zimbabwe (≤ 0.4%, probably under-reported) |
| **Regional gap** | Significant: Kruskal-Wallis H = 15.6, p = 0.004 |
| **Trend since 2021** | 22 countries fell, 16 rose; median change −0.08 pp (Wilcoxon p = 0.09) |

- **Southern Africa leads.** All five countries spend at least 6% of GDP.
- **Central Africa lags.** Only São Tomé and Príncipe reaches 4%.
- **Kenya** fell from 4.9% (2021) to 4.0% (2024) and ranks 23rd of 49.
- **Data gaps are a finding in themselves.** Five countries have no figure since 2018.

<p float="left">
  <img src="images/03_regional_comparison.png" width="49%" />
  <img src="images/04_benchmark_by_region.png" width="49%" />
</p>

![Change 2021 to latest](images/05_change_2021_latest.png)

## Methodology
1. **Data cleaning and quality checks.** Checked for missing values, how old each figure is and outliers (IQR rule). Five countries with no figure since 2018 are excluded from the main analysis. Three implausibly low values are flagged and the tests are re-run without them.
2. **Exploratory analysis.** Distribution, country ranking and regional summaries.
3. **Statistical testing.** Kruskal-Wallis H-test across regions, followed by Mann-Whitney U tests (each region against the rest) with a Bonferroni correction.
4. **Benchmark analysis.** Each country is classified as below 4%, 4–6%, or 6% or more.
5. **Change analysis.** Paired Wilcoxon signed-rank test comparing 2021 with the latest year, for the 42 countries that have both.

## Limitations
- Each country's latest figure comes from a different year, between 2018 and 2024.
- Spending as a % of GDP ignores national income (spending per pupil differs widely) and household or donor spending.
- Some countries report only central-government spending.
- Each region has only 5–16 countries, which limits statistical power.

## Repository structure
```
├── Africa_Education_Spending_Analysis.ipynb   # full analysis (executed)
├── data/
│   ├── africa_education_spending.csv          # raw dataset, 54 countries
│   └── africa_education_spending_clean.csv    # cleaned and enriched output
├── images/                                    # charts used in this README
└── requirements.txt
```

## How to run
```bash
git clone https://github.com/BashirNuru/africa-education-spending-analysis.git
cd africa-education-spending-analysis
pip install -r requirements.txt
jupyter notebook Africa_Education_Spending_Analysis.ipynb
```

## Data sources
- **UNESCO Institute for Statistics:** government expenditure on education, % of GDP. Compiled by [Destatis](https://www.destatis.de/EN/Themes/Countries-Regions/International-Statistics/Data-Topic/Tables/BasicData_ExpEducation.html) (table dated 19 Nov 2025).
- **2021 values:** UNESCO data via [TheGlobalEconomy.com](https://www.theglobaleconomy.com/rankings/Education_spending/Africa/).
- **Same series from the World Bank:** [WDI indicator SE.XPD.TOTL.GD.ZS](https://data.worldbank.org/indicator/SE.XPD.TOTL.GD.ZS).

## Next steps
- Add spending per pupil, GDP per capita and learning-poverty data to test whether more spending goes with better learning outcomes.
- Build a 2010–2024 time series and cluster countries by spending trajectory.
- Build an interactive dashboard (Streamlit, Power BI or Tableau).

---
**Author:** Bashir Omondi Nuru · Educator, Fellow of the Royal Geographical Society, data science trainee (Moringa School)
