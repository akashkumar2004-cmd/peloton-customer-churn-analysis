# Peloton Customer Churn Analysis

## Project Overview

This project analyzes customer subscription, cancellation, and workout activity data from a Peloton-related dataset to identify key patterns associated with customer churn.

The objective is to understand why customers discontinue their subscriptions, identify customer segments with higher churn risk, and develop data-driven recommendations that could help improve customer retention.

The analysis was performed using Python, SQL-oriented data analysis techniques, Excel, and Power BI, with an interactive dashboard developed to communicate the findings.

## Business Problem

Customer retention is an important factor in subscription-based businesses. Understanding why customers cancel their subscriptions can help businesses identify potential problems and improve customer engagement.

This project focuses on the following business questions:

- What is the overall customer churn rate?
- How does churn differ between monthly and annual subscriptions?
- Which acquisition channels are associated with higher churn?
- At what subscription tenure do customers tend to cancel?
- Is workout frequency associated with future customer churn?
- What are the most commonly recorded cancellation reasons?
- What actions could help improve customer retention?

## Tools & Technologies

- **Python:** Data cleaning, preprocessing, and exploratory data analysis.
- **Pandas & NumPy:** Data manipulation and analysis.
- **Matplotlib & Seaborn:** Data visualization.
- **Power BI:** Interactive dashboard development.
- **Microsoft Excel:** Data inspection and analysis.
- **Jupyter Notebook:** Exploratory data analysis and documentation.
- **Git & GitHub:** Version control and project management.

## Dataset

The project uses two primary datasets:

- `subscriptions.csv` – Customer subscription information, plan details, acquisition channels, and cancellation information.
- `usage.csv` – Customer workout activity and monthly engagement information.

The datasets were cleaned, processed, and combined to support customer-level and monthly churn analysis.

*Note: This is a portfolio analysis using the supplied project dataset. The findings should not be interpreted as verified internal Peloton business results.*

## Project Workflow

1. **Data Understanding:** Inspected the datasets, columns, data types, and missing values.
2. **Data Cleaning:** Handled duplicate records, missing values, and data inconsistencies.
3. **Data Preparation:** Combined subscription and usage information and prepared customer-month level data.
4. **Exploratory Data Analysis:** Investigated churn patterns across subscription plans, acquisition channels, customer tenure, and workout frequency.
5. **Dashboard Development:** Built an interactive Power BI dashboard with KPIs, charts, and slicers.
6. **Business Recommendations:** Translated the analytical findings into actionable customer retention strategies.

## Key Findings

### 1. Overall Customer Churn

- Total customers: **4,200**
- Churned customers: **1,768**
- Active customers: **2,432**
- Overall cumulative churn rate: **42.10%**

### 2. Subscription Plan

Monthly subscribers showed a higher churn rate than annual subscribers:

- Monthly plan churn rate: **51.18%**
- Annual plan churn rate: **26.38%**

This indicates a substantial difference in retention between the two subscription types.

### 3. Workout Frequency and Churn

Customers with lower workout frequency showed higher next-month churn rates.

| Workout Category | Next-Month Churn Rate |
|---|---:|
| Zero | 11.69% |
| Low | 9.18% |
| Moderate | 5.40% |
| High | 3.00% |

Customers in the zero-workout category had approximately 3.9 times the next-month churn rate of customers in the high-workout category.

This is an observed association and does not establish causation.

### 4. Customer Tenure

A notable cancellation spike was observed around subscription month 12.

Among annual subscribers reaching month 12, the observed cancellation rate was **54.95%**.

This suggests that the annual renewal period deserves particular attention.

### 5. Cancellation Reasons

The most frequently recorded cancellation reasons were:

- Not using enough: **32.24%**
- Too expensive: **18.21%**
- Found an alternative: **9.90%**
- Other: **9.16%**
- Technical issues: **8.88%**

Approximately 21.61% of cancellation records had no recorded reason, highlighting an opportunity to improve cancellation feedback collection.

## Business Recommendations

Based on the analysis, the following actions could help improve customer retention:

1. **Improve Early Customer Engagement:** Identify customers with low or no workout activity and introduce personalized engagement campaigns.
2. **Focus on Annual Renewals:** Introduce renewal reminders and retention campaigns before the one-year subscription anniversary.
3. **Investigate Pricing Concerns:** Review pricing-related cancellations and evaluate suitable retention offers.
4. **Improve Customer Experience:** Investigate technical issues and address recurring problems affecting customer satisfaction.
5. **Improve Cancellation Data Collection:** Encourage customers to provide cancellation feedback to reduce missing reason records.

## Power BI Dashboard

The interactive Power BI dashboard provides an overview of customer churn and retention patterns.

It includes:

- Total Customers
- Churned Customers
- Active Customers
- Overall Churn Rate
- Monthly Customer Cancellations Trend
- Churn Distribution by Subscription Plan
- Customer Churn by Acquisition Channel
- Churn by Customer Tenure
- Average Active Minutes by Churn Status
- Customer Cancellation Reasons
- Churn Risk by Workout Frequency

Interactive slicers allow users to explore the data by subscription plan, age group, and primary device.

## Limitations

- Some cancellation records do not contain a recorded cancellation reason.
- Usage coverage is incomplete for some customer-month periods, so missing activity records should not automatically be interpreted as zero activity.
- The analysis identifies patterns and associations; it does not establish that a particular factor causes customer churn.

## Repository Structure

```text
peloton-customer-churn-analysis/
│
├── data/
│   ├── raw/
│   └── cleaned/
│
├── processed/
│
├── notebook/
│
├── chart_and_dashboard/
│
├── report/
│
├── .gitignore
└── README.md
```

## Conclusion

This project demonstrates an end-to-end customer churn analysis workflow, from data cleaning and exploratory analysis to interactive dashboard development and business recommendations.

The analysis highlights the importance of customer engagement, subscription renewal periods, and cancellation feedback in understanding customer retention.

The project helped develop practical skills in Python, data analysis, data visualization, and Power BI dashboard development.

---

**Project:** Peloton Customer Churn Analysis  
**Domain:** Customer Analytics | Subscription Analytics | Business Intelligence  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Power BI, Excel, Git & GitHub

The findings are observational and identify associations rather than proving causation.
