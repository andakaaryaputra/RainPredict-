# RainPredict – Daily Rainfall Prediction

> A Data Science project focused on analyzing historical rainfall patterns and predicting next-day rainfall intensity in Semarang, Central Java, using time-series data and Machine Learning.

## Project Overview

Rainfall prediction plays an important role in understanding weather patterns and supporting better decision-making in weather-related activities.

**RainPredict** is a Data Science project developed to analyze historical daily rainfall data and predict rainfall intensity for the following day in Semarang, Central Java.

The project uses historical rainfall observations from the SACA&D (European Climate Assessment & Dataset) blended dataset, specifically from the Semarang climatological station (STAID 133).

The workflow covers data quality assessment, data cleaning, exploratory data analysis (EDA), time-series feature engineering, baseline evaluation, Machine Learning model development, and final model assessment.

Unlike conventional random train-test splitting, this project applies chronological data splitting to preserve temporal order and reduce the risk of data leakage.

## Project Objectives

- Analyze historical rainfall patterns in Semarang.
- Assess data quality, missing values, and unusual rainfall observations.
- Explore seasonal and monthly rainfall characteristics.
- Develop features based on historical rainfall observations.
- Predict next-day rainfall intensity using Machine Learning.
- Compare Machine Learning models against baseline approaches.
- Evaluate model performance using appropriate time-series classification metrics.

## Dataset

**Dataset:** SACA&D Blended Daily Rainfall Data

**Station:** Semarang Climatological Station (STAID 133)

**Data Period:** 1980–2025

**Data Source:** [European Climate Assessment & Dataset (ECA&D)](https://www.ecad.eu/)

The dataset contains daily rainfall observations measured in millimeters (mm).

### Data Characteristics

| Attribute | Description |
|---|---|
| Location | Semarang, Central Java, Indonesia |
| Station ID | 133 |
| Variable | Daily precipitation (RR) |
| Original period | 1980–2025 |
| Total observations | 16,802 days |
| Final modeling observations | 10,731 days |
| Data format | TXT inside ZIP archive |

### Data Quality Considerations

The initial data audit identified several issues:

- Approximately 29.8% missing rainfall observations.
- Missing data is unevenly distributed across years.
- Several extreme rainfall observations require additional verification.
- The period from 2015–2025 contains substantial missing data.

For modeling, only years with no more than 50% missing observations were considered eligible. Consequently, the effective modeling period was restricted to 1980 and 1982–2014.

Missing rainfall observations were not replaced with mean, median, or interpolation values.

## Tools & Technologies

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Statistical Analysis | SciPy |
| Machine Learning | Scikit-learn |
| Data Visualization | Matplotlib, Seaborn |
| Development Environment | Jupyter Notebook |
| Version Control | Git, GitHub |

## 🔄 Project Workflow

The project was organized into six development stages.

### 1. Data Audit & Understanding

- Load rainfall observations directly from the original ZIP archive.
- Validate date ranges and duplicate records.
- Analyze missing values by year and month.
- Examine rainfall distributions and extreme observations.
- Identify years suitable for modeling.

### 2. Data Cleaning & Feature Engineering

- Convert rainfall measurements into millimeters.
- Handle missing-value indicators.
- Flag suspicious extreme rainfall observations.
- Construct daily time-series features.
- Define rainfall intensity classes.
- Perform anti-data-leakage validation.

### 3. Binary Classification & Baseline Evaluation

Develop a binary classification task to predict whether rainfall will occur the following day (at least 1 mm).

Compare Logistic Regression against two baseline approaches:

- Persistence baseline.
- Monthly climatology baseline.

### 4. Multiclass Classification

Develop three classification models to predict next-day rainfall intensity:

- Logistic Regression.
- Random Forest.
- HistGradientBoosting.

Use chronological validation and TimeSeriesSplit for model selection and hyperparameter tuning.

### 5. Final Model Evaluation

- Evaluate the selected model on unseen test data.
- Compare performance against baseline approaches.
- Analyze confusion matrices and classification reports.
- Evaluate performance across seasons and months.
- Calculate confidence intervals using moving-block bootstrap.

### 6. Final Reporting & Reproducibility

- Generate a final analysis dashboard.
- Summarize model performance and limitations.
- Document the modeling configuration.
- Prepare a model card.
- Check reproducibility and data leakage prevention.

## Rainfall Classification

The project uses four rainfall intensity classes for multiclass prediction.

| Class | Rainfall Range |
|---|---|
| 0 – No Rain | Less than 1 mm |
| 1 – Light | 1 to less than 20 mm |
| 2 – Moderate | 20 to less than 50 mm |
| 3 – Heavy+ | 50 mm or more |

The prediction target is rainfall intensity on the following day (t+1), based only on historical observations available up to day t.

## Machine Learning Approach

Three Machine Learning algorithms were evaluated:

| Model | Description |
|---|---|
| Logistic Regression | Linear classification model |
| Random Forest | Ensemble learning using decision trees |
| HistGradientBoosting | Gradient boosting classification model |

### Time-Series Data Splitting

To preserve chronological order, the dataset was divided as follows:

| Dataset | Period |
|---|---|
| Training | 1980–2004 |
| Validation | 2005–2009 |
| Testing | 2010–2014 |

The final modeling dataset contains 10,731 observations:

- Training: 7,172 observations.
- Validation: 1,756 observations.
- Testing: 1,803 observations.

Random shuffling was avoided to prevent temporal data leakage.

## Model Evaluation & Results

Random Forest was selected as the best-performing multiclass model based on validation Macro-F1.

### Final Test Results

| Metric | Result |
|---|---:|
| Macro F1-Score | 0.311 |
| Accuracy | 0.547 |
| 95% Confidence Interval (Macro-F1) | 0.285–0.335 |
| Heavy+ Class Recall | 0% |

### Baseline Comparison

The selected model achieved a Macro-F1 improvement of approximately 0.005 compared with the persistence baseline.

However, the 95% confidence interval for the difference ranged from -0.024 to +0.033, meaning the improvement was not statistically established.

The model performed better than the monthly climatology baseline in Macro-F1, but this baseline primarily predicted the majority class.

### Key Findings

1. **Limited Predictive Performance:** Historical rainfall from a single station provides limited information for predicting next-day rainfall intensity.

2. **Class Imbalance:** Heavy rainfall events were relatively rare, making them difficult for the model to identify.

3. **Heavy Rainfall Detection:** The selected model achieved 0% recall for the Heavy+ class across 51 test observations.

4. **Baseline Comparison:** The model did not demonstrate a statistically significant improvement over the persistence baseline.

5. **Data Availability:** Extensive missing observations during 2015–2025 restricted the effective modeling period to historical data ending in 2014.

## Evaluation Metrics

The project uses multiple evaluation metrics to assess classification performance:

| Metric | Purpose |
|---|---|
| Accuracy | Measures overall prediction correctness |
| Macro F1-Score | Evaluates performance across all classes equally |
| Balanced Accuracy | Accounts for class imbalance |
| Precision | Measures prediction reliability |
| Recall | Measures the ability to identify actual class instances |
| Confusion Matrix | Examines classification errors |
| ROC-AUC | Evaluates binary classification discrimination |
| PR-AUC | Evaluates precision-recall performance |
| Brier Score | Evaluates probabilistic prediction quality |

## Project Structure

```text
RainPredict-/
│
├── data_raw/
│   └── SACA_blended_custom.zip
│
├── data/
│   └── processed/
│       ├── year_quality.csv
│       ├── features.csv
│       └── class_definition.json
│
├── data_cleaning/
│
├── docs/
│
├── figures/
│
├── models/
│   └── best_config.json
│
├── notebooks/
│   ├── 01_minggu1_audit_data.ipynb
│   ├── 02_minggu2_pembersihan_fitur.ipynb
│   ├── 03_minggu3_baseline_biner.ipynb
│   ├── 04_minggu4_model_multikelas.ipynb
│   ├── 05_minggu5_evaluasi_test_error.ipynb
│   └── 06_minggu6_laporan_final.ipynb
│
├── reports/
│
├── .gitignore
└── requirements.txt
```

## ⚙️ Installation & Usage

### 1. Clone the Repository

```bash
git clone https://github.com/andakaaryaputra/RainPredict-.git

cd RainPredict-
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment:

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Prepare the Dataset

Download or prepare the SACA&D blended rainfall dataset and place the ZIP archive in:

```text
data_raw/SACA_blended_custom.zip
```

### 5. Run the Notebooks

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open the `notebooks/` directory and execute the notebooks sequentially from Week 1 to Week 6.

## Limitations

- The analysis uses rainfall observations from only one climatological station.
- Historical data from 2015–2025 has substantial missing values.
- The model relies exclusively on historical rainfall observations without additional atmospheric predictors.
- Heavy rainfall events are underrepresented in the dataset.
- The selected model has not demonstrated statistically significant improvement over the persistence baseline.
- The model is intended for research and analytical comparison, not operational weather forecasting or an early warning system.

## Future Improvements

Potential future development includes:

- Integrating additional meteorological variables such as humidity, air pressure, and temperature.
- Incorporating ENSO and Indian Ocean Dipole (IOD) indicators.
- Adding rainfall observations from nearby weather stations.
- Improving the representation of rare heavy rainfall events.
- Extending the analysis using more recent and complete rainfall observations.
- Exploring alternative time-series forecasting approaches.