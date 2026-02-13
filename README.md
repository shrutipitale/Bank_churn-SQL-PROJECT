# Bank Churn Analysis – SQL Project

## Project Overview

This project analyzes customer behavior and financial health in the retail banking sector, focusing on credit card usage and customer churn.

The analysis is performed using MS SQL Server and aims to:

- Understand customer segmentation
- Identify churn indicators
- Analyze financial stability metrics
- Detect high-risk customers
- Support retention strategy decisions

Database Used: MS SQL Server  
Table Used: bank_churn_data  

---

# Domain Terminology & Business Context

## 1. Card Category
Different credit card tiers such as Basic, Silver, Gold, and Platinum.

Business Importance:
- Identifies premium customers
- Helps design targeted rewards and upgrade strategies

---

## 2. Churn
Indicates whether a customer has left the bank.

Business Importance:
- Retention is cheaper than acquisition
- Helps design loyalty and retention programs

---

## 3. Client Number
Unique customer identifier.

Business Importance:
- Links all financial products
- Enables fraud detection and segmentation

---

## 4. Education Level
Customer’s education background.

Business Importance:
- Helps assess financial literacy
- Supports product targeting

---

## 5. Gender
Used for demographic analysis.

Business Importance:
- Helps design gender-based financial products

---

## 6. Income
Customer’s annual income.

Business Importance:
- Determines credit eligibility
- Assesses spending capacity

---

## 7. Marital Status
Indicates family financial responsibility.

Business Importance:
- Supports personalized banking products

---

## 8. Balance
Available account balance.

Business Importance:
- Indicates financial stability

---

## 9. Credit Limit
Maximum borrowing capacity.

Business Importance:
- Reflects bank trust level
- Helps in risk management

---

## 10. Customer Age
Used for demographic segmentation.

Business Importance:
- Supports age-based product offerings

---

## 11. Dependent Count
Number of financial dependents.

Business Importance:
- Indicates financial obligations

---

## 12. Months on Book
Customer tenure with the bank.

Business Importance:
- Measures loyalty and long-term value

---

## 13. Utilization Ratio
Percentage of credit limit being used.

Business Importance:
- High ratio indicates potential financial stress
- Used for risk classification

---

# KPI Analysis

Select Database:

```sql
USE [Bank Churn DB];
```

View Data:

```sql
SELECT * FROM bank_churn_data;
```

## Total Customers

```sql
SELECT COUNT(clientnum) AS Total_Customers 
FROM bank_churn_data;
```

## Average Utilization Ratio

```sql
SELECT ROUND(AVG(utilization_ratio), 2) AS Avg_Utilization 
FROM bank_churn_data;
```

## Average Credit Limit

```sql
SELECT ROUND(AVG(credit_limit), 2) AS Avg_Credit_Limit 
FROM bank_churn_data;
```

## Average Age

```sql
SELECT AVG(customer_age) AS Avg_Age 
FROM bank_churn_data;
```

---

# Granular / Deep Analysis

## 1. Customer Distribution by Card Category

```sql
SELECT card_category, COUNT(clientnum) AS Customer_Count 
FROM bank_churn_data 
GROUP BY card_category 
ORDER BY Customer_Count DESC;
```

---

## 2. Average Balance by Income Level

```sql
SELECT income, AVG(balance) AS Avg_Balance 
FROM bank_churn_data 
GROUP BY income 
ORDER BY Avg_Balance DESC;
```

---

## 3. Customers by Marital Status

```sql
SELECT marital_status, COUNT(clientnum) AS Customer_Count 
FROM bank_churn_data 
GROUP BY marital_status 
ORDER BY Customer_Count DESC;
```

---

## 4. Customer Segmentation by Age Group

```sql
SELECT 
    CASE 
        WHEN customer_age BETWEEN 18 AND 25 THEN '18-25'
        WHEN customer_age BETWEEN 26 AND 35 THEN '26-35'
        WHEN customer_age BETWEEN 36 AND 45 THEN '36-45'
        WHEN customer_age BETWEEN 46 AND 55 THEN '46-55'
        ELSE '56+' 
    END AS Age_Group,
    COUNT(clientnum) AS Total_Customers
FROM bank_churn_data
GROUP BY CASE 
        WHEN customer_age BETWEEN 18 AND 25 THEN '18-25'
        WHEN customer_age BETWEEN 26 AND 35 THEN '26-35'
        WHEN customer_age BETWEEN 36 AND 45 THEN '36-45'
        WHEN customer_age BETWEEN 46 AND 55 THEN '46-55'
        ELSE '56+' 
    END
ORDER BY Total_Customers DESC;
```

---

## 5. Highest Credit Utilization Customers (Top 10)

```sql
SELECT TOP 10 
    clientnum, 
    customer_age, 
    income, 
    credit_limit, 
    utilization_ratio
FROM bank_churn_data
ORDER BY utilization_ratio DESC;
```

---

## 6. High Credit Limit but Low Balance Customers

```sql
SELECT TOP 10
    clientnum, 
    customer_age, 
    income, 
    credit_limit, 
    balance, 
    ROUND((balance * 100.0 / credit_limit), 2) AS Balance_Percentage
FROM bank_churn_data
WHERE balance < (0.2 * credit_limit)
ORDER BY Balance_Percentage ASC;
```

---

## 7. Longest Relationship Customers

```sql
SELECT TOP 10 
    clientnum, 
    customer_age, 
    months_on_book, 
    income, 
    balance
FROM bank_churn_data
ORDER BY months_on_book DESC;
```

---

## 8. Average Dependent Count by Income Group

```sql
SELECT 
    income, 
    ROUND(AVG(dependent_count), 2) AS Avg_Dependents
FROM bank_churn_data
GROUP BY income
ORDER BY Avg_Dependents DESC;
```

---

## 9. Credit Utilization Risk Classification

```sql
SELECT 
    clientnum, 
    customer_age, 
    income, 
    credit_limit, 
    utilization_ratio,
    ROUND((utilization_ratio * 100.0), 2) AS Utilization_Percentage,
    CASE 
        WHEN utilization_ratio > 0.8 THEN 'High Risk'
        WHEN utilization_ratio BETWEEN 0.5 AND 0.8 THEN 'Moderate Risk'
        ELSE 'Low Risk' 
    END AS Risk_Level
FROM bank_churn_data
ORDER BY utilization_ratio DESC;
```

---

## 10. VIP Segmentation (High Tenure Customers)

```sql
SELECT 
    clientnum, 
    customer_age, 
    months_on_book, 
    income, 
    balance, 
    credit_limit
FROM bank_churn_data
WHERE months_on_book > 53
ORDER BY balance DESC;
```

---

# SQL Concepts Used

- Aggregate Functions (COUNT, AVG, ROUND)
- CASE Statements
- GROUP BY and ORDER BY
- Segmentation Logic
- Risk Classification
- Top N Analysis
- Financial Ratio Calculations

---

# Business Insights Delivered

- Customer demographic segmentation
- Credit risk identification
- High-value customer detection
- Spending behavior analysis
- Tenure-based loyalty insights
- Income-based financial profiling

---

# Conclusion

This project demonstrates:

- Strong SQL querying skills
- Business understanding of retail banking
- Customer segmentation techniques
- Financial risk assessment logic
- Data-driven decision support capabilities
