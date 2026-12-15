# Walmart Retail Analysis

Excel analysis of Walmart sales data: 3 stores, 51 products, 18 weeks (Jan to May 2021), 2,748 sales lines. I cleaned the data, built pivot tables, and created a dashboard to find where the business gains and loses profit.

![Dashboard](dashboard.png)

## Business questions
- How are sales and margin trending?
- Do promotions actually make money?
- Where does stock run out, and where is it wasted?
- Which products and categories matter most?

## Key findings
- **Promotions cost more than they earn:** promoted sales sold 22% more units than the same products without a promo, but earned 30% less gross profit. Clearance and Seasonal were the worst.
- **Grocery is the problem area:** 48% of revenue, but 80% of stockouts and 81% of shrink cost. Fresh items run on about 0.6 weeks of stock.
- **Other categories are over-stocked:** about 1.5 weeks of stock with only a 2.8% stockout rate.
- **Baby has the lowest margin** (15.0% vs 25.2% overall), driven by diapers.
- **Stores perform alike:** margins range from 25.1% to 25.3%.
- **Sales are steady:** the monthly drop in May only appears because the data ends on 3 May.

## What I did
1. **Data cleaning:** fixed misaligned product names, trimmed and standardised IDs, fixed promotion labels, and filled missing discounts and revenue using the data's own formulas (every fix is logged in the Cleaning_Log sheet).
2. **Analysis:** pivot tables plus formula-driven tables for promotion lift, stockouts, shrink and product performance.
3. **Dashboard:** KPIs, six charts, and recommended actions.

## Tools
Excel (pivot tables, SUMIFS / COUNTIFS / INDEX-MATCH formulas, charts)

## Files
- `Walmart_Retail_Analysis_Dashboard.xlsx`: the full workbook (Dashboard, analysis sheets, cleaned data, raw data, cleaning log)
