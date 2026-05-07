# Tableau Plot Material

## Dataset to Use
Use the file:

`technology_sales_data.csv`

This file contains sales information for technology products by month, region, product, unit price, units sold, and revenue.

---

## Tableau Plot 1: Total Revenue by Product

### Chart Type
Bar chart

### Steps
1. Open Tableau.
2. Connect to `technology_sales_data.csv`.
3. Drag `Product` to Columns.
4. Drag `Revenue` to Rows.
5. Make sure Tableau is using `SUM(Revenue)`.
6. Rename the sheet: `Total Revenue by Product`.
7. Add a title: `Total Revenue by Product`.

### One-Paragraph Narrative
This plot compares total revenue across the product categories in the dataset. The purpose of this chart is to show which technology product generated the most money during the six-month period. A bar chart is useful because it makes it easy to compare categories side by side. The product with the tallest bar earned the highest total revenue, while the product with the shortest bar earned the lowest total revenue. This type of visualization helps a business understand which products are performing best and which products may need more attention.

---

## Tableau Plot 2: Monthly Revenue Trend

### Chart Type
Line chart

### Steps
1. Open a new worksheet in Tableau.
2. Drag `Month` to Columns.
3. Drag `Revenue` to Rows.
4. Make sure Tableau is using `SUM(Revenue)`.
5. Change the chart type to Line if Tableau does not automatically select it.
6. Sort the months in this order: January, February, March, April, May, June.
7. Rename the sheet: `Monthly Revenue Trend`.
8. Add a title: `Monthly Revenue Trend`.

### One-Paragraph Narrative
This plot shows how total revenue changed from January through June. A line chart is useful because it shows movement over time and makes trends easier to identify. If the line moves upward, it means revenue increased from one month to the next. If the line moves downward, it means revenue decreased. This visualization helps explain whether the business is growing, staying steady, or losing revenue over time. It can also help managers make decisions about future sales goals, product planning, and marketing strategies.

---

## Suggested Dashboard Title
`Technology Sales Dashboard`

## Suggested Dashboard Description
This dashboard analyzes technology sales performance by product, region, and month. It uses revenue and units sold to identify which products and regions performed best and how sales changed over time.