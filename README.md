# Estimating Water Use in Bronx Properties

Which Bronx buildings use more water than expected for their size and type?
This project builds a regression model that estimates a property's yearly water use from its characteristics, so a city can decide which buildings to check first.

Group project for **ISE 291: Introduction to Data Science**, King Fahd University of Petroleum and Minerals (KFUPM), Term 261.

![Predicted vs actual water use](figures/05_predicted_vs_actual.png)

## Objectives

A city cannot inspect every building, and a large building naturally uses more water than a small one. The useful question is how much water a building *should* use given its type, size, age and energy use. Buildings far above that estimate are the first candidates for meter checks or leak inspections.

## Data

- **Source:** NYC Open Data, *NYC Building Energy and Water Data Disclosure for Local Law 84* (2023 reports, Bronx properties).
- **Raw:** 6,249 records and 17 fields.
- **After cleaning:** 3,408 unique properties.
- **Target:** yearly water use (thousand gallons).
- **Inputs (10):** property type, neighborhood (NTA), floor area, building age, occupancy, number of buildings, site EUI, electricity use, natural gas use and number of energy meters.

## Methodology

1. **Data quality and cleaning:** removed records with no water reading (2,566), partial meters or zero readings (201), and exact duplicates or conflicting property IDs (74).
2. **Exploratory analysis:** summary statistics, univariate and bivariate plots, correlation heatmaps, boxplots and a pairplot.
3. **Transformation:** water use and the size and energy inputs are strongly right-skewed (water use skewness 24.3 → -2.0 after log), so the models use log water use.
4. **Train/test split:** 70% / 30% (`random_state=42`). The 75 most extreme buildings (IQR rule on water use per ft², within each property type) were removed from the training data only. Imputation, encoding and scaling are fitted on training data only.
5. **Models:** Ordinary Least Squares, Ridge and Lasso, with 10-fold cross-validation to choose the penalty.

## Results

Tested on 1,023 buildings the models had never seen:

| Model | MSE (log scale) | R² (log scale) |
|---|---|---|
| Baseline (training mean) | 2.029 | 0.00 |
| OLS | 0.929 | 0.54 |
| Ridge | 0.892 | 0.56 |
| **Lasso (final)** | **0.855** | **0.58** |

- Lasso keeps 73 of 97 encoded inputs and produces no negative estimates.
- About 77% of test estimates fall between half and double the real value.
- Mean absolute error is about 3,309 thousand gallons, so the model suits ranking and screening rather than exact estimates for individual buildings.

## Key findings

- **Property type matters most:** typical senior-living and multifamily properties use about 5,000 thousand gallons a year, while offices and K-12 schools use about 650.
- After type, larger floor area and higher electricity use go with higher water use. These are associations, not causes.
- 84% of properties are multifamily housing, so estimates for rare property types are less certain.

![Water use by property type](figures/04_water_use_by_type.png)

## Limitations and Next Steps

- 84% of the properties are multifamily housing, so estimates for rare property types are less reliable.
- Energy use comes from the same year, so the model estimates water use after the year ends; it does not forecast it.
- Next steps: validate the model on another reporting year, check the buildings with the largest errors, and add more non-residential properties.

## What I Learned

- Real-world data needs a lot of cleaning: only 3,408 of 6,249 records were usable.
- Checking the distribution first matters. A log transformation turned weak linear relationships into clearer ones and removed impossible negative predictions.
- A model should always be compared with a simple baseline to prove that it adds value.
- Results must be honest: our model is good for ranking buildings, not for exact estimates.

## Repository structure

```
bronx-water-use-analysis/
├── data/
│   ├── Bronx_Water_2023.xlsx      # raw Bronx extract
│   └── Bronx_Water_Clean.csv      # cleaned data produced by the notebook
├── notebooks/
│   └── Bronx_Water_Project.ipynb  # full analysis
├── figures/                       # key plots
├── presentation/
│   └── Bronx_Water_Use_Presentation.pdf
├── requirements.txt
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/Bronx_Water_Project.ipynb
```

Then run all cells (Kernel → Restart & Run All).

## Tools

Python, pandas, NumPy, scikit-learn, Matplotlib, seaborn and Jupyter.

## Team

- Tamim Alothman
- Talal Alshehri
- Saud Alshehab

## My Role

I led the exploratory data analysis: statistical summaries, univariate and bivariate plots, correlation heatmaps, the boxplot by property type and the pairplot, together with their interpretation. In the final presentation, I presented the model comparison and explained why Lasso was chosen.
