# Demo video script - Data Cleaning (Level 1, Task 3)

Target length: 2 to 3 minutes. Record your screen, not a slideshow. The notebook has to be seen running.

## Before you record

1. Open the folder in Jupyter Notebook (or upload the folder to Google Colab).
2. Open `Data_Cleaning_Google_Play_Store.ipynb`.
3. Menu: Kernel > Restart & Run All. Wait until every cell has run and the plots appear. Leave it at the top of the page.
4. Have your title card ready as an image: **Shrouk Gamal Refaey - Data Analytics - Task 3: Cleaning Data**.

## Shot list

**0:00-0:02 - Title card**
Full name, track, task title. Exactly as required by Oasis Infobyte. Two seconds, no narration needed, but say it anyway: "Shrouk Gamal Refaey, Data Analytics track, Task 3, Cleaning Data."

**0:02-0:20 - The dataset**
Scroll to the top of the notebook. Click the first code cell, then hold on the printed shape.
Say: "This is the Google Play Store apps dataset, 10,841 rows and 13 columns. It is a raw scrape, so it has missing values, duplicates and numbers stored as text."

**0:20-0:45 - The data quality report**
Scroll to the section 1 cells. Point at the missing-values table and at the duplicate count.
Say: "The audit finds 1,474 missing ratings, 483 exact duplicate rows, four columns that are numbers stored as text, and one row where the whole record is shifted one column to the left."

**0:45-1:10 - Cleaning**
Scroll through sections 2 and 3. Stop on the printout that says how many duplicates and how many corrupted rows were removed.
Say: "I remove the duplicates, drop the single corrupted row, drop the two rows with an invalid Type, and reduce Genres to one primary genre."

**1:10-1:35 - Parsing the text columns**
Scroll to section 4. Point at the dtype printout showing Reviews and Installs as integers and Last Updated as a datetime.
Say: "Installs came in as strings like 10,000+, Price as 4.99 with a dollar sign, Size as 19M or Varies with device. All of them are parsed into real numbers, and Size is converted to megabytes."

**1:35-1:55 - Missing values and outliers**
Scroll to section 5 and section 6. Stop on the boxplots.
Say: "I do not fill missing ratings or missing sizes, because that would invent data. I keep them missing and add a flag column. Outliers are kept too, because a top app with 50 million installs is a real app, not an error. I flag them and use a log scale for the chart."

**1:55-2:15 - Before and after, and the saved file**
Scroll to section 7 and 8. Point at the before/after table, then at the saved-file line.
Say: "This table shows the before and after. The cleaned data is saved as a CSV, ready for analysis."

**2:15-2:30 - Close**
Say: "That was Task 3, Cleaning Data, for the Oasis Infobyte Data Analytics internship. Thank you for watching."

## Do not

- Do not show only screenshots of results. The code must be seen running.
- Do not record audio of a script being read word for word. Follow the beats above and speak naturally.
- Do not skip the title card. It is a hard requirement.
