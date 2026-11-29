# Customer Churn Analysis – Peloton Fitness

## Project Overview

This project analyses customer churn for a subscription-based fitness platform using customer subscription information and monthly workout activity.

The objective is to identify patterns associated with customer cancellations, understand engagement behaviour, and recommend data-driven strategies to improve customer retention.

## Business Objectives

- Calculate overall and monthly customer churn.
- Analyse churn across subscription types, plan tiers, acquisition channels, devices, and age groups.
- Investigate the relationship between workout engagement and customer cancellations.
- Identify customer tenure and annual renewal patterns associated with churn.
- Analyse cancellation reasons and customer support interactions.
- Recommend strategies to improve customer retention.

## Dataset Information

The project uses two datasets:

| Dataset | Description |
|---|---|
| Subscriptions | 4,200 customer records containing subscription details, demographics, acquisition channels, and cancellation information. |
| Usage | 30,525 cleaned customer-month records containing workout activity, active minutes, classes booked, and support tickets. |

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Git and GitHub

## Project Workflow

1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory data analysis
4. Customer churn and tenure analysis
5. Engagement and support analysis
6. Cancellation reason analysis
7. Identification of churn-risk patterns
8. Business recommendations

## Key Findings

- **Overall observed churn:** 42.10% of customers had churned.
- **Subscription type:** Monthly subscribers had a 51.18% cumulative observed churn rate, compared with 26.38% for annual subscribers.
- **Workout engagement:** Customers completing zero workouts had an 11.69% next-month churn rate, compared with 3.00% for highly active customers during tenure months 1–11.
- **Annual renewal:** Annual subscribers had a 54.95% cancellation rate in tenure month 12.
- **Acquisition channel:** Promotional-offer customers had the highest cumulative observed churn rate at 50.79%.
- **Cancellation reasons:** Not using the service enough was the most frequently recorded cancellation reason.

## Business Recommendations

1. Improve customer engagement through personalised workout reminders and activity-based challenges.
2. Contact annual subscribers before their renewal dates to address cancellation risks.
3. Improve onboarding and retention strategies for customers acquired through promotional offers.
4. Investigate recurring technical issues and improve customer support resolution.

## Repository Structure

```text
Customer-Churn-Analysis/
│
├── data/
│   ├── raw/
│   └── cleaned/
│
├── processed/
│
├── notebook/
│   ├── 01_data_loading_and_inspection.ipynb
│   ├── 02_data_cleaning.ipynb
│   └── 03_exploratory_data_analysis.ipynb
│
├── chart_and_dashboard/
│
├── report/
│
├── .gitignore
└── README.md
```

## Conclusion

This project demonstrates how Python-based data analysis can be used to investigate customer churn, identify engagement patterns, and generate actionable business recommendations.

The findings are observational and identify associations rather than proving causation.