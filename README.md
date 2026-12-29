# Telco Customer Churn Analysis
 
An end-to-end exploratory data analysis in Python that finds which customers leave a telecom company, why, and where a retention team should focus first.
 
## Business Problem
 
A telecom company loses a noticeable share of its subscribers each period, but does not know who is leaving or why, so retention offers are untargeted and expensive. This project measures the size of the problem, identifies the factors linked to churn, and recommends actions for the retention team.
 
**Key metric:** Churn Rate = churned customers / total customers (a customer has churned when `Churn = "Yes"`, meaning they left within the last month).
 
## Dataset
 
- **Telco Customer Churn** (IBM sample data), available free on [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- 7,043 customers, 21 columns covering demographics, subscribed services, account details and churn status
 
## Approach
 
1. **Data Understanding:** shape, data types, summary statistics, duplicate and missing value checks, churn distribution
2. **Data Preparation:** converted `TotalCharges` from text to numeric and handled hidden blank values, checked the meaning of the "No internet service" labels using cross-tabulation, standardised `SeniorCitizen`, created `tenure_group` and `Churn_flag`
3. **Exploratory Data Analysis:** churn rate by contract, tenure, internet service and add-ons, monthly charges, payment method, billing type and demographics, then combined factors to find the highest-risk segment
4. **Insights and Recommendations**
 
## Key Findings
 
- The overall churn rate is **26.5%** (1,869 of 7,043 customers).
- **Contract type** is the strongest driver: month-to-month customers churn at 42.7%, against 2.8% for two-year contracts.
- **The first year is the danger period:** customers with 0-12 months of tenure churn at 47.4%.
- **Fiber optic** customers churn at 41.9% (DSL: 19.0%), but mostly on month-to-month contracts.
- Customers without **online security or tech support** churn at about 42%, against about 15% for those who have them.
- **Electronic check** users churn at 45.3%, against 15% to 17% for automatic payment methods.
- Gender makes no difference to churn.
- The highest-risk segment, **new month-to-month fiber optic customers**, churns at **70.2%**, against 20.0% for everyone else.
 
## Recommendations
 
1. Move month-to-month customers onto longer contracts with a discount, price lock or free add-on.
2. Build a first-year retention programme (onboarding check-ins and early loyalty offers).
3. Investigate the fiber experience and bundle security and tech support with new fiber plans.
4. Encourage electronic check users to switch to automatic payment.
 
Findings show associations, not proven causes, so any offer should be tested on a small group before a full rollout.
 
## Tools
 
Python, pandas, NumPy, Matplotlib, Seaborn, Google Colab
 

## Repository Structure
 
```
├── Telco_Churn_Analysis.ipynb   # Full analysis notebook
└── README.md
```
 