# Insurance fraud classification

**University of San Diego · ADS-502 · Academic team project**
Christopher Andra, Danitza Loya, and Ramin Fazli

How many fraudulent auto insurance claims can a classifier detect, and how many legitimate claims would it flag for review? We compared four configurations on the same 300 held-out claims. This coursework evaluates historical labels. The team used InsureCo, a hypothetical insurer, as a case study and did not deploy a claims screening system.

The team originally developed this project in Google Colab. The notebook was later adapted to run locally in VS Code with a Python virtual environment for reproducibility.

[View the notebook with saved charts and model outputs](Insurance_Fraud.ipynb)

## Results and key findings

| Model | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| Logistic Regression 1 | 75.3% | Undefined | 0.0% | 0.000 |
| Logistic Regression 2 | 82.0% | 62.5% | 67.6% | 0.649 |
| Decision Tree | 72.0% | 43.2% | 43.2% | 0.432 |
| Random Forest | 78.3% | 57.9% | 44.6% | 0.504 |

**Logistic Regression 2 had the highest F1 on this split.** It flagged 80 claims, of which 50 were fraudulent and 30 legitimate. It missed 24 of the 74 fraud cases.

The first logistic regression reached 75.3% accuracy while detecting no fraud. With no flagged claims, precision was undefined. Recall measures how much fraud the model catches, while precision measures how often a flag is correct. F1 balances the two through their harmonic mean.

## Dataset

The coursework CSV matches the extracted `insurance_claims.csv` from [Auto Insurance Claims Data on Kaggle](https://www.kaggle.com/datasets/buntyshah/auto-insurance-claims-data) byte for byte. The original coursework cited Nitesh Yadav’s [Insurance Fraud Detection (Using 12 Models)](https://www.kaggle.com/code/niteshyadav3103/insurance-fraud-detection-using-12-models), a separate analysis that lists this dataset as input.

The file contains 1,000 claims and 40 columns, including an empty `_c39` column. The target, `fraud_reported`, labels 247 claims as fraud and 753 as legitimate. The team renamed `insurance_claims.csv` to [`Final Project Dataset.csv`](Final%20Project%20Dataset.csv). The notebook uses this filename to load the included data.

## Methodology

- Explore distributions, missing values, categorical variables and correlations. Model preparation starts again from the raw records.
- Split the claims into 700 training and 300 test rows, stratified by fraud label with random seed 42. Calculate vehicle make frequencies and numeric imputation medians on training rows only.
- Fit the first logistic regression using days since policy inception, injury claim amount and property claim amount. The second logistic regression, decision tree and random forest also use vehicle make frequency and three incident severity indicators.
- Evaluate fraud as the positive class using confusion matrices and the four metrics above.

## Limitations

- The Random Forest achieved 100% training accuracy and 78.3% test accuracy. The gap suggests overfitting, where patterns learned from training claims transfer poorly to unseen claims.
- All incidents occurred in early 2015. One random split cannot establish future performance or explain the differences between models. F1 also does not account for the relative costs of missed fraud and unnecessary reviews.
- The original exploratory analysis uses 2025 as a fixed reference for vehicle age. This adds ten years compared with incident year minus model year. None of the models uses vehicle age.

## Reproduce in VS Code

1. Install Python 3.14 and the Microsoft Python and Jupyter extensions. Open the repository folder in VS Code.
2. Keep `Final Project Dataset.csv` next to `Insurance_Fraud.ipynb`. Both are included in the repository, so no separate download is needed.
3. For a new environment on Windows, run the following in PowerShell from the repository folder. Skip the first command if the project already has a Python 3.14 virtual environment.

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

4. Open the notebook, choose **Select Kernel → Python Environments → .venv**, restart the kernel and select **Run All**. The data cell should report 1,000 claims. Compare the final metrics with the table above.

Verified on Windows with Python 3.14.3 and the versions in [requirements.txt](requirements.txt). No Google Colab setup is required.

Git may convert line endings on Windows. To check the exact CSV version in the original Kaggle download after renaming it, run `Get-FileHash 'Final Project Dataset.csv' -Algorithm SHA256` in PowerShell. The expected hash is `be11b9370c0cda353a4519832803d07bb90a494e91dfd9d56a85aa4093ba5378`.
