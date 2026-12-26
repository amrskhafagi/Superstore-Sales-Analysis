# Superstore Sales Analysis — Business Performance Review

**Author:** Amr Saber Khafagy
**Programme:** Synent Technologies — Data Science Internship, Task 5 (Sales Data Analysis)

## Problem statement

A US retail chain has four years of order-level data and no clear answer to three questions: is revenue growing for the right reasons, which products actually make money, and where is discounting destroying margin.

This project turns 10,800 transaction lines into a business review: monthly revenue trends, product and category performance, profit and discount analysis by region and customer segment, and a set of recommendations that follow directly from the numbers.

## Dataset

| Item | Detail |
| --- | --- |
| Source | Sample Superstore (the standard retail dataset used for sales analytics) |
| Size | 10,800 order lines, 5,009 orders, 793 customers, 21 columns |
| Period | January 2015 to December 2018 |
| Geography | United States, four regions and 49 states |
| Key fields | Order Date, Ship Date, Ship Mode, Segment, Region, State, Category, Sub-Category, Product Name, Sales, Quantity, Discount, Profit |
| Download | https://raw.githubusercontent.com/leonism/sample-superstore/master/data/superstore.csv |

The notebook reads `data/superstore.csv` if present and falls back to the URL above.

## Approach

1. **Data preparation** — parsed order and ship dates, derived `YearMonth` for a gap-free monthly series, computed ship days and profit margin per line, and checked for duplicates and impossible values. Negative profit lines were kept: they are the subject of the profit analysis, not noise.
2. **Headline performance** — revenue, profit, margin, orders, customers, average order value, average discount and average delivery time, plus year-on-year growth.
3. **Monthly revenue trend** — the monthly series with a three-month rolling average, and a seasonality view by calendar month.
4. **Product performance** — category and sub-category ranking by revenue and by profit, the ten largest products, and the sub-categories that lose money.
5. **Discount analysis** — profit and margin by discount band, the correlation between discount and profit, and a comparison of discounted against undiscounted lines.
6. **Geography and segments** — region, state and customer-segment performance on both revenue and margin, plus shipping-mode mix.

## Key results

- Sales reached **$2,297,201** with **$286,397** profit, an overall margin of **12.5%** across 5,009 orders from 793 customers.
- Revenue is strongly seasonal: **November is the strongest month and February the weakest**, a 5.9x gap. Stock, staffing and promotions should follow that curve.
- **2018 sales grew 20.4% year on year while profit grew 14.2%**, so recent growth converts to profit at a lower rate.
- **Technology is the largest category at 36% of sales with a 17.4% margin**; Phones alone contributes $44,516 of profit.
- **Three sub-categories lose money outright — Tables, Bookcases and Supplies** — turning over $368,519 of sales and losing $22,387. They are the fastest available profit win.
- **Discounting is the cause.** Undiscounted lines run at a 29.5% margin, discounted lines at −2.9%, and the correlation between discount and profit is **−0.54**. Above a 20% discount the average line is loss-making.
- **West is the largest region at a 14.9% margin; Central is the weakest at 7.9%**, so the same catalogue is being sold at very different profitability by geography.
- **Consumer is the largest segment at 51% of sales** with a $449 average order, which makes retention there worth more than small-account acquisition.
- **Standard Class carries 59% of sales**, so delivery cost and speed are managed through one mode.

## Recommendations

1. Cap discretionary discounts at 20% and require approval above it; the margin curve turns negative immediately past that point.
2. Reprice or de-list Tables, Bookcases and Supplies, or move them to a fulfilment model that does not carry the current cost.
3. Build inventory and staffing plans around the September to December peak instead of a flat monthly plan.
4. Investigate Central region pricing and discount practice: the margin gap against West is a management issue, not a product issue.
5. Protect the Consumer segment with retention offers, since it carries half of revenue at a higher order value.

## Files

```
superstore_sales_analysis.ipynb   Full analysis with executed outputs and charts
```

The dataset is not committed here. The notebook downloads it from the source link above on first run (about 2.3 MB).

## How to run

```bash
pip install pandas numpy matplotlib
jupyter notebook superstore_sales_analysis.ipynb
```
