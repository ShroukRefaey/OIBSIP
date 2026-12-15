# Data Cleaning - Google Play Store Apps

**Oasis Infobyte SIP - Data Analytics track - Level 1, Task 3: Cleaning Data**

A raw web scrape of 10,841 Google Play Store app listings, cleaned into an analysis-ready table, with every decision documented in the notebook.

## What is in this folder

```
DataAnalytics-L1-CleaningData/
├── Data_Cleaning_Google_Play_Store.ipynb   the project notebook, already executed with all outputs
├── data/googleplaystore.csv                the raw dataset, bundled so no download is needed
├── outputs/googleplaystore_cleaned.csv     the cleaned dataset, written by the notebook
├── screenshots/                            put your screenshots of the running notebook here
├── README.md
└── VIDEO_SCRIPT.md                         what to click and what to say in the demo video
```

## Dataset

The public **Google Play Store Apps** dataset (originally published on Kaggle, mirrored on GitHub). 10,841 rows and 13 columns of scraped app listings. It is genuinely messy: missing values, duplicate rows, numbers stored as text, mixed units and one corrupted record.

## How to run it

```
pip install pandas numpy matplotlib seaborn
jupyter notebook Data_Cleaning_Google_Play_Store.ipynb
```

Then Kernel > Restart & Run All. The notebook runs end to end in a few seconds and writes `outputs/googleplaystore_cleaned.csv`.

## What the notebook does

1. Data quality report: missing values per column, duplicates, dtype audit, out-of-range values
2. Duplicate removal with a before and after count
3. Standardising inconsistent values: the corrupted shifted row, invalid `Type` values, whitespace, multi-value `Genres`
4. Parsing text columns into real numbers and dates: `Reviews`, `Installs`, `Price`, `Size`, `Last Updated`
5. A missing-data strategy per column, with the reason for each choice
6. Outlier detection with IQR and Z-score, and a documented decision to keep and flag them
7. Before vs after summary table
8. Saving the cleaned dataset

## Key results

| | |
|---|---|
| Rows before / after | 10,841 to 10,356 (95.5% kept) |
| Exact duplicate rows removed | 483 |
| Corrupted shifted record removed | 1 |
| Invalid `Type` values removed | 2 |
| Text columns parsed into numbers or dates | 5 |
| Missing ratings kept and flagged (not invented) | 1,464 |
| Rows flagged as having no fixed size | 1,525 |

The cleaned file has no duplicate rows, no impossible ratings, no invalid categories and no numbers left as text.
