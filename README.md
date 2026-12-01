
# Does Money Buy Trophies?

### A Statistical Analysis of Transfer Spending and Sporting Success in European Football

![Python](https://img.shields.io/badge/Python-Data%20Analysis-3776AB)
![Statistics](https://img.shields.io/badge/Statistics-Logistic%20Regression-2563EB)
![Data](https://img.shields.io/badge/Dataset-974%20Observations-0F766E)
![Website](https://img.shields.io/badge/Website-GitHub%20Pages-181717)

**[Explore the live research website and interactive simulator](https://samir-simpenzwe.github.io/football-transfer-spending-analysis/)**

---

## 1. Project Overview

Is higher transfer spending associated with a greater likelihood of winning a domestic league title?

This project investigates the statistical relationship between recorded player transfer expenditure and sporting success across Europe's top five football leagues over ten seasons.

It combines data preparation, descriptive statistics, empirical probability analysis, logistic regression and interactive data visualization to examine whether higher-spending clubs are more likely to become domestic league champions.

The project was developed as part of the Advanced Mathematics course in the Bachelor of Business Economics at Vrije Universiteit Brussel (VUB).

### Research Question

> To what extent is player transfer expenditure associated with winning domestic league titles across Europe's top five football leagues between the 2015/16 and 2024/25 seasons?

## 2. Key Results

| Indicator | Result |
|---|---:|
| Club-season observations | 974 |
| Domestic league titles | 50 |
| Football leagues | 5 |
| Seasons analysed | 10 |
| Titles won by the highest-spending quartile | 82% |
| Observed title-winning rate in the highest-spending quartile | 16.73% |
| Overall observed title-winning rate | 5.13% |
| Estimated increase in odds per additional €10M | 13.19% |

The findings indicate a positive statistical association between recorded transfer expenditure and domestic league success. However, higher spending does not guarantee a league title, and the analysis does not establish causality.

## 3. Dataset and Research Scope

### Data Source

The project uses publicly available Transfermarkt-derived football data from the following repository:

[Transfermarkt Datasets — David Caribou](https://github.com/dcaribou/transfermarkt-datasets)

The original data were processed and combined to construct a club-season dataset containing recorded transfer expenditure and domestic league outcomes.

### Geographical Scope

| League | Country |
|---|---|
| Premier League | England |
| La Liga | Spain |
| Bundesliga | Germany |
| Serie A | Italy |
| Ligue 1 | France |

**Period:** 2015/16–2024/25

**Unit of observation:** One football club in one domestic league season.

### Main Variables

- **Transfer expenditure:** Recorded incoming player transfer fees, expressed in millions of euros.
- **Title won:** Binary variable equal to 1 if the club won its domestic league and 0 otherwise.
- **Spending quartile:** Relative expenditure category within each league-season.

Transfer expenditure measures recorded gross incoming transfer fees rather than net transfer spending.

### Data Preparation

The data preparation process includes:

- Importing and inspecting the original datasets.
- Filtering relevant competitions and seasons.
- Aggregating transfer expenditure at club-season level.
- Identifying domestic league champions.
- Merging financial and sporting information.
- Checking missing values and duplicate observations.
- Constructing and validating the final analytical dataset.

The merged dataset contained 976 observations. Two observations with missing expenditure were excluded, resulting in 974 analytical observations and all 50 domestic league titles.

Undisclosed transfer fees remain a limitation of the underlying data.

## 4. Methodology

Two complementary statistical approaches are used to investigate the research question.

### 4.1 Empirical Probability Analysis

Clubs are classified into four expenditure quartiles within their respective league and season.

The empirical probability of winning a domestic league title is calculated for each spending quartile:


**P(Title | Q) = Titles won in quartile Q / Observations in quartile Q**


This approach compares observed title-winning frequencies across different relative spending categories.

### 4.2 Logistic Regression

A binary logistic regression model is estimated to investigate the relationship between absolute recorded transfer expenditure and the probability of winning a domestic league title.

The general logistic model is:


**p(x) = 1 / (1 + e⁻⁽ᵝ⁰ ⁺ ᵝ¹ˣ⁾)**


Where:

- **x** represents recorded transfer expenditure in millions of euros.
- **p(x)** represents the fitted probability of winning a domestic league title.
- **β₀** represents the intercept.
- **β₁** represents the expenditure coefficient.

The estimated model is:


**p(x) = 1 / (1 + exp(3.814581 − 0.012390x))**


The model is estimated using Python and the Statsmodels library.

## 5. Statistical Findings

### 5.1 Empirical Probability

| Spending quartile | Observations | Titles won | Empirical probability |
|---|---:|---:|---:|
| Q1 — Low | 256 | 4 | 1.56% |
| Q2 — Medium-low | 237 | 1 | 0.42% |
| Q3 — Medium-high | 236 | 4 | 1.69% |
| Q4 — High | 245 | 41 | 16.73% |
| Total | 974 | 50 | 5.13% |

![Empirical probability by spending quartile](figures/figure_1_empirical_probability.png)

[Download Figure 1 as PDF](figures/figure_1_empirical_probability.pdf)

The highest-spending quartile accounts for 41 of the 50 domestic league titles, representing 82% of all champions.

Its observed title-winning rate of 16.73% is approximately 3.26 times the overall observed rate.

However, the lower spending quartiles do not display a consistently increasing pattern.

### 5.2 Logistic Regression Results

| Parameter | Estimated value |
|---|---:|
| Intercept | -3.814581 |
| Expenditure coefficient | 0.012390 |
| Conventional expenditure coefficient p-value | < 0.001 |
| McFadden pseudo-R² | 0.1369 |
| Number of observations | 974 |

The positive expenditure coefficient indicates that higher recorded transfer expenditure is associated with higher estimated odds of winning a domestic league title.

An additional €10 million in expenditure is associated with an estimated increase in odds of approximately 13.19%.

This represents a relative increase in odds, not a percentage-point increase in probability.

The conventional statistical inference should be interpreted cautiously because observations are not fully independent.

![Logistic regression probability curve](figures/figure_2_logistic_regression.png)

[Download Figure 2 as PDF](figures/figure_2_logistic_regression.pdf)

### 5.3 Model-Based Probability Estimates

| Recorded transfer expenditure | Estimated probability |
|---|---:|
| €0M | 2.16% |
| €50M | 3.94% |
| €100M | 7.07% |
| €200M | 20.81% |
| €300M | 47.56% |
| €400M | 75.79% |
| €500M | 91.53% |

These values are fitted probabilities from the estimated logistic model, not independently validated forecasts.

Estimates at particularly high expenditure levels should be interpreted with caution.

## 6. Interactive Research Website

The project includes a responsive research website developed using HTML, CSS and JavaScript and published through GitHub Pages.

The website presents:

- Research objectives and methodology.
- Key statistical findings.
- Original statistical visualizations.
- An interactive logistic regression simulator.
- Research limitations and conclusions.
- Access to the source code and analytical dataset.

The simulator allows visitors to adjust transfer expenditure and observe how the fitted probability of winning a domestic league title changes.

**[Visit the interactive research website](https://samir-simpenzwe.github.io/football-transfer-spending-analysis/)**

## 7. Research Limitations

The results should be interpreted considering several methodological limitations:

- **Association rather than causation:** Higher expenditure may reflect existing financial strength rather than independently causing sporting success.
- **Omitted variables:** Player wages, squad quality, coaching, injuries and management are not included.
- **Incomplete transfer fees:** Undisclosed fees may underestimate actual expenditure. Recorded zero expenditure does not necessarily mean that no money was spent.
- **League and season differences:** The pooled logistic regression does not control for differences between competitions and seasons.
- **Dependent observations:** Clubs appear across multiple seasons, and only one club wins each league-season.
- **No external validation:** The model has not been evaluated on unseen data.

Future research could incorporate additional explanatory variables, league and season effects, alternative statistical models and out-of-sample validation.

## 8. Conclusion

Money does not guarantee trophies.

Nevertheless, both empirical probability analysis and logistic regression indicate that higher recorded transfer expenditure is associated with a greater likelihood of winning domestic league titles.

The findings highlight the importance of financial resources in European football while recognizing that sporting success cannot be explained by transfer expenditure alone.

## 9. Repository Structure

```text
football-transfer-spending-analysis/
│
├── data/
│   ├── complete_dataset.csv
│   └── analytical_dataset.csv
│
├── figures/
│   ├── figure_1_empirical_probability.pdf
│   ├── figure_1_empirical_probability.png
│   ├── figure_2_logistic_regression.pdf
│   └── figure_2_logistic_regression.png
│
├── football_transfer_analysis.ipynb
├── index.html
├── README.md
└── .gitignore
```

| File or directory | Description |
|---|---|
| `data/` | Processed and analytical datasets |
| `figures/` | Statistical visualizations in PDF and PNG formats |
| `football_transfer_analysis.ipynb` | Python analysis, calculations and interpretation |
| `index.html` | Research website source code |
| `README.md` | Project documentation |
| `.gitignore` | Git file exclusion configuration |

## 10. Reproducing the Analysis

The Python notebook contains the data preparation, statistical calculations, visualization code and interpretation.

### Using Google Colab

1. Download `football_transfer_analysis.ipynb` from this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Upload the downloaded notebook.
4. Follow the data-loading instructions and paths used in the notebook.
5. Execute the notebook cells sequentially.

The original data source is linked in Section 3, and the processed datasets are included in the repository.

- [Complete dataset](data/complete_dataset.csv)
- [Analytical dataset](data/analytical_dataset.csv)
- [Python notebook](football_transfer_analysis.ipynb)

An internet connection may be required to retrieve the original datasets.

The upstream data repository may change over time. The included analytical dataset preserves the observations used for the reported statistical analysis.

## 11. Technologies and Skills

| Technology | Application |
|---|---|
| Python | Data processing and statistical analysis |
| Pandas | Data manipulation and aggregation |
| NumPy | Numerical calculations |
| Matplotlib | Statistical visualization |
| Statsmodels | Logistic regression estimation |
| Google Colab | Notebook development |
| HTML and CSS | Responsive website development |
| JavaScript | Interactive probability simulator |
| Git and GitHub | Version control and documentation |
| GitHub Pages | Public website deployment |

### Skills Applied

- Data cleaning and preparation
- Exploratory data analysis
- Descriptive statistics
- Empirical probability
- Logistic regression
- Mathematical modelling
- Statistical interpretation
- Data visualization
- Research communication
- Version control

## 12. Author

**Samir Simpenzwe**

Bachelor of Business Economics  
Vrije Universiteit Brussel (VUB)

Academic project — Advanced Mathematics, 2026.

[GitHub Profile](https://github.com/samir-simpenzwe)

---

*This project is intended for academic and educational purposes. The statistical model describes associations within the analysed dataset and should not be interpreted as a causal model or a validated forecasting system.*
