# Bank Customer Churn Analysis

## Project Overview
An end-to-end banking data analytics project using Python and Power BI to identify customer churn patterns and support customer retention strategies.

## Business Problem
Which customer segments exhibit higher churn rates, and what factors should the bank consider when developing customer retention strategies?

## Tools & Technologies
- Python
- Pandas
- Jupyter Notebook
- Microsoft Power BI
- DAX

## Project Workflow
- Data inspection and cleaning using Python
- Data transformation and feature creation
- Exploratory data analysis
- KPI development using DAX
- Interactive dashboard development
- Customer churn analysis and business recommendations

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Customers | 10,000 |
| Churned Customers | 2,037 |
| Retained Customers | 7,963 |
| Churn Rate | 20.37% |
| Retention Rate | 79.63% |

## Dashboard

### Page 1: Customer Churn Overview

Analysis of customer churn across age groups, gender, geography, activity status and tenure.

![Customer Churn Overview](Churn_Overview.png.png)

### Page 2: Churn Drivers

Detailed analysis of customer characteristics associated with churn to identify potential retention opportunities.

![Churn Drivers](Churn_Drivers.png.png)

## Key Insights
- Approximately one in five customers has churned.
- Customers aged 51–60 exhibit the highest churn rate among age groups.
- Female customers have a higher observed churn rate than male customers.
- Customer activity status and geography reveal differences in churn patterns.

## Business Recommendations
- Prioritize retention campaigns for customer segments with higher churn rates.
- Improve engagement with inactive customers.
- Develop targeted retention strategies based on customer demographics and behaviour.
- Regularly monitor churn and retention KPIs.

## Limitations
- The analysis identifies historical associations rather than causal relationships.
- The dashboard supports customer retention decisions but does not predict individual customer churn.

## Repository Structure
- `dataset/` – Raw and cleaned datasets
- `Bank_churn_analysis.ipynb` – Python data analysis notebook
- `Bank Customer Churn Analysis.pbix` – Interactive Power BI dashboard
- Dashboard screenshots
- `README.md` – Project documentation

## Author
Naveen Bemad
