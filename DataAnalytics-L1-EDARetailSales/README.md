# EDA on Retail Sales Data

**Oasis Infobyte SIP - Data Analytics track - Level 1, Task 1: EDA on Retail Sales Data**

Exploratory analysis of 8,399 order lines from a retail superstore (2009-2012): sales over time, customer segments and regions, product and category performance, correlations, and where the business actually loses money.

## What is in this folder

```
DataAnalytics-L1-EDARetailSales/
├── EDA_Retail_Sales.ipynb          the project notebook, already executed with all outputs
├── data/superstore_sales.csv       the dataset, bundled so no download is needed
├── screenshots/                    put your screenshots of the running notebook here
├── README.md
└── VIDEO_SCRIPT.md                 what to click and what to say in the demo video
```

## Dataset

The public **Sample Superstore** dataset, a widely used retail teaching dataset. 8,399 order lines, 21 columns: order and ship dates, order priority, customer segment, province and region, product category and sub-category, sales, quantity, discount, profit, unit price, shipping cost.

## How to run it

```
pip install pandas numpy matplotlib seaborn
jupyter notebook EDA_Retail_Sales.ipynb
```

Then Kernel > Restart & Run All. It runs end to end in a few seconds.

## What the notebook covers

1. Shape, dtypes, missing values, duplicates, date parsing
2. Descriptive statistics
3. Monthly sales trend, yearly totals, quarterly sales
4. Customer segments and regions (the only demographic cuts this dataset has)
5. Top 10 products, revenue by category and sub-category
6. Correlation heatmap
7. A section on where the business loses money, including a check on whether discounting is the cause
8. Conclusion with five actionable recommendations

## Key findings

- Revenue **falls** from 2009 to 2011 (about -18%) and only partly recovers in 2012.
- Seasonality is mild: Q4 is the strongest quarter but only about 4 points of annual revenue ahead of the weakest.
- **Furniture is 34.7% of sales but only 7.7% of profit**, at a margin of about 2%. Technology and Office Supplies earn 14-15%.
- Two sub-categories carry almost all the losses: **Tables** (-99k on 1.9M of sales) and **Bookcases** (-34k).
- Discounting is *not* the explanation here: the maximum discount is 25%, only five order lines go above 10%, and the correlation of discount with profit is about -0.04.
- Furniture costs about four times more per order line to ship than the other categories (31 against 8-9).
