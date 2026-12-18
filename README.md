# Predicting late deliveries in a supply chain

Analysis of 180,000 order lines from a global retailer to understand **why orders arrive late** and to **predict late deliveries at the moment the order is placed**.

## Key results
- **57%** of delivered order lines arrive late. The **shipping mode** drives the delay: from 40% late (Standard Class) to **100% late (First Class)**. Market, region or customer segment change the rate by less than 9 points.
- Root cause: **unrealistic promised lead times**. First Class is promised in 1 day but always delivered in 2; Second Class is promised in 2 days but takes 2 to 6 days.
- With promises set on observed lead times, the late rate would fall from **57% to about 4%**.
- Orders placed after 12:00 are late more often (60% vs 54%): a processing cut-off effect.
- Best model (random forest / gradient boosting, information available at order time only, no data leakage): **72% accuracy, ROC AUC 0.77, 89% precision** on orders flagged as late, vs 57% for a naive baseline.

## Power BI dashboard
A 4-page Power BI report on the same data (overview, root causes, what-if on promised lead times, business impact), with a star schema, Power Query and DAX measures: see [`powerbi/`](powerbi/).

## Methods
- Data cleaning and feature engineering with **pandas** (personal data columns dropped)
- Business questions answered in **SQL** (SQLite)
- Root-cause analysis and what-if simulation of promised lead times
- Model comparison with **scikit-learn**: logistic regression, decision tree, random forest, gradient boosting; train/test split and **GridSearchCV grouped by order** to avoid leakage; confusion matrix, ROC curves, permutation importance

## How to run
1. Download `DataCoSupplyChainDataset.csv` from the public dataset *DataCo Smart Supply Chain for Big Data Analysis* (Mendeley Data, https://data.mendeley.com/datasets/8gx2fvg2k6/5) and place it in a `data/` folder.
2. `pip install -r requirements.txt`
3. Open `late_deliveries.ipynb` in Jupyter and run all cells (about 2 minutes).

## Limits
The DataCo dataset is partly simulated, so the results illustrate a method rather than a real company. No cost data is available to size the financial impact of delays.

---
Aksel Khelifa, engineering student at Mines Nancy (Industrial & Decision Engineering)
