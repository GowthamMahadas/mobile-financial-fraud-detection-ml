# Mobile Financial Transaction Fraud Detection (ML & Power BI)

An end-to-end machine learning project focused on detecting fraudulent mobile financial transactions on imbalanced data, evaluating model performance and financial impact, and summarizing key insights in a one-page Power BI dashboard.

## Project Overview

Mobile payment platforms process high volumes of transactions where fraud cases are rare but costly. This project centers on machine learning classification—handling severe class imbalance, engineering behavioral and balance features, benchmarking multiple algorithms, and pairing the results with a single-page Power BI view for quick risk monitoring.

### Key Objectives
* Build and compare machine learning classifiers on imbalanced mobile financial transaction data.
* Engineer transaction-level behavioral and balance features across transaction types and amount tiers (`<10k`, `10k–200k`, `>200k`).
* Evaluate models using ROC-AUC, precision-recall trade-offs, confusion matrices, and estimated financial impact.
* Present core fraud metrics and high-risk segments cleanly on a one-page Power BI dashboard.

## Tech Stack
* **Machine Learning & Data Processing:** Python, `pandas`, `NumPy`, `scikit-learn` (`Logistic Regression`, `Decision Tree`, `Random Forest`, `Extra Trees`, `HistGradientBoosting`)
* **Visualization:** `Matplotlib`, `Seaborn`
* **Dashboarding:** Power BI, DAX, Custom JSON Theme

## Pipeline

### 1. Data Cleaning & Exploratory Data Analysis (EDA)
* Inspected transaction distributions, missing values, and class imbalance across transaction types.
* Grouped transaction amounts into custom buckets (`<10k`, `10k–200k`, `>200k`) to examine fraud concentration across transaction sizes.
* Visualized fraud patterns, balance shifts, and key feature relationships using `Matplotlib` and `Seaborn`.

### 2. Feature Engineering
* Created account balance delta features capturing discrepancies between expected and post-transaction balances.
* Engineered transaction amount bucket features (`<10k`, `10k–200k`, `>200k`) and behavioral indicators to support model learning.

### 3. Machine Learning Modeling & Evaluation
Trained and benchmarked multiple classifiers in `scikit-learn`:
* **Logistic Regression** (baseline model)
* **Decision Tree**
* **Random Forest**
* **Extra Trees**
* **HistGradientBoosting**

Evaluated models using **ROC-AUC**, **Precision-Recall** trade-offs, and **confusion matrices**, alongside financial impact analysis comparing prevented fraud losses against false-positive alert overhead.

### 4. One-Page Power BI Dashboard
* Built a **one-page interactive Power BI dashboard** with a custom JSON theme and custom sorting for transaction amount buckets (`<10k`, `10k–200k`, `>200k`).
* Created **DAX measures** to display key fraud metrics, risk exposure, and high-risk segments at a glance.

## Repository Structure

```text
├── notebooks/
│   └── fraud_detection_large_dataset.ipynb
├── powerbi/
│   └── fraud_risk_dashboard.pbix
└── README.md
```

## How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/GowthamMahadas/mobile-financial-fraud-detection-ml.git](https://github.com/GowthamMahadas/mobile-financial-fraud-detection-ml.git)
   cd mobile-financial-fraud-detection-ml
   ```
2. Install the required dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Open and run `notebooks/fraud_detection_large_dataset.ipynb` in Jupyter Notebook.
4. Open `powerbi/fraud_risk_dashboard.pbix` in Power BI Desktop to view the one-page dashboard.
