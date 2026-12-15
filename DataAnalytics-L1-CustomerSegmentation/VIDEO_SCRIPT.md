# Demo video script - Customer Segmentation (Level 1, Task 2)

Target length: 2 to 3 minutes. Record your screen with the notebook running.

## Before you record

1. Open the folder in Jupyter Notebook (or upload it to Google Colab).
2. Open `Customer_Segmentation_RFM.ipynb`.
3. Kernel > Restart & Run All. The K-Means loop takes a few seconds; wait for the elbow chart and both scatter plots.
4. Have your title card ready as an image: **Shrouk Gamal Refaey - Data Analytics - Task 2: Customer Segmentation Analysis**.

## Shot list

**0:00-0:02 - Title card**
Full name, track, task title. Say it while it shows: "Shrouk Gamal Refaey, Data Analytics, Task 2, Customer Segmentation Analysis."

**0:02-0:20 - The dataset**
Scroll to the top. Point at the shape and the first rows.
Say: "This is the UCI Online Retail dataset: 541,909 transaction lines from a UK online gift shop between December 2010 and December 2011."

**0:20-0:45 - Cleaning**
Scroll to section 1 and the cleaning printout.
Say: "Before any customer analysis I remove cancelled invoices, negative quantities from returns, zero prices, and the 135 thousand rows with no customer ID, because a customer cannot be segmented without an identifier. I print how many rows each step removes."

**0:45-1:05 - Purchase value and RFM**
Scroll to section 2 and 3. Point at the average purchase value and the RFM summary.
Say: "For each customer I compute recency, frequency and monetary value. The mean is far above the median, which means a small group of very large buyers pulls the average up, so I log-transform frequency and monetary before scaling."

**1:05-1:25 - Choosing k**
Scroll to the elbow chart.
Say: "K-Means needs k in advance, so I fit it for every k from 2 to 10 and plot the inertia. The curve flattens after four clusters, and four also maps cleanly onto recognisable customer types."

**1:25-1:45 - The clusters**
Scroll to the scatter plots.
Say: "These are the clusters in two feature combinations. On the left, the high-value customers sit close to zero recency, meaning they bought recently. On the right, frequency and monetary value rise together on a log scale, which tells us that frequency is the better early warning signal than one big order."

**1:45-2:10 - The segments**
Scroll to the profile table, the bar chart and the segment printout.
Say: "Here is what each cluster looks like on the original scale. The smallest segment, 558 customers, carries 62.7 percent of revenue. The largest, about 1,450 customers, carries 27 percent. The two low-value segments together are most of the customer count and a small slice of revenue."

**2:10-2:30 - The recommendation**
Scroll to the action printout.
Say: "Each segment gets its own action. Reward the champions, win back the lapsed high spenders, grow the basket of the frequent small spenders, and spend as little as possible on the hibernating group. The conclusion is that marketing budget should follow revenue share, not customer count."

**2:30-2:40 - Close**
Say: "That was Task 2, Customer Segmentation Analysis, for the Oasis Infobyte Data Analytics internship. Thank you."

## Do not

- Do not show only screenshots of results. The code must be seen running.
- Do not skip the title card. It is a hard requirement.
