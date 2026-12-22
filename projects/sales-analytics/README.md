# Retail Sales Intelligence & Forecasting

Independent Power BI project by Mahesh Choudhary.

## Problem statement
Retail decision-makers need a unified view of sales, profit, customer segments and geographic demand to identify growth opportunities and plan inventory. This independent project turns historical Superstore transactions into business intelligence and a short-term sales forecast.

## Analytical approach
- Prepared and summarized 5,901 sales rows covering 3,003 distinct orders.
- Compared monthly sales and profit between 2019 and 2020.
- Segmented performance by region, state, customer segment, product category, payment mode and shipping mode.
- Built a 15-day time-series forecast from historical sales.

## Output
A two-page Power BI report: a sales performance dashboard with regional slicers and a sales forecast page with top-state rankings. The dataset totals 1,565,804.32 in sales, 175,262.11 in profit and 22,317 units. Currency is not explicitly identified in the supplied CSV.

## Findings
- West generated 33.37% of sales; East contributed 28.75%.
- California led state-level sales (335,190), followed by New York (186,748).
- Office Supplies led category revenue (643,708), ahead of Technology and Furniture.
- Consumer customers represented approximately 48% of sales.

## Recommendations
- Prioritize high-demand categories and investigate whether regional inventory allocation matches demand.
- Examine margins alongside revenue before prioritizing markets or products.
- Investigate the causes of weaker regional sales rather than assuming low demand.
- Use short-term forecasts as an input to replenishment planning, with forecast accuracy monitored against actual sales.

## Files
- [sales-dashboard.pbix](sales-dashboard.pbix)
- [sales-dataset.csv](sales-dataset.csv)
- [Sales performance dashboard](sales-overview.webp)
- [15-day sales forecast](sales-forecast.webp)

## Limitations
Forecast accuracy was not backtested here. The recommendations are proposed decisions, not measured business outcomes. The dashboard screenshot is a static preview; use Power BI Desktop to explore the original report.
