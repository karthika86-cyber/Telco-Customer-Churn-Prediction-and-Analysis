# Telco Customer Churn Prediction and Analysis

## Table of Contents
- [Introduction](#introduction)
- [Business Question](#business-question)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Key Findings](#key-findings)
- [Model Performance](#model-performance)
- [Recommendation](#recommendation)
- [Caveats](#caveats)

## Introduction
This project focuses on predicting customer churn for a telecommunications company. By analyzing customer attributes and service usage patterns, the goal is to identify customers at risk of churning and provide actionable, data-driven recommendations to improve retention strategies.

## Business Question
Which customers are most likely to churn, and what factors drive that risk?

## Dataset
The analysis uses the [Telco Customer Churn dataset (Kaggle)](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) — customer-level data including demographics, account information (tenure, contract type, payment method), services subscribed (internet, online security, tech support), and churn status.

## Methodology
1. **Data Validation** — checked for missing values, data types, and class balance.
2. **Exploratory Data Analysis** — examined churn rate by contract type, tenure, monthly charges, and service subscriptions.
3. **Modeling** — built and compared two classifiers:
   - Logistic Regression (scaled features, class-balanced) — chosen for interpretability
   - Random Forest (hyperparameter-tuned, optimized for recall) — chosen for predictive strength
4. **Evaluation** — since churn is imbalanced (~27% churn rate), the models were optimized and evaluated primarily on **recall** for the churn class rather than raw accuracy, since missing an actual churner is costlier than a false alarm in a retention context.

## Key Findings

- **Class imbalance:** the dataset showed roughly 26.6% churn, addressed using `class_weight='balanced'` and optimizing for recall rather than accuracy.
- **Contract type:** month-to-month customers churn at a significantly higher rate than one- or two-year contract holders.
- **Internet service:** fiber optic customers show a notably higher churn probability, while customers without internet service show lower churn.
- **Tenure & total charges:** shorter tenure and lower total charges are consistently associated with higher churn.
- **Monthly charges:** higher monthly charges, particularly combined with short tenure, correlate with increased churn.
- **Payment method:** electronic check payment is positively correlated with churn.
- **Value-added services:** the absence of online security and tech support is a strong churn indicator.

## Model Performance

| Model | Accuracy | Recall (Churn Class) |
|---|---|---|
| Logistic Regression (scaled, balanced) | 72.57% | **79%** |
| Random Forest (tuned) | 75.98% | 76% |

Both models perform well at identifying likely churners; the choice between them depends on whether interpretability (Logistic Regression) or a slightly better accuracy/recall balance (Random Forest) matters more for the deployment context.

## Recommendation

1. **Engage early-tenure customers** with proactive onboarding programs and special offers, since new customers are the most churn-prone segment.
2. **Incentivize longer contracts** through discounts or bundling, given the clear retention advantage of one/two-year commitments over month-to-month.
3. **Investigate fiber optic service quality** — reliability or support issues may be driving the elevated churn seen in this segment.
4. **Protect high-value, short-tenure customers** with personalized plans or loyalty discounts where monthly charges are high.
5. **Review the electronic check payment experience** — this segment shows disproportionately high churn and may point to a friction or trust issue.
6. **Promote value-added services** (online security, tech support) to increase switching costs and perceived value.
7. **Operationalize the model** by scoring customers on churn risk and routing high-risk segments into targeted retention campaigns.
8. **Monitor continuously** — retrain and re-evaluate feature importance periodically as customer behavior shifts.

## Caveats

- **Recall was prioritized over accuracy** — this means the models will flag more customers as "at risk" than actually churn (more false positives), which is a deliberate tradeoff given that a missed churner is more costly than an unnecessary retention offer. This tradeoff should be revisited if retention-offer costs are high.
- **Correlation, not causation** — factors like fiber optic service or electronic check payment are associated with churn but this analysis doesn't establish that changing them would reduce churn; further testing (e.g. an A/B test on an intervention) would be needed to confirm causal impact.
- **Static snapshot** — the dataset reflects a single point in time rather than tracking customers longitudinally, so it can't capture how churn risk evolves within a customer's lifecycle.
