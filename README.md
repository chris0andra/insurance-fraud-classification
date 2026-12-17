
# Insurance Fraud Classification with Machine Learning

**University of San Diego | M.S. in Applied Data Science | ADS-502 Team Project**

**Team members:** Christopher Andra, Danitza Loya, and Ramin Fazli

## Overview

This academic team project explored whether supervised machine learning could identify potentially fraudulent automobile insurance claims. The analysis was framed around **InsureCo**, a hypothetical insurance-company case study, with the goal of helping claims investigators prioritize suspicious cases for review. It was **not** a deployment or a consulting engagement with a real insurer.

We followed the **CRISP-DM** approach, connecting business objectives to data preparation, modeling, evaluation, and potential operational use.

## Dataset

- **Source:** Public insurance-claims fraud-detection dataset obtained via Kaggle (see the notebook for the dataset reference).
- **Size:** 1,000 claim records and approximately 40 original columns.
- **Target:** `fraud_reported` (fraud / no fraud).
- **Class distribution:** 247 fraudulent claims (24.7%) and 753 nonfraudulent claims (75.3%).
- **Data:** Policy details, claimant characteristics, incident information, and claim amounts.

Because the dataset is imbalanced, accuracy alone is insufficient: a classifier that predicts every claim as nonfraudulent would still be correct about 75% of the time while catching no fraud.

## Methods

1. Explored numeric and categorical variables, missing values, outliers, and correlations.
2. Prepared data with missing-value handling, categorical encoding, and feature engineering, including `days_since_policy` and `vehicle_age`.
3. Trained and evaluated **logistic regression**, a **decision tree**, and a **random forest** using a stratified **70% training / 30% test** split.
4. Compared accuracy, precision, fraud-class recall, specificity, and F1 score; examined random-forest feature importance.

**Tools:** Python, pandas, NumPy, scikit-learn, statsmodels, Matplotlib, Seaborn, and Google Colab.

## Results

The following are the **results reported in the original course notebook and team paper**, rounded to three decimals. They have not yet been independently revalidated with a revised preprocessing pipeline.

| Model | Accuracy | Precision (fraud) | Recall (fraud) | Specificity | F1 (fraud) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Logistic regression baseline | 0.753 | Undefined* | 0.000 | 1.000 | 0.000 |
| Decision tree | 0.737 | 0.467 | 0.473 | 0.823 | 0.470 |
| **Random forest** | **0.800** | **0.621** | **0.486** | **0.903** | **0.545** |

*The baseline identified no fraudulent claims, so positive-class precision was undefined.

**Main finding:** Random forest had the strongest overall results among the three models in the original evaluation. However, its fraud-class recall of **48.6%** means it still missed about half of the fraudulent claims. In this setting, precision–recall tradeoffs and the cost of missed fraud deserve more attention than accuracy alone.

The original feature-importance analysis highlighted property-claim amounts, injury-claim amounts, the time between policy binding and incident, and incident-severity indicators. Feature importance reflects the fitted model, **not** proof that a variable causes fraud.

## Limitations and next steps

- Some preprocessing and encoding in the original notebook were performed **before** the train/test split. This may leak information from the test data and make the reported scores optimistic. Results should be rerun using a training-only preprocessing pipeline before treating them as reproducible benchmarks.
- The dataset is small and imbalanced; the results do not establish real-world fraud-detection performance.
- Model selection and decision thresholds should account for fraud recall, false alerts, and investigator workload.
- Potential improvements include cross-validation, imbalanced-class methods, threshold tuning, calibration, and cleaner end-to-end pipelines.
- This project is an **educational analysis**, not a deployed tool and not a basis for automated real-world insurance decisions.

## Project materials

- **Notebook:** `ADS502_Final.ipynb` — original course notebook with exploratory analysis, modeling, and saved evaluation outputs. Review and clean up before public release.
- **Team report:** *Predictive Model To Detect Fraudulent Insurance Claims* — project context, methodology, model comparison, and limitations. Include in the repository only after all team members agree to share it publicly.
- **Dataset:** Not bundled here. Check the original Kaggle dataset license and sharing terms before redistributing data.

## Team credits

Created collaboratively by **Christopher Andra**, **Danitza Loya**, and **Ramin Fazli** for the University of San Diego M.S. in Applied Data Science program. This repository presents **team work**; individual contributions should not be attributed to one member without confirmation.

## References

- Team report: *Predictive Model To Detect Fraudulent Insurance Claims* (University of San Diego, 2025).
- Chapman, P., et al. (2000). *CRISP-DM 1.0: Step-by-step data mining guide*.
- Dataset: Insurance fraud detection dataset from Kaggle (exact dataset page to be added after verification).
