# Telecom-customer-churn-analysis
Power BI capstone project
# Telecom Customer Churn Analysis (Power BI)

## Project Overview
Customer churn is a major challenge for telecom companies because losing customers directly affects revenue. This project analyzes telecom customer data to identify factors that contribute to churn and uncover insights that can help improve customer retention.

The analysis was performed using **Power BI** with interactive dashboards that examine customer behavior, service usage, and revenue patterns.

---

## Dataset
The dataset contains customer usage and subscription information including:

- State
- Account Length
- International Plan
- Voice Mail Plan
- Customer Service Calls
- Total Day / Evening / Night / International Minutes
- Total Charges
- Churn Status

Each row represents a telecom customer.

---

## Data Preparation
Data was transformed in **Power Query** by:

- Creating **Total Charge** column
- Creating **Tenure Month** column
- Grouping **Customer Service Calls**
- Cleaning categorical values

---

## Key Measures Created (DAX)

- Churn Rate
- Average Revenue Per User (ARPU)
- Customer Support Call Average
- Churn Rate Previous Month
- Churn MoM % Change

---

## Dashboard Sections

### 1️⃣ Churn Overview
- Churn Rate KPI
- ARPU KPI
- Churn MoM % Change
- Churn Rate by Tenure Month
- Churn by International Plan and Voice Mail Plan

### 2️⃣ Customer Behavior
- Churn Rate by Customer Service Call Groups
- Customer Support Call Average by Churn
- Support Calls vs Churn Scatter Plot

### 3️⃣ Revenue Insights
- ARPU by Tenure Month
- Total Charge vs Churn
- ARPU by International Plan and Voice Mail Plan

---

## Key Insights

- Customers who make **4+ service calls have significantly higher churn rates**.
- Customers with **international plans show higher churn probability**.
- **Newer customers (low tenure months) are more likely to churn**.
- Churned customers generate noticeable **revenue loss** for the company.

---

## Tools Used
- Power BI
- Power Query
- DAX
- Microsoft Excel


---

## Author
Pearl Ezeugo  
Aspiring Data Analyst
