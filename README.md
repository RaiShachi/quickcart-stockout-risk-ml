# quickcart-stockout-risk-ml
End-to-end supervised ML classification project for predicting Safe, At-Risk, and Imminent inventory stockout risk using multi-table warehouse data.
# QuickCart Warehouse Inventory Stockout Risk

An end-to-end supervised machine learning classification project for predicting inventory stockout risk across products, stores, and dates.

## Project Objective

The objective is to classify each store-SKU-day combination into one of three stockout-risk categories:

* **Safe**
* **At-Risk**
* **Imminent**

The project focuses particularly on detecting **Imminent** stockouts, since failing to identify an upcoming stockout can result in lost sales and poor customer experience.

## Project Workflow

The project includes:

* Loading and validating multiple datasets
* Data cleaning
* Multi-table data integration
* Missing-value handling
* Exploratory Data Analysis
* Feature engineering
* Time-based train-test splitting
* Categorical encoding
* Feature scaling
* Baseline model creation
* Logistic Regression
* Random Forest Classification
* Confusion Matrix analysis
* Random Forest feature importance
* Model comparison and business interpretation

## Feature Engineering

Several derived features were created, including:

* `reorder_gap`
* `days_of_cover_ratio`
* `supplier_reliability_clean`
* `is_recent_reorder`
* `day_of_month`
* `days_since_festival_start`

Categorical variables such as product category, store size, perishability, festival relevance, and event type were one-hot encoded.

## Train-Test Strategy

A time-based split was used instead of a random row-level split.

* **Training:** October 1–23, 2026
* **Testing:** October 24–30, 2026

This prevents information leakage between repeated store-SKU observations across different dates.

## Model Results

| Model               | Accuracy | Imminent Recall | Imminent F1-Score |
| ------------------- | -------: | --------------: | ----------------: |
| Baseline            |    62.3% |           0.000 |             0.000 |
| Logistic Regression |    92.7% |           0.773 |             0.805 |
| Random Forest       |    93.7% |           0.650 |             0.761 |

## Selected Model

Although Random Forest achieved the highest overall accuracy, **Logistic Regression was selected as the preferred model**.

The primary business objective is identifying products that are about to run out of stock. Logistic Regression achieved a higher **Imminent recall of 77.3%**, compared with 65.0% for Random Forest.

## Key Business Insights

* Festival week increased imminent stockout risk by approximately **2.45×**.
* Lower supplier reliability was associated with greater stockout risk.
* Perishable products showed a higher imminent stockout rate than non-perishable products.
* Overall accuracy alone was not sufficient for selecting the most useful operational model.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

## Repository Structure

```text
├── QuickCart_Stockout_Risk.ipynb
├── README.md
├── requirements.txt
├── images/
└── data/
```

## Dataset

The dataset used for this project is not included in this repository.

The notebook expects the following files:

```text
dim_stores.csv
dim_skus.csv
dim_suppliers.csv
dim_events.csv
fact_inventory_daily.csv
```

Place the authorized dataset files in the appropriate local directory before running the notebook.

## Conclusion

This project demonstrates an end-to-end machine learning workflow for an operational inventory-management problem, from relational data integration and feature engineering to model evaluation and business-focused model selection.
