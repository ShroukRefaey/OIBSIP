# Demo video script - EDA on Retail Sales (Level 1, Task 1)

Target length: 2 to 3 minutes. Record your screen with the notebook running.

## Before you record

1. Open the folder in Jupyter Notebook (or upload it to Google Colab).
2. Open `EDA_Retail_Sales.ipynb`.
3. Kernel > Restart & Run All. Wait for every chart to appear.
4. Have your title card ready as an image: **Shrouk Gamal Refaey - Data Analytics - Task 1: EDA on Retail Sales Data**.

## Shot list

**0:00-0:02 - Title card**
Full name, track, task title. Say it while it shows: "Shrouk Gamal Refaey, Data Analytics, Task 1, EDA on Retail Sales Data."

**0:02-0:20 - The dataset**
Scroll to the top. Point at the printed shape and the first rows.
Say: "This is the Superstore retail dataset: 8,399 order lines from 2009 to 2012, with sales, profit, discount, customer segment, region and product category."

**0:20-0:40 - Structure and data quality**
Scroll to section 1. Point at the dtype table and the missing-values line.
Say: "Only one column has missing values and it is not used in the analysis. The two date columns arrive as text, so I parse them into real dates first."

**0:40-1:05 - Sales over time**
Scroll to the monthly line chart, then the yearly bar chart.
Say: "Monthly sales are noisy, so I aggregate to years. This is the first real finding: revenue falls every year from 2009 to 2011, about 18 percent, and 2012 only partly recovers. The business is shrinking, not growing."

**1:05-1:25 - Quarterly seasonality**
Scroll to the quarterly chart.
Say: "Seasonality exists but it is mild. The fourth quarter is the strongest, but the gap to the weakest quarter is only about four points of annual revenue."

**1:25-1:45 - Customers and regions**
Scroll to the segment and region charts.
Say: "Corporate is the largest segment by revenue at about 37 percent, while Consumer places the biggest average order. Sales are spread over nine provinces, so no single region dominates."

**1:45-2:10 - Products and the profit surprise**
Scroll to the category table and then the sub-category profit chart.
Say: "This is the most important chart in the analysis. Furniture is 34.7 percent of sales but only 7.7 percent of profit. Tables lose about 99 thousand and Bookcases lose 34 thousand. Everything else is profitable."

**2:10-2:30 - The discount check and recommendations**
Scroll to section 7 and 8.
Say: "I also checked the obvious suspect, discounting. The maximum discount in this data is 25 percent, only five lines go above 10 percent, and discount barely correlates with profit. So the problem is product mix, not discounting. The recommendations follow from that: fix furniture pricing, put shipping cost into the price, and grow the high-margin categories."

**2:30-2:40 - Close**
Say: "That was Task 1, EDA on Retail Sales, for the Oasis Infobyte Data Analytics internship. Thank you."

## Do not

- Do not show only screenshots of results. The code must be seen running.
- Do not skip the title card. It is a hard requirement.
