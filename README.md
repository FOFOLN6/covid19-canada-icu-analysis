# COVID-19 in Canada: Hospital and ICU Pressure Analysis

How did vaccination and public health restrictions relate to hospital and ICU pressure in Canada, and can we predict weekly ICU demand so hospitals can plan beds and staff ahead of a wave?

This project analyses 143 weeks of national Canadian COVID-19 data (April 2020 to December 2022). It uses correlation analysis, **K-Means clustering** to identify pandemic phases, and **Random Forest regression** to predict ICU demand.

![Weekly ICU patients coloured by K-Means phase](images/kmeans_phases.png)

---

## Key Findings

1. **ICU pressure fell sharply while hospital pressure stayed high.** The share of hospitalized COVID-19 patients who needed intensive care (quarterly average) dropped from about **32%** in mid-2021 to about **4%** by the end of 2022.
2. **Hospital patients alone are a weak signal for ICU demand across the whole pandemic** (r = 0.33), even though the two are strongly related within each period (r = 0.77 in 2020–2021, r = 0.76 in 2022). Mixing periods hides the real relationship.
3. **Higher booster coverage is associated with a lower ICU share** (r = -0.69).
4. **K-Means identified four pandemic phases.** The severe waves of 2020–2021 put the most pressure on ICUs, with almost 1 in 4 hospital patients in intensive care.
5. **Random Forest predicts weekly ICU patients far better than Linear Regression**: R² 0.94 vs 0.58, with an average error of 52 vs 142 patients.

![Hospital vs ICU patients by period](images/hospital_vs_icu.png)

---

## Data

| Item | Details |
|---|---|
| Source | [Our World in Data COVID-19 dataset](https://github.com/owid/covid-19-data), which compiles official figures including data from the Public Health Agency of Canada |
| Scope | Canada, national level |
| Raw data | 1,674 daily rows, 16 selected columns (January 2020 to August 2024) |
| Analysis data | 143 weekly rows (April 2020 to December 2022), when hospital, ICU, vaccination and restriction data are all available |
| Key variables | New cases and deaths, hospital and ICU patients, full vaccination and booster coverage, government stringency index |

---

## Methodology

1. **Extraction**: read the full OWID file from its online source with pandas and keep the Canadian rows.
2. **Preprocessing**: Canada reported cases once a week, so 86% of daily rows showed zero new cases. The data was converted to weekly values, vaccination gaps were filled, and a new feature was created: the ICU share of hospital patients.
3. **Exploratory analysis**: descriptive statistics, skewness, histograms, box plots and trend charts.
4. **Correlation analysis**: Pearson correlation heatmap, plus a split by period to show how the hospital-to-ICU relationship changed.
5. **Clustering**: K-Means on five standardized features. The Elbow Method and KneeLocator both chose K = 4.
6. **Prediction**: Linear Regression and Random Forest regression predict weekly ICU patients from hospital patients, new cases, vaccination coverage and the stringency index. Models are compared with R² and mean absolute error (MAE) on a held-out 20% test set.

### Pandemic phases found by K-Means

| Phase | Weeks | Period | Avg ICU patients | Fully vaccinated | Stringency | ICU share |
|---|---|---|---|---|---|---|
| Lower-pressure weeks | 42 | Apr 2020 – Aug 2021 | 145 | 10% | 68 | 16.5% |
| Severe waves | 50 | Nov 2020 – Feb 2022 | 634 | 30% | 71 | 23.9% |
| Omicron surge | 7 | Jan – Feb 2022 | 773 | 78% | 70 | 9.2% |
| Living with COVID | 44 | Feb – Dec 2022 | 271 | 82% | 19 | 4.8% |

### Model results

| Model | R² (test) | MAE (ICU patients) |
|---|---|---|
| Linear Regression | 0.580 | 142.4 |
| Random Forest | **0.938** | **51.5** |

![Actual vs predicted ICU patients](images/actual_vs_predicted.png)

---

## Recommendations for Hospital Planning

- Plan ICU capacity with a model that combines several signals (cases, vaccination, restrictions), not only the hospital census.
- Track the ICU share of hospital patients as an early warning indicator.
- Keep booster campaigns going: weeks with higher booster coverage had a much lower share of patients needing intensive care.
- Use the pandemic phases to describe the current situation to decision makers in simple terms.

## Limitations

- National data only, so differences between provinces are not visible.
- Correlation does not prove causation. Vaccination, the milder Omicron variant and prior infections changed at the same time.
- The train/test split is random. Neighbouring weeks are similar, so a time-based split would be a stricter test.
- Several variables stopped being reported after 2022.

---

## Project Structure

```
covid19-canada-icu-analysis/
├── data/
│   └── canada_covid19.csv                 # Canada-only COVID-19 data (1,674 days, 16 columns)
├── notebooks/
│   └── covid19_canada_icu_analysis.ipynb  # Full analysis: extraction, preprocessing, EDA, clustering, models
├── images/                                # Charts used in this README
├── requirements.txt                       # Python packages needed to run the notebook
└── README.md
```

## How to Run

```bash
git clone https://github.com/FOFOLN6/covid19-canada-icu-analysis.git
cd covid19-canada-icu-analysis
pip install -r requirements.txt
jupyter notebook notebooks/covid19_canada_icu_analysis.ipynb
```

The first code cell downloads the full OWID file (about 98 MB), which can take a minute or two.

## Tools

Python · pandas · NumPy · Matplotlib · seaborn · scikit-learn · kneed · Jupyter

## Author

**Liora Lin**
[LinkedIn](https://www.linkedin.com/in/fangfang99) · [GitHub](https://github.com/FOFOLN6)
