# tableau-bank-churn-analysis
# Bank Customer Churn & Retention Analysis (Tableau)

An interactive 3-dashboard Tableau project analyzing 10,000 bank customers to find who is leaving, why, and which high-value customers the bank should contact first.

🔗 **[View Live Dashboard on Tableau Public](https://public.tableau.com/app/profile/cholleti.shivadeep/viz/BankCustomerChurnRetentionAnalysis/BANKCUSTOMERCHURNOVERVIEW)**

## Business Problem
A retail bank is losing customers and wants to know which segments churn most, what drives it, and how to prioritize retention spending.

## Dataset
- Source: Kaggle, "Churn Modelling" (10,000 customers, 14 columns)
- Fields: credit score, geography, gender, age, tenure, balance, number of products, card ownership, activity status, estimated salary, churn flag (`Exited`)

## Dashboards
1. **Churn Overview:** KPIs, churn by geography (map), age group and gender
2. **Customer Segmentation:** churn by products held, activity status, credit score band, and balance vs. salary
3. **Retention Insights:** adjustable balance threshold, high-value at-risk customers, call list and recommendations

![Churn Overview](https://github.com/cholletishivadeep/tableau-bank-churn-analysis/blob/17dc3d03dfa786e2d6123f9d6fc0c2c4e4010917/dashboard1.png)
![Customer Segmentation](images/dashboard2.png)
![Retention Insights](images/dashboard3.png)

## Key Findings

| Metric | Result |
|---|---|
| Overall churn rate | **20.4%** (2,037 of 10,000 customers) |
| Balance held by churned customers | **~185.6M** |

**By geography:** Germany **32.4%**, Spain **16.7%**, France **16.2%**. Germany has about 25% of customers but 40% of all churn.

**By number of products:** 1 product **27.7%**, 2 products **7.6%**, 3 products **82.7%**, 4 products **100%**. Two products is the healthiest group; 3-4 products is a major red flag (only 326 customers, but nearly all leave).

**By activity:** inactive members **26.9%** vs. active members **14.3%**.

**By age group:** 18-29 **7.6%**, 30-39 **10.9%**, 40-49 **30.8%**, **50-59 56.0% (highest)**, 60+ **27.9%**.

**By gender:** female **25.1%** vs. male **16.5%**.

**By credit score:** poor (<500) 23.7%, fair 21.1%, good 19.2%, excellent 19.8%. Credit score is a weak driver.

**High-value customers:** customers with a balance of 100,000 or more churn at **25.2%** vs. **15.9%** for the rest.

**At-risk customers (balance threshold 100,000):** **2,305** retained customers who are inactive or aged 40+ hold **~306.3M** in balances.

## Recommendations
1. **Investigate Germany:** churn is double that of France and Spain. Review pricing, service quality and local competition.
2. **Review 3-4 product bundles:** near-total churn suggests mis-selling or poor product fit.
3. **Re-engage inactive customers aged 40+**, especially the 50-59 group, with targeted offers.
4. **Give the retention team the weekly At-Risk list**, sorted by balance, to protect the most valuable accounts first.

## Tableau Features Used
Calculated fields, bins and groups, parameters, maps, dashboard actions, navigation buttons, interactive filters, custom tooltips.

## Definitions
- **Churn Rate** = SUM(Exited) / COUNT(CustomerId)
- **At Risk Customer** = retained (Exited = 0), balance ≥ threshold, and (inactive OR age ≥ 40)
- **Balance At Risk** = total balance of At Risk customers

## Repository Structure
```
├── README.md
├── data/        (Churn_Modelling.csv or Kaggle link)
├── workbook/    (.twbx)
└── images/      (dashboard screenshots)
```

## How to Use
Open the Tableau Public link above, or download the `.twbx` from `/workbook` and open it in Tableau Public Desktop.
