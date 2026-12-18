# Monthly Sales Analysis with Excel and Power Query
I built a refreshable Excel report using fictional sales data from Australia, Nigeria and the United Kingdom.
## What I did
I combined monthly CSVs, cleaned country and salesperson names, merged in salesperson teams, and grouped orders into sales bands. I used PivotTables to compare total sales, order count and average order value.
**Reporting period:** January to April 2026

1. **Highest sales by country:** Australia with a total sum sale amount of $27780.09 across 89 orders, averaging $417 per order.
2. **Top salesperson in each country:** Australia: Mia Chen with a total sale amount of $14676.19.Nigeria: Ada Nwosu with a total sale amount of $13937.71. United Kingdom: Amara Okafor with a total sale amount of $11617.42.
3. **Strongest month:** March had the highest sales at $26910.75.Each month had 60 orders, so this month also had the highest average order value.
**How to refresh:** Open the workbook in Excel and update the Power Query source paths to point to your local sales folder and salesperson lookup CSV.
Start with January to March, then add April and select Refresh All.
Expected check: 180 orders and $76,578.56 before adding April.
After adding April: 240 orders and $101,519.31.
