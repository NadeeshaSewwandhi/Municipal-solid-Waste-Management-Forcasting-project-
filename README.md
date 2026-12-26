# Municipal-solid-Waste-Management-Forcasting-project-
An end-to-end pipeline that forecasts daily municipal waste one day ahead for five councils in Sri Lanka, Australia and the USA. It corrects date errors, detects outliers, fills missing data with XGBoost, and compares statistical, machine learning and deep learning models to support collection planning


# Daily Municipal Solid Waste Forecasting

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Keras](https://img.shields.io/badge/Keras-3%20(JAX)-red)

The project covers data-quality correction, gap imputation, and a benchmark of statistical, machine learning and deep learning models.

**Key result:** 
The best model for each council reduced RMSE by **18–25%** compared with a seasonal-naive baseline.

## Contents
- [Overview](#overview)
- [Results](#results)
- [Data](#data)
- [Methodology](#methodology)
- [Project structure](#project-structure)
- [Limitations](#limitations)
- [Author](#author)

## Overview
Councils need reliable estimates of daily waste to plan vehicles, staff and disposal capacity. Real collection records are often noisy, with incorrect dates, missing days and extreme values.

This project answers two questions:
1. How accurately can total daily waste (kg) be forecast one day ahead?
2. Which modelling approach suits each type of dataset?

```mermaid
flowchart LR
    A[Raw records] --> B[Date correction]
    B --> C[Outlier detection]
    C --> D[XGBoost imputation]
    D --> E[70/30 time split]
    E --> F[Model training]
    F --> G[Evaluation]
```

## Results

### Best model per council

| Council | Best model | RMSE (kg) | Baseline RMSE (kg) | Improvement |
|---|---|---:|---:|---:|
| Moratuwa | Random Forest | 18,329 | 22,391 | 18.1% |
| Dehiwala | Auto ARIMA | 27,914 | 36,621 | 23.8% |
| Boralesgamuwa | Auto ARIMA | 6,302 | 8,393 | 24.9% |
| Ballarat | N-BEATS | 6,699 | 8,377 | 20.0% |
| Austin | N-BEATS | 161,465 | 208,466 | 22.5% |

### Best RMSE (kg) by approach

| Council | Single model | Weekday models | Deep learning |
|---|---:|---:|---:|
| Moratuwa | **18,329** | 19,334 | 18,534 |
| Dehiwala | **27,914** | 30,599 | 29,706 |
| Boralesgamuwa | **6,302** | 6,377 | 6,413 |
| Ballarat | 7,421 | 7,728 | **6,699** |
| Austin | 162,516 | 170,943 | **161,465** |

### Key findings
- Auto ARIMA and Random Forest performed best on the Sri Lankan datasets.
- N-BEATS performed best on Ballarat and Austin, although its lead in Austin was under 1%.
- Separate models for each weekday were 1–10% less accurate than the best single model.

## Data

| Council | Country | Period used | Days | Source |
|---|---|---|---:|---|
| Moratuwa | Sri Lanka | 2015–2018 | 1,461 | <source> |
| Dehiwala | Sri Lanka | 2012–2015 | 1,461 | <source> |
| Boralesgamuwa | Sri Lanka | 2012–2018 | 2,557 | <source> |
| Ballarat | Australia | 2001–2011 | 4,017 | <source and licence> |
| Austin | USA | 2005–2011 | 2,556 | <source and licence> |

The target variable is `net_weight_kg`, the total waste collected per day.

## Methodology

### Preprocessing
- **Date correction:** detects and repairs swapped day and month values.
- **Calendar alignment:** adds missing dates and handles closure days.
- **Outlier detection:** applies a robust z-score (median and MAD) against the
  same weekday, with a threshold of 3.5.
- **Imputation:** fills missing days and outliers using a tuned XGBoost model.

### Models

| Category | Models |
|---|---|
| Baseline | Seasonal naive (same day last week) |
| Statistical | Auto ARIMA, Prophet |
| Machine learning | Linear Regression, Random Forest, LightGBM |
| Deep learning | LSTM, TCN, Transformer, N-BEATS |

### Evaluation
- Chronological split: first 70% for training, last 30% for testing.
- Model settings are selected using the training period only.
- RMSE is the primary metric. MAE and MAPE are also reported.
- Forecasts are one day ahead, except Prophet, which forecasts the full test
  period without recent observations.

## Project structure
```text
├── Datasets/                      # Raw data
├── Preprocessed_New/              # Preprocessing notebooks, one per council
├── processed_datasets/
│   ├── outputs/                   # Model-ready data
│   └── details/                   # Data with quality flags
└── model_new/
    ├── 02_ml_single_model.ipynb   # One model per council
    ├── 03_ml_multi_model.ipynb    # One model per weekday
    ├── 04_dl_single_model.ipynb   # Deep learning models
    ├── results/
    ├── results_multi/
    └── results_DL_single/
```


### Usage

1. All notebooks in `Preprocessed_New/`
2. `model_new/02_ml_single_model.ipynb`
3. `model_new/03_ml_multi_model.ipynb`
4. `model_new/04_dl_single_model.ipynb`

Each model notebook saves its metrics to `metrics_all.csv` in its results folder.

## Limitations
- Test scores include imputed and closure days.
- MAPE is unreliable for Austin, so RMSE should be used for that dataset.
- Weather, public holidays and other external factors are not included.

## Author
**<Your Nadeesha Sewwandhi>** · <National nstitue of business management - kandy innovation center ]


## License
<Licence name, for example MIT>
