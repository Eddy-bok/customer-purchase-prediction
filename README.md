# Customer Purchase Prediction and Conversion Analytics

## About

This project builds a predictive analytics workflow for identifying online shopping sessions that are likely to result in a purchase. Using session-level browsing behavior, visitor context, traffic information, and engagement metrics, the project models purchase likelihood and translates model outputs into business-facing conversion insights.

The project expands an earlier from-scratch logistic regression implementation into a full applied machine learning workflow using a larger customer behavior dataset, leakage-safe preprocessing, model comparison, threshold analysis, and feature-importance interpretation.

## Project Objective

The goal of this project is to predict whether an online shopping session will result in revenue.

The project focuses on three main questions:

1. Which customer browsing behaviors are associated with purchase conversion?
2. Which machine learning model best identifies likely purchase sessions?
3. How can model probabilities support a conversion-targeting use case?

A conversion-targeting use case means using predicted purchase probability to identify sessions or customers that may be worth targeting with marketing actions such as promotions, recommendations, retargeting, or personalized outreach.

## Dataset

The project uses the Online Shoppers Purchasing Intention dataset from the UCI Machine Learning Repository. The dataset is licensed under CC BY 4.0.

Dataset source: UCI Machine Learning Repository — Online Shoppers Purchasing Intention Dataset.

If you use this dataset, cite the original dataset/paper as requested by the repository.

Each row represents an online shopping session. The target variable is `Revenue`, where:

- `False` means the session did not result in a purchase
- `True` means the session resulted in a purchase

After duplicate removal, the cleaned modeling dataset contains:

- 12,205 sessions
- 17 input features
- 1 target variable

The target distribution is imbalanced:

| Outcome | Sessions | Percentage |
|---|---:|---:|
| No Purchase | 10,297 | 84.37% |
| Purchase | 1,908 | 15.63% |

Because purchase sessions are the minority class, the project evaluates models using precision, recall, F1-score, ROC-AUC, confusion matrices, and threshold analysis rather than relying on accuracy alone.

## Key Features

The dataset includes behavioral, engagement, traffic, and visitor-context features such as:

- `ProductRelated`
- `ProductRelated_Duration`
- `BounceRates`
- `ExitRates`
- `PageValues`
- `Month`
- `OperatingSystems`
- `Browser`
- `Region`
- `TrafficType`
- `VisitorType`
- `Weekend`

Integer-coded variables such as `OperatingSystems`, `Browser`, `Region`, and `TrafficType` are treated as categorical features rather than continuous numeric variables.

## Workflow

The project workflow includes:

1. Project setup and reproducible folder paths
2. Dataset loading and inspection
3. Duplicate review and removal
4. Target distribution and class imbalance analysis
5. Visitor-type and behavioral conversion analysis
6. Feature grouping by modeling role
7. Leakage-safe train-test split
8. Preprocessing with `ColumnTransformer`
9. Logistic Regression baseline model
10. No-`PageValues` sensitivity check
11. Random Forest model
12. Gradient Boosting model
13. Main model comparison
14. Threshold analysis for the selected model
15. Confusion matrix evaluation
16. Feature-importance interpretation
17. Final project conclusion and limitations

## Exploratory Insights

Purchase sessions showed stronger engagement patterns than non-purchase sessions.

Key behavioral differences included:

- Higher product-related page activity
- Longer product-related browsing duration
- Higher page-value signals
- Lower exit behavior
- Different visitor-type conversion patterns

`PageValues` emerged as the strongest individual predictor, so the project included a no-`PageValues` sensitivity check to evaluate whether broader browsing and session-context features still contained useful predictive signal.

## Models Compared

The main model comparison used three model families:

| Model | Role |
|---|---|
| Logistic Regression | Interpretable linear baseline |
| Random Forest | Non-linear bagging ensemble |
| Gradient Boosting | Boosted tree-based model |

A separate no-`PageValues` Logistic Regression model was used as a feature-ablation sensitivity check, not as a separate model family.

## Main Model Results

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression — All Features | 0.8476 | 0.5084 | 0.7958 | 0.6204 | 0.9097 |
| Random Forest — All Features | 0.8964 | 0.7345 | 0.5288 | 0.6149 | 0.9252 |
| Gradient Boosting — All Features | 0.8669 | 0.5481 | 0.8508 | 0.6667 | 0.9377 |

Gradient Boosting produced the strongest overall balance for the conversion-targeting objective, with the highest recall, F1-score, and ROC-AUC.

## PageValues Sensitivity Check

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression — All Features | 0.8476 | 0.5084 | 0.7958 | 0.6204 | 0.9097 |
| Logistic Regression — Without PageValues | 0.6497 | 0.2792 | 0.7827 | 0.4116 | 0.7556 |

Removing `PageValues` substantially reduced model performance, confirming that it is a dominant predictive feature. However, recall remained relatively strong, suggesting that other browsing and session-context features still contain useful purchase signals.

## Final Selected Model

The final selected model is:

```text
Gradient Boosting — Threshold 0.70
```

The selected operating point achieved:

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Gradient Boosting — Threshold 0.70 | 0.8959 | 0.6435 | 0.7513 | 0.6932 | 0.9377 |

At the selected threshold, the model correctly identified 287 of 382 actual purchase sessions while incorrectly flagging 159 non-purchase sessions as purchases.

This threshold provides a practical balance between identifying likely buyers and controlling false positives.

## Feature Importance

The selected Gradient Boosting model relied most heavily on `PageValues`, confirming the exploratory analysis and sensitivity check.

Because `PageValues` dominated the main feature-importance chart, a secondary feature-importance view was also created without `PageValues` in the visualization. This helped highlight additional predictive signals such as:

- Month: November
- Product-related browsing duration
- Month: May
- Exit rate
- Administrative page activity
- Product-related page activity
- Bounce rate

These importance scores should be interpreted as model-based predictive signals, not proof that any single feature directly causes a purchase.

## Visual Results

The project includes visualizations for:

- Purchase outcome distribution
- Conversion rate by visitor type
- Behavioral differences by purchase outcome
- Log-scaled `PageValues` comparison
- Product-related browsing duration comparison
- Gradient Boosting threshold tradeoff
- Selected-model confusion matrix
- Gradient Boosting feature importance
- Secondary feature importance excluding `PageValues`

Generated visuals are saved in the `images/` folder.

## Repository Structure

```text
customer_purchase_prediction/
│
├── data/
│   └── online_shoppers_intention.csv    
│
├── images/
│   ├── purchase_outcome_distribution.png
│   ├── conversion_rate_by_visitor_type.png
│   ├── log_pagevalues_by_purchase_outcome.png
│   ├── log_product_related_duration_by_purchase_outcome.png
│   ├── gradient_boosting_threshold_tradeoff.png
│   ├── confusion_matrix_gradient_boosting_threshold_070.png
│   ├── gradient_boosting_feature_importance.png
│   └── gradient_boosting_secondary_feature_importance.png
│
├── notebooks/
│   ├── customer_purchase_prediction_logistic_regression.ipynb
│   └── customer_purchase_prediction_conversion_analytics.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt
```

## Notebooks

### Main Notebook

```text
notebooks/customer_purchase_prediction_conversion_analytics.ipynb
```

This is the main flagship predictive analytics notebook.

### Supporting Technical Notebook

```text
notebooks/customer_purchase_prediction_logistic_regression.ipynb
```

This earlier notebook demonstrates the mechanics of logistic regression from scratch, including the sigmoid function, cost function, gradient descent, regularization, prediction, and evaluation on a small instructional dataset.

## Tools and Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter Notebook

## How to Run

1. Clone the repository.

```bash
git clone https://github.com/Eddy-bok/customer-purchase-prediction-conversion-analytics.git
cd customer_purchase_prediction
```

2. Create and activate a virtual environment.

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

3. Install dependencies.

```bash
pip install -r requirements.txt
```

4. Open the main notebook.

```bash
jupyter notebook notebooks/customer_purchase_prediction_conversion_analytics.ipynb
```

## Limitations and Future Improvements

Although the final Gradient Boosting model performed well, `PageValues` was the dominant predictive feature. This may make the model highly effective, but it also means performance depends heavily on one feature that is closely associated with purchase behavior.

The project also uses a static session-level dataset and does not include long-term customer history, customer identifiers, marketing campaign cost, or revenue value per transaction.

Future improvements could include:

- Testing XGBoost, LightGBM, or CatBoost
- Calibrating predicted probabilities
- Adding campaign-cost and expected-revenue analysis
- Validating the model on newer customer-session data
- Building a scoring pipeline for ranking likely purchase sessions
- Creating a dashboard for conversion monitoring and threshold tradeoffs

## Author

Edidiong Ibokete  
[GitHub Profile](https://github.com/Eddy-bok)