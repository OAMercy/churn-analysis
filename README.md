# Churn Analysis
Analysis on Churn dataset, this project aims to provide insights into the reasons why customers are churning through the available information in this dataset. This project is based on a company that runs various internet services which are: PhoneService, online security, streaming movies, online backup, device protection, techsupport, streaming TV and wants to understand why there is reduction in the use of their services and how they can improve in that aspect.
### Data Source
Churn dataset : The primary dataset used for this project was gotten from Kaggle website.
### Tools used: Microsoft Excel, Power Query, Power BI

## Data Cleaning 
The data was cleaned using Power Query
- Checked for duplicates and none was found
- Added a conditional column to categorize the tenure used by each customer respectively(For customers whose tenure <= 10 "Low users", >10 & <25 "Average users, > 25 & < 50 "High users", > 50 "Stable users").
- Counted number of services used by the customers by unpivoting all services column and named the columns "Service & Subscribed" then loaded it for analysis

## Dashboard and analysis Reports
```
DAX FUNCTIONS:
Total customers: COUNTROWS('01 Churn-Dataset (18)')
Total Revenue: SUM('01 Churn-Dataset (18)'[TotalCharges])
Total Churn: CALCULATE(COUNTROWS('01 Churn-Dataset (18)'),'01 Churn-Dataset (18)'[Churn]="yes")
Churn Rate:  DIVIDE(CALCULATE(COUNT('01 Churn-Dataset (18)'[customerID]), '01 Churn-Dataset (18)'[Churn]="yes"),COUNT('01 Churn-Dataset (18)'[customerID]))
Loss due to churn : CALCULATE(SUM('01 Churn-Dataset (18)'[TotalCharges]),'01 Churn-Dataset (18)'[Churn]="Yes")
Percentage Loss : DIVIDE([Total loss], SUM('01 Churn-Dataset (18)'[TotalCharges]),100)
```

## Exploratory Data Analysis
- Why are customers Churning?
- What is driving low performance?
- What can be done to reduce Churning?
### Results and Findings 
- Majority of the customers did not use supports tickets before churing
- Month to month ccontract customers churned the most
- A higher percentage of churned customers used Electronic Payment method
- Average of monthly charges for churned customers is higher than that of active customers
### Recommendations
- Creating awareness of support tickest and providing step by step guidance on how to go about the use of support tickets as they backoff at early stage of using the services
- Extension of contract for month to month contract customers, provision of long term incentives
- As there might be issues with electronic check payment metthod, there is need to look into it for hidden charges deduction which might be a major reason for customers to churn
- Review Charges 




