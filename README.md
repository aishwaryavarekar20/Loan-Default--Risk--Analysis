# Loan Default  Risk Analysis Dashboard

## Problem Statement

This dashboard helps a lender understand its loan portfolio. It shows how loan amounts are spread across loan purposes, employment types, age groups, credit score categories, education levels and income brackets, and how default rates have changed over time. With these views, the lender can see where defaults concentrate and where risk is building up.

Unemployed applicants have the highest default rate among employment types at 3.39%, followed by part-time (3.01%) and self-employed (2.56%) applicants. So the lender should give these groups closer attention when assessing risk.

The default rate by year stayed between about 11.5% and 11.7% from 2013 to 2017, so the lender should also look for the causes behind that steady level of defaults.


## Motivation
Lenders need to know which borrower segments carry the most risk, and where that risk is growing, before they approve new loans. Raw loan records make these patterns hard to see. This report puts them in one place so a lender can compare segments and spot where defaults concentrate.

### Steps followed

- Step 1 : Connected Power BI Desktop to the loan database in Microsoft SQL Server using Get Data > SQL Server.
- Step 2 : Installed the On-premises data gateway in Standard mode so that the Power BI Service can refresh data from SQL Server.
- Step 3 : Imported the loan data into Power BI Desktop and checked the column quality and column profile options in Power Query Editor.
- Step 4 : Cleaned the data in Power Query where needed. [Add any transformations you applied.]
- Step 5 : Created DAX measures for the calculations used across the dashboards, such as default rate, year-over-year change and year-to-date loan amount.

  Example DAX expression:

        [Average Income by Employment Type] = [CALCULATE(AVERAGE(Loan_default[Income]),ALLEXCEPT('Loan_default','Loan_default'[EmploymentType]))]

- Step 6 : Built three report pages:
  - Loan Default and Overview
  - Applicant Demographics & Financial Profit
  - Financial Risk Metrics
- Step 7 : Applied a theme and added slicers for [list your slicers, e.g. Year, Employment Type].
- Step 8 : Published the report to Power BI Service.

# Snapshot of Dashboard (Power BI Service)
Dashboard 1
<img width="1325" height="732" alt="Dashboard 1" src="https://github.com/user-attachments/assets/38e6c3bc-6c70-4072-90b9-d934d5d93cba" />

Dashboard 2 
<img width="1332" height="727" alt="Dashboard 2" src="https://github.com/user-attachments/assets/549c29a4-f35f-4168-8f22-4c27a4bac0cc" />

Dashboard 3
<img width="1336" height="730" alt="Dashboard 3" src="https://github.com/user-attachments/assets/3e2539bf-ec0a-4774-b0f7-9e1f0b27d93a" />

## Key Metrics

| Metric | Meaning |
|---|---|
| Default Rate (%) by Year | Share of loans that defaulted in each year |
| Default Rate (%) by Employment Type | Share of loans that defaulted for each employment type |
| Total Loan Amount by Purpose | Total loan value for each loan purpose |
| Average Loan Amount by Age Group | Mean loan size for each age group |
| Average Income by Employment Type | Mean applicant income for each employment type |
| Median Loan Amount by Credit Score | Median loan size for each credit score category |
| Total Loan (Adults) by Credit Score Bins | Loan value for adult applicants, grouped by credit score |
| Number of Loans by Education Type | Loan count for each education level |
| YoY Loan Amount Change | Year-over-year change in total loan value |
| YoY Default Amount Change | Year-over-year change in defaulted loan value |
| YTD Loan Amount | Year-to-date loan value, split by credit score and marital status |

## Features

- **Loan distribution views:** See how loan amounts are spread across loan purpose, employment type, age group, credit score, education, and income bracket.
- **Default rate analysis:** Compare default rates by employment type and year to find where defaults concentrate.
- **Year-over-year tracking:** Monitor changes in total loan amount and defaulted loan amount from one year to the next.
- **Credit and demographic breakdowns:** Compare median loan size by credit score and average loan size by age group, with marital status and dependents shown in the adult segments.
- **Income and employment comparison:** Compare average income across employment types to see how earnings differ between groups.
- **Drill-down analysis:** Use the decomposition tree to break down loan amounts by income bracket and employment type.
- **Interactive filtering:** Use slicers and cross-filtering to focus on a specific segment or time period.

## Tools Used

| Tool | Purpose |
|---|---|
| Microsoft SQL Server | Stores the loan database |
| Power BI Desktop | Builds the report, data model, and visuals |
| Power Query Editor | Cleans and prepares the loan data |
| DAX | Creates measures such as default rate, year-over-year change, and year-to-date loan amount |
| On-premises data gateway (Standard mode) | Lets the Power BI Service refresh data from SQL Server |
| Power BI Service | Publishes and shares the report |

