# Bank Transactions Analysis Using PostgreSQL and Power BI

> **One-line summary:** Analysed 5 million synthetic banking transactions across five connected tables to understand activity over time, branch performance, customer channels and loan default risk.

**Tools:** PostgreSQL · SQL · pgAdmin · VS Code · Power BI · GitHub  
**Data:** Synthetic (created for learning and portfolio purposes, no real customer or banking information) · 5 million transactions, 2023-2025 · 5 tables  
**Status:** Completed

---

## 🎯 Objective

How does a bank's daily activity change over time? Which branches handle the most money? And are some borrowers more likely to struggle with loan repayments?

The goal was to turn a large collection of banking records into useful insights that help explain customer activity, branch performance and lending risks.

---

## 🧭 Methodology

1. **Data Exploration:** Reviewed the five connected tables and checked row counts, missing values and duplicates.
2. **Data Cleaning:** The dataset deliberately includes messy data (duplicates, nulls, inconsistent city names), which I cleaned in SQL.
3. **Analysis:** Answered five business questions in PostgreSQL using CTEs, window functions and joins.
4. **Visualisation:** Built charts and interactive dashboards in Power BI.

---

## 🗂️ Data Exploration and Preparation

**Data summary:** Five connected datasets covering 2023-2025.

| Dataset | Records |
|---|---:|
| Transactions | 5,000,000 |
| Accounts | 130,000 |
| Customers | 100,000 |
| Loans | 20,000 |
| Branches | 20 |

**Steps taken:**
- **Loaded the data** into PostgreSQL and managed it with pgAdmin.
- **Missing values:** Approximately 1% of transactions had a missing channel value. <!-- TODO: add what you did with them, and any other nulls you found (e.g. missing income) -->
- **Duplicates:** <!-- TODO: how many duplicates did you find and remove? -->
- **Inconsistent city names:** <!-- TODO: give one example, e.g. "Mogadishu" vs "Muqdisho", and how you standardised it -->

---

## 📊 Analysis and Visualisation

### 1. Banking Activity Over Time

**Business Question:** How do deposits and withdrawals change month by month?

The first analysis explored how transaction activity changed throughout the three years, including the amount deposited and withdrawn each month.

![Monthly Transaction Trends](./Bank_Project_Portofolio/Images/1_monthly_trends.png)

**Findings:** Monthly transaction volume increased from 72,541 in January 2023 to 209,119 in December 2025. Total deposits were approximately **$205.8 million** and total withdrawals approximately **$198.2 million**. December recorded the highest transaction activity.

[View SQL Query](./Bank_Project_Portofolio/project_sql/1_monthly_transaction_trends.sql)

### 2. Branch Performance

**Business Question:** Which branches have the most transactions and money?

This analysis compared branches based on the number of successful transactions and the total amount of money they handled.

![Top Branches](./Bank_Project_Portofolio/Images/2_top_branches.png)

**Findings:** The four highest-ranking branches by transaction value were all located in Mogadishu. Mogadishu accounted for approximately **41%** of the total money moved and Hargeisa approximately **20%**.

[View SQL Query](./Bank_Project_Portofolio/project_sql/2_top_branches.sql)

### 3. Customer Transaction Channels

**Business Question:** Which channels do customers use, and is it changing?

This analysis examined which channels were used most and how usage changed from year to year.

![Channel Usage](./Bank_Project_Portofolio/Images/3_channel_usage.png)

**Findings:** Mobile App transactions represented approximately **51%** of channel activity. The overall channel mix remained relatively stable across the years. Approximately **1%** of transactions had a missing channel value.

[View SQL Query](./Bank_Project_Portofolio/project_sql/3_channel_usage.sql)

### 4. Loan Default Risk

**Business Question:** Which borrowers are more likely to default?

This analysis compared loan repayment outcomes across customer income groups to understand whether income levels were associated with different default rates.

![Loan Default Risk](./Bank_Project_Portofolio/Images/5_loan_default_risk.png)

**Findings:** Customers earning below $300 per month had a default rate of **19.3%**, compared with **6.9%** for the $300-$599 group and **13.2%** for customers with unknown income. The overall loan default rate was approximately **10.7%**.

[View SQL Query](./Bank_Project_Portofolio/project_sql/5_loan_default_risk.sql)

### 5. Top Deposit Customers by Branch

**Business Question:** Who are the top three depositors in each branch?

This analysis identified the three customers with the highest successful deposit totals in each branch. The results covered **20 branches and 60 customer rankings**.

| Branch             | Customer ID | Total Deposits |
|:-------------------|------------:|---------------:|
| Hargeisa Branch 2  | 29846       | $183,816.97    |
| Mogadishu Branch 3 | 47568       | $150,114.30    |
| Garowe Branch 1    | 68759       | $131,620.70    |
| Mogadishu Branch 4 | 43430       | $86,817.39     |

[View SQL Query](./Bank_Project_Portofolio/project_sql/4_top_customers.sql)

### Power BI Dashboard

<!-- TODO: add a screenshot of your Power BI dashboard here, e.g. ![Power BI Dashboard](./Bank_Project_Portofolio/Images/dashboard.png) -->

---

## 🔑 Key Findings

1. 📈 **Growth:** Monthly transactions grew from 72,541 to 209,119 over the three years.
2. 🏦 **Concentration:** Mogadishu branches handled about 41% of the money moved, with Hargeisa at about 20%.
3. 📱 **Digital banking:** The Mobile App carried about 51% of channel activity.
4. 💳 **Lending risk:** Borrowers earning under $300 per month had the highest default rate, 19.3% against 10.7% overall.
5. 👥 **High-value customers:** A small group of customers ranked among the top depositors in their branches.

---

## 📝 Summary

Analysed 5 million synthetic banking transactions across five tables in PostgreSQL, using CTEs, window functions and joins to answer five business questions about activity over time, branch performance, customer channels, loan default risk and top depositors. Cleaned deliberately messy data (duplicates, nulls and inconsistent city names) in SQL and presented the results with Power BI. The project strengthened my SQL skills, gave me practice with large datasets, and helped me communicate findings in a way that supports better business understanding.

**Next steps:** <!-- TODO: keep only the ones you really want to do -->
- Add a forecasting view of monthly transactions.
- Repeat the analysis on real banking data if it becomes available.
- Add more risk factors to the loan default analysis, such as loan size or age.

---

## 💻 Code and Files

- 📁 `project_sql/`: SQL scripts for each business question (linked above)
- 📁 `Images/`: charts and dashboard screenshots

```text
Bank_Project_Portofolio/
│
├── README.md
│
├── project_sql/
│   ├── 1_monthly_transaction_trends.sql
│   ├── 2_top_branches.sql
│   ├── 3_channel_usage.sql
│   ├── 4_top_customers.sql
│   └── 5_loan_default_risk.sql
│
└── Images/
    ├── 1_monthly_trends.png
    ├── 2_top_branches.png
    ├── 3_channel_usage.png
    └── 5_loan_default_risk.png
```

---

**Abdulkadir Nor Salah** · [LinkedIn](https://www.linkedin.com/in/abdulkadirnor/) · [GitHub](https://github.com/Abdulnor97) · abdukhadirnor@gmail.com
