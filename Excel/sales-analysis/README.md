Bike Buyers Analysis (Excel)

Objective
Identify which customer characteristics (age, income, region, commute distance, etc.) are linked to buying a bike, and present the results in an Excel dashboard.

Dataset
- File: `Excel_Project_Dataset.xlsx` (sheet: `bike_buyers`)
- 1,026 rows and 13 columns
- Columns: ID, Marital Status, Gender, Income, Children, Education, Occupation, Home Owner, Cars, Commute Distance, Region, Age, Purchased Bike

Tools and Techniques
- Microsoft Excel
- Data cleaning (removing duplicates, standardising labels)
- Pivot tables and pivot charts
- Slicers for interactive filtering
- Dashboard design

Process
1. Data cleaning: Removed 26 duplicate records. [Add any other steps, e.g. replaced "M"/"S" with "Married"/"Single", "M"/"F" with "Male"/"Female"]
2. Age brackets: Grouped age into [e.g. Adolescent, Middle Age, Old] to make patterns easier to see.
3. Analysis: Built pivot tables comparing bike purchases by [region, income, commute distance, age group, etc.].
4. Dashboard: Combined the charts and slicers into one interactive dashboard.

Key Findings
- [Finding 1, e.g. Customers who commute 0-1 miles bought more bikes than those who commute 10+ miles]
- [Finding 2, e.g. Purchase rate by region]
- [Finding 3, e.g. Which age group buys the most]

Dashboard Preview
![Dashboard](screenshots/dashboard.png)

## Files
- `Excel_Project_Dataset.xlsx`: the workbook
- `screenshots/`: dashboard and chart images
