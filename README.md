📊 Telecom Customer Churn Analysis (Power BI)

📌 Project Overview

This project analyzes customer churn patterns in a telecommunications company using **Power BI**. The goal is to identify factors contributing to churn and provide actionable business insights to reduce customer loss.

 🎯 Business Problem:
Customer churn directly impacts revenue. By understanding churn behavior, companies can:  
- Identify high-risk customers  
- Understand churn drivers  
- Improve retention strategies  
- Increase long-term revenue 


🛠 Tools & Technologies Used:

Power BI

DAX (Data Analysis Expressions)

CSV Dataset

Data Cleaning & Transformation


📂 Dataset Description:

| Column / Measure                  | Type    | Description                                     |
| --------------------------------- | ------- | ----------------------------------------------- |
| Account Length                    | Column  | Customer tenure in months                       |
| Age                               | Column  | Customer age                                    |
| Age (bins)                        | Column  | Age grouped into ranges                         |
| Avg Customer Service Calls        | Measure | Average calls to customer service               |
| Avg Monthly GB Download           | Column  | Average data usage                              |
| Churn Category                    | Column  | Reason or type of churn                         |
| Churn Label                       | Column  | Yes/No indicator                                |
| Churn Rate                        | Measure | Percentage of churned customers                 |
| Churn Reason                      | Column  | Reason for leaving                              |
| Churned                           | Column  | Yes/No                                          |
| Contract Type                     | Column  | Month-to-month, 1-year, 2-year                  |
| Customer ID                       | Column  | Unique identifier                               |
| Customer Service Calls            | Column  | Number of service calls                         |
| Demographics                      | Column  | Customer group info                             |
| Device Protection & Online Backup | Column  | Whether customer has protection plan            |
| Extra Data Charges                | Column  | Extra charges for data                          |
| Extra International Charges       | Column  | Extra international call charges                |
| Gender                            | Column  | Male/Female                                     |
| Group                             | Column  | Customer segment                                |
| Intl Active                       | Column  | Flag if international plan active               |
| Intl Calls                        | Column  | Number of international calls                   |
| Intl Mins                         | Column  | Minutes used internationally                    |
| Intl Plan                         | Column  | International plan status                       |
| Local Calls                       | Column  | Number of local calls                           |
| Local Mins                        | Column  | Local minutes used                              |
| Monthly Charge                    | Column  | Monthly bill amount                             |
| Number of Churned Customers       | Measure | Total churned customers                         |
| Number of Customers               | Measure | Total customers                                 |
| Number of Customers in Group      | Column  | Group-level count                               |
| Number of Unique Customers        | Measure | Unique customers                                |
| Payment Method                    | Column  | Payment type (Credit Card, Bank Transfer, etc.) |
| Phone Number                      | Column  | Customer phone                                  |
| Senior                            | Column  | Flag if senior citizen                          |
| State                             | Column  | Customer location                               |
| Total Charges                     | Column  | Total charges billed                            |
| Under 30                          | Column  | Flag if age < 30                                |
| Unlimited Data Plan               | Column  | Flag if unlimited data                          |



📈 Key KPIs Built:

Age (bins) – a derived column for grouping ages.

Avg Customer Service Calls - measure 

Churn Rate – measure

Churned –  derived column from Churn Label.

Demographics – column

Number of Churned Customers – measure.

Number of Customers – measure.

Number of Unique Customers – measure.



📊 Dashboard Features:

Churn Rate

Number of Customers

Number of Unique Customers

Count of Customer ID by churn label

Churn Rate by States

Count of customer ID By Churn Category

Churned Reasons for the Churned customers

Churned Rate according to Demographics

Sum of Customer Service Calls

Avg Customer Service Calls

Avg Customer Service Calls by State and Churn Label


🔍 Key Insights:

Competitor Influence: The #1 reason for churn is "Competitor Offer." This suggests the market is highly price-sensitive and rivals are successfully poaching customers.

The "Unlimited" Trap: Customers on the Unlimited Data Plan who use less than 5GB of data per month have a significantly higher churn rate (over 34%). 

Senior Risk: Senior citizens have a churn rate of 38.5%, nearly 15% higher than the average.

Contract Maturity: Customers on Month-to-Month contracts are 5x more likely to churn than those on Two-Year contracts.


💡 Business Recommendations:

Plan Optimization: Reach out to "Unlimited" plan users with low consumption and offer them a cheaper, tiered data plan. This "down-sell" prevents them from leaving entirely for a competitor.

Senior Retention: Launch a "Senior Support" or "Family Plan" discount to lower the financial burden and increase brand loyalty for the 65+ demographic.

Contract Incentivization: Offer a one-time discount or a "loyalty bonus" (like a streaming subscription) for month-to-month customers who switch to a 1-year or 2-year commitment.

📸 Dashboard Preview

<img width="1470" height="802" alt="Overview" src="https://github.com/user-attachments/assets/9aab21e0-b9c7-4232-a600-3e491ffefc5a" />


📌 Author

Gulam Kazim
Master’s in Computational Science
Data Engineer and Data Analyst

LinkedIn: www.linkedin.com/in/gmmk-5bba5125b
