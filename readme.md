# ConnectWave Customer Churn Prediction & Slack Alerts

**Author:** Nafis Ahmed
**Student ID:** c0959671
**Course:** AML — Applied Machine Learning
**Institution:** Lambton College, Ottawa

---

## Project Overview

ConnectWave Telecom is a growing telecommunications provider experiencing increasing customer churn, especially among prepaid and short-term contract users. This project builds an end-to-end machine learning system that predicts which customers are likely to churn and automatically sends Slack notifications to the retention team when high-risk customers are detected.

## Objectives

1. Analyze customer behaviour and service usage patterns to identify major drivers of churn.
2. Build a predictive model to classify whether a customer is likely to churn.
3. Integrate Slack alerts to notify teams about high-risk customers.
4. Provide actionable insights to improve customer retention strategies.

## Dataset

The dataset contains **7,043 customers** with **21 features** covering demographics (gender, senior citizen status, partner, dependents), services (phone, internet, streaming, security, tech support), and account information (tenure, contract type, payment method, monthly/total charges).

The target variable is `Churn` — whether the customer left the service. The dataset is imbalanced with **73.5% non-churners** and **26.5% churners**.

## Notebook Structure

| Section | Description |
|---------|-------------|
| 1. Context | Business background for ConnectWave Telecom |
| 2. Problem Statement | Why reactive churn detection is costly |
| 3. Objective | Goals of the ML system |
| 4. Data Understanding | Dataset overview, shape, types, and statistics |
| 5. EDA | Visualizations across demographic, service, account, and numerical features |
| 6. Data Preprocessing | Handling missing values, type conversions, encoding |
| 7. Feature Engineering | Created 6 new features: `TenureGroup`, `NumServices`, `AvgChargePerMonth`, `HasStreaming`, `HasSecuritySupport`, `ChargeRatio` |
| 8. Experiment Design | Train/test split strategy and scaling |
| 9. Data Preparation | Final feature matrix assembly |
| 10. Data Modelling | Random Forest classifier training |
| 11. Model Evaluation | Confusion matrix, ROC curve (AUC = 0.843), classification report |
| 12. Model Explainability | SHAP bar plot and beeswarm plot for feature impact analysis |
| 13. Recommendations | 8 actionable retention strategies based on model insights |

## Key Findings

- **Tenure** is the strongest churn predictor — customers in the 0–12 month range churn at ~47%.
- **Fiber optic** internet users churn at ~42%, the highest among internet service types.
- **Month-to-month** contracts have ~42% churn vs. ~3% for two-year contracts.
- **Electronic check** payment users churn at ~45%.
- Customers **without security/support** add-ons churn at ~35% vs. ~15% with them.
- **Gender** has no meaningful impact on churn.

## Model Performance

| Metric | Value |
|--------|-------|
| Accuracy | 77% |
| AUC-ROC | 0.843 |
| Churn Recall | 72% |
| Churn Precision | 55% |
| Churn F1-Score | 0.63 |

The model catches 72% of actual churners. SHAP analysis reveals that **fiber optic internet**, **ChargeRatio**, **two-year contracts**, and **tenure** are the top 4 features driving predictions.

## Slack Integration

The notebook includes a `send_slack_alert()` function that sends automated notifications to a Slack channel when high-risk customers (churn probability ≥ 70%) are detected. The alert includes customer ID, risk score, tenure, monthly charges, and contract type.

**268 high-risk customers** were flagged in the test set, with top risk scores exceeding 95%.

### Slack Notification Screenshot

![Slack Alert Screenshot](Screenshot_2.png)

## Tech Stack

- **Python** (pandas, NumPy, scikit-learn, matplotlib, seaborn)
- **SHAP** for model explainability
- **Slack Incoming Webhooks** for automated alerts
- **Jupyter Notebook** for end-to-end implementation

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Nafis671/AML-3303-Assignment-1.git
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn shap requests
   ```
3. Place the dataset (`connectwave_customer_churn_dataset.csv`) in the same directory as the notebook.
4. Open and run the notebook:
   ```bash
   jupyter notebook ConnectWave_Customer_Churn_Prediction_c0959671.ipynb
   ```
5. To enable Slack alerts, replace `SLACK_WEBHOOK_URL` with your own webhook URL.

## Recommendations

1. **Target new customers (0–12 months)** with onboarding programs and loyalty discounts.
2. **Incentivize contract upgrades** from month-to-month to annual/bi-annual plans.
3. **Review fiber optic pricing and quality** to address disproportionate churn.
4. **Bundle security and support services** as retention levers.
5. **Migrate electronic check users** to automatic payment methods.
6. **Deploy the model for weekly batch predictions** with Slack alerts for proactive retention.