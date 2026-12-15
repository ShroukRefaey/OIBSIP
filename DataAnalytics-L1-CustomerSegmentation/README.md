# Customer Segmentation Analysis

**Oasis Infobyte SIP - Data Analytics track - Level 1, Task 2: Customer Segmentation Analysis**

RFM analysis and K-Means clustering on 541,909 transactions from a UK online retailer, ending in four named customer segments and a marketing action for each.

## What is in this folder

```
DataAnalytics-L1-CustomerSegmentation/
├── Customer_Segmentation_RFM.ipynb   the project notebook, already executed with all outputs
├── data/online_retail.csv.gz         the dataset, compressed so the repository stays small
├── screenshots/                      put your screenshots of the running notebook here
├── README.md
└── VIDEO_SCRIPT.md                   what to click and what to say in the demo video
```

## Dataset

The **UCI Online Retail** dataset (UCI Machine Learning Repository, dataset 352): 541,909 transaction lines from a UK-based online gift retailer, 01/12/2010 to 09/12/2011. It is stored as `online_retail.csv.gz`; pandas reads it directly with `pd.read_csv(..., parse_dates=['InvoiceDate'])`, so no unzip step is needed and no Kaggle login is required.

## How to run it

```
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook Customer_Segmentation_RFM.ipynb
```

Then Kernel > Restart & Run All. It runs in under a minute.

## What the notebook does

1. Loads and inspects the raw transactions
2. Removes cancelled invoices, negative quantities, zero prices and rows with no customer ID, reporting the count removed at each step
3. Computes purchase value, purchase frequency and historical customer lifetime value
4. Builds the RFM features (Recency, Frequency, Monetary), log-transforms the skewed ones and standardises them
5. Chooses k with the elbow method, fits K-Means with k = 4, and reports the silhouette score
6. Plots two feature combinations: Recency vs Monetary and Frequency vs Monetary
7. Profiles each cluster on the original scale and charts the customers per cluster
8. Names each segment by rule from its own statistics and gives a marketing action for it

## Key results

| Segment | Customers | Share of revenue |
|---|---|---|
| Champions | 558 | 62.7% |
| Loyal customers | 1,447 | 27.1% |
| Cooling low-value customers | 1,392 | 6.1% |
| Hibernating | 941 | 4.1% |

Silhouette score for k = 4: 0.380.

The headline finding: the smallest segment by headcount carries the majority of revenue. Marketing spend should follow revenue share, not customer count.
