# AdventureWorks Sales Performance

An interactive Power BI report exploring sales performance from January through June 2017.

![AdventureWorks dashboard](dashboard.png)

## Business problem

How can AdventureWorks grow revenue while maintaining profitability and reducing its dependence on bike sales?

## Analysis

- Track monthly revenue and compare sales across countries.
- Identify the products and subcategories generating the most revenue.
- Monitor profit, profit margin, and order count.

## Key findings

- Revenue reached $9.19M and profit reached $3.89M, with a 42.34% margin.
- Monthly revenue rose approximately 43% from January to June.
- Mountain, road, and touring bikes accounted for approximately 92% of revenue.

## Recommendation

Test accessory recommendations alongside bike purchases, such as helmets and tires. Track accessory revenue and profit margin during the test to see whether the approach adds profitable sales.

## Tools and methods

- Power BI Desktop
- DAX measures for revenue, cost, profit, margin, orders, and time intelligence
- Relationships between sales, products, calendar, and territories

## Data and calculations

The report uses the supplied AdventureWorks sales and lookup tables. Revenue is calculated as order quantity multiplied by product price. Cost is order quantity multiplied by product cost. Profit is revenue less cost.

## Project files

- `AdventureWorks_Sales.pbix` contains the Power BI report and data model.
- `dashboard.png` shows the report layout and example results.
