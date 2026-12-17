# Predicting Late Deliveries at Order Approval in Brazilian E-commerce, and Their Link to Customer Satisfaction
 
MSc capstone project (MSc in Business Data Analytics), by Joel Gunde.
 
This repository holds all the Python code behind the thesis. The code is a sequence of six Jupyter notebooks, run in order. Each notebook has markdown headings, explanations and its full output.
 
## What the project does
 
A marketplace only finds out an order is late after it happens. This project asks whether late delivery can be predicted **at the moment an order is approved** (`order_approved_at`), using only information known at that time, and how the predictions could be used to protect customer satisfaction and manage sellers.
 
- Data: the public Olist Brazilian E-Commerce dataset (orders from 2016 to 2018).
- Target: an order is late if it arrives after the estimated delivery date.
- Split by time, not at random: training 1 Jan to 31 Dec 2017, validation 1 Jan to 30 Apr 2018, test 1 May to 31 Aug 2018. Orders whose outcome was not yet known at the end of a period are purged from the fitting rows.
- Models: logistic regression, random forest and XGBoost, compared against simple baselines (random, seller record, customer-state rule, route rule, promise rule).
- Main metric: area under the precision-recall curve (PR-AUC), because late orders are rare (about 4 percent).
- Leakage rule: delivery timestamps and review data are used only to build the label, the split purge and the satisfaction analysis. They are never features.
- The test set is scored once, with the configuration frozen on validation data.
 
## Repository structure
 
```
olist-late-delivery-prediction/
├── README.md                 this file
├── requirements.txt          Python packages
├── .gitignore
├── notebooks/
│   ├── 01_data_preparation.ipynb
│   ├── 02_features_and_eda.ipynb
│   ├── 03_modelling.ipynb
│   ├── 04_test_explain_robustness.ipynb
│   ├── 05_satisfaction_sellers_alerts.ipynb
│   └── 06_supplementary_checks.ipynb
├── Data/
│   └── README.md             where to get the raw data (CSV files are not stored here)
└── results/
    ├── figures/              PNG figures produced by the notebooks
    └── tables/               small CSV and JSON result tables
```
 
## The notebooks
 
| Notebook | What it does | Main outputs |
|---|---|---|
| 01 Data preparation | Loads and audits the raw CSV files, defines the study population, builds the order-level table and the late label, creates the chronological split | `orders_base`, `reviews_by_order` |
| 02 Features and EDA | Builds 25 features in five groups (order, calendar, promise, geography, seller history), runs leakage tests, explores the training period only | `features`, `feature_groups.json` |
| 03 Modelling | Baselines, logistic regression, random forest and XGBoost tuned on validation, walk-forward validation, operating points, frozen configuration | `frozen_config.json`, trained pipeline |
| 04 Test, explain, robustness | Scores the test set once, bootstrap confidence intervals, calibration, SHAP, ablations, purchase-time prediction | `test_predictions`, results tables, figures |
| 05 Satisfaction, sellers, alerts | Review scores by delivery timing, seller performance, alert rules, promised-date padding, monthly seller scorecard | tables and figures |
| 06 Supplementary checks | Overfitting check, missing values, outliers, cyclic time encoding, multicollinearity, stronger baseline, subgroups, local explanations, seller-level bootstrap | tables and figures |
 
Run them in order. Each notebook reads the files saved by the previous one.
 
## Main results (test period, May to August 2018)
 
| Model | PR-AUC | Lift (PR-AUC divided by the late rate) |
|---|---|---|
| Logistic regression (frozen, primary) | 0.096 | 2.18 |
| Random forest | 0.092 | n/a |
| XGBoost | 0.089 | n/a |
| Seller record baseline | 0.051 | n/a |
| Promise rule baseline | 0.110 | 2.51 |
 
The simple promise rule beats the frozen model on the test period but not on validation, so its advantage is not stable over time. The full results, confidence intervals, calibration, SHAP and the satisfaction analysis are in notebooks 04 and 05.
 
## How to run
 
### Option A: Google Colab (how the notebooks were run)
 
1. Download the raw data (see `Data/README.md`).
2. In Google Drive, create a folder `MyDrive/olist` and put the CSV files in it.
3. Open each notebook in Colab and run all cells in order. The first cell mounts Drive. Processed files are written to `MyDrive/olist/processed`.
4. Missing packages (xgboost, shap) are installed by the notebooks when needed.
 
### Option B: locally
 
1. Create an environment and install the packages:
   ```
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Put the raw CSV files in a folder, for example `Data/raw/`.
3. Point the notebooks at it before starting Jupyter:
   ```
   export OLIST_DIR=Data/raw         # Windows PowerShell: $env:OLIST_DIR="Data/raw"
   export OLIST_OUT=processed
   jupyter notebook
   ```
4. Run the notebooks in order.
 
All random choices use `SEED = 42`.
 
## What is not in this repository
 
- **Raw data.** The Olist CSV files are public but large, so they are not committed. `Data/README.md` says where to download them.
- **Processed files and trained model.** The parquet and pickle files and the saved model (`.joblib`) are recreated by running the notebooks, so they are not committed. Figures and small result tables are kept in `results/`.
- Nothing in the data is confidential, so no notebook outputs were removed.
 
## Data and licence
 
The data is the Brazilian E-Commerce Public Dataset by Olist, published on Kaggle. Check the licence on the dataset page before reusing it. The code in this repository is shared for assessment and learning.
 
