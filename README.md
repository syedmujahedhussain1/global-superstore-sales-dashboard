# Global Superstore Sales Dashboard | Power BI

Tools: Power BI Desktop, Power Query, DAX, Excel
Dataset: 51,290 orders, 25,728 Order IDs, 796 Customers, 2012-2015

Cleaning in Power Query:
- Handled 41,296 missing Postal Codes (kept as blank, not deleted)
- Checked data types for Order Date, Ship Date, Sales, Profit
- Removed 0 duplicates, verified Row ID is unique

KPIs:
Total Sales: 12.64M | Total Profit: 1.47M | Profit Margin: 11.6%
Total Orders: 25,728 | Avg Order Value: $491.39

Key Insights:
1. Technology leads with 4.74M sales and 663K profit
2. Furniture has high sales (4.11M) but low profit (285K) due to 16.8% discount
3. Tables is only loss-making sub-category (-64K)
4. Copiers is most profitable sub-category (258K)
5. Western Asia (-53K) and Western Africa (-50K) are loss-making regions
