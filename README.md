# Online Retail — EDA & Power BI Dashboard

In this project, I analyzed a real-world online retail dataset from the UCI Machine Learning Repository (541,909 transactions between December 2010 and December 2011). I cleaned and explored the data in Python first, then built a 4-page interactive dashboard in Power BI to make the findings easy to explore.

## What I Used
- Python (Pandas, NumPy, Matplotlib, Seaborn)
- Power BI Desktop (Power Query, DAX)
- Dataset: [UCI Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail)

## How I Cleaned the Data
- Started with **541,909 rows** and removed **5,268 duplicate rows**.
- Separated **9,251 cancelled transaction rows** (invoices starting with `C`) so they wouldn't distort sales totals.
- Removed rows with zero or negative quantities and prices (this also cleared out all 1,454 blank product descriptions).
- Left the **132,186 rows missing a `CustomerID`** (about 25%) in the main sales table so revenue stays accurate, and excluded them only when analyzing customers and RFM.
- Ended up with **524,878 clean rows** covering **£10.64M in revenue**, **19,960 orders**, **3,922 products**, **4,338 registered customers**, and **38 countries**.

## Main Takeaways
- **The UK makes up most of the business:** £9.00M (84.6%) comes from the United Kingdom. Outside the UK, the top markets are Netherlands (£285K), EIRE (£283K), Germany (£229K), France (£210K), and Australia (£138K).
- **Big Q4 jump:** Sales climb sharply from September (£1.06M) and October (£1.15M) to a peak in November 2011 (£1.50M).
- **Weekday wholesale pattern:** There are zero orders on Saturdays, and most orders come in during weekday daytime hours.
- **80/20 rule shows up clearly:** Around 20.5% of products bring in about 80% of total revenue.

## Power BI Dashboard (4 Pages)
1. **Overview** – Headline KPIs, monthly revenue trend, day/hour sales heatmap, top 8 products, and UK vs international split.
2. **Product** – Product KPIs, units sold vs price scatter plot, revenue by item type (products vs fees), and a top products performance table.
3. **Customer** – Repeat customer rate, RFM segments, repeat vs one-time buyer split, and a monthly cohort retention heatmap.
4. **Geography** – International view (UK filtered out), revenue map, top international countries, and average order value comparison.


## Files in This Repo
- `EDA.ipynb` – Python cleaning, analysis, and charts
- `Online_Retail_Cleaned.csv` – Cleaned dataset loaded into Power BI
- `project(EDA).pbix` – Power BI dashboard file
## Dashboard Image

### Executive Overview
![Executive.jpeg](Executive.jpeg)
### Product
![Product.jpeg](Product.jpeg)
### Customer
![Customer.jpeg](Customer.jpeg)
### Geography
![Geography.jpeg](Geography.jpeg)
