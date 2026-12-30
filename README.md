# IKEA Gifting: Customer Analytics and RFM Segmentation

*An end to end data analytics project using SQL, Python, and Power BI*

**CHITRANG** | `angrypicnic99@gmail.com`

---

## Disclaimer

**IKEA Gifting** is a fictional company name I created for this educational portfolio project. It is not affiliated with, endorsed by, or representative of the real IKEA corporation in any way. All financial figures, customer counts, and business metrics in this project come from a public, anonymized transactional dataset and do not reflect any real company's actual performance. I used the IKEA visual branding in the dashboard for design and storytelling only.

---

## Project Overview

I built this project as a simulated analytics engagement for a fictional UK based gifting and home decor ecommerce brand, **IKEA Gifting**. I wanted to take raw, messy transactional data all the way through to a decision ready business intelligence dashboard, using the same workflow I would follow inside a real company: define the business problem first, clean and validate the data in SQL, build the analytical logic in Python, and deliver the insight through an interactive Power BI report.

---

## Dashboard Screenshots

**Home**

![IKEA Customer Analytics home page](images/dashboard-home.png)

**Business Overview**

![Business Overview dashboard](images/dashboard-overview.png)

**RFM Analysis**

![RFM Analysis dashboard](images/dashboard-rfm.png)

---

## My Thinking Process

Most portfolio projects start with a dataset and work backward to a question. I reversed that. I started by writing a **Business Requirements Document** before touching any data, forcing myself to define exactly what business decision this analysis needed to support. Every technical step after that traces back to one of the questions in that document.

I also deliberately chose a dataset that's less commonly used in public portfolios (Online Retail II instead of the more saturated Olist dataset), and I chose to genuinely clean the data rather than use a pre cleaned version. That meant this project includes real data quality problems: mixed date formats, invalid row types, duplicate transactions, and missing customer identifiers. Solving these is a large part of what this project actually demonstrates.

---

## Business Problem

The business wants to identify its most valuable customers and reduce churn among customers who are at risk of leaving. Leadership currently has no structured view of customer value, so retention efforts are reactive instead of targeted.

## Business Questions I Answered

- Who are our most valuable customers, and how much revenue do they actually contribute?
- Which customers have gone quiet and are at risk of churning?
- How does customer value and retention trend across time, by month, quarter, and year?
- How does customer value and churn differ across geographic markets?
- What specific, concrete actions should the business take for each customer segment?

## Key Findings

- **Champions** represent roughly 22% of the customer base but generate close to **68% of total revenue**. That is a clear 80/20 concentration.
- Overall churn sits at **50.86%** using a 90 day inactivity threshold. Retention is a significant business risk, not a side issue.
- Average customer value varies sharply by segment, from a few hundred for Lost customers to several thousand for Champions.
- Revenue shows clear seasonal spikes in Q4, which fits a gifting focused product category.

---

## Data Source

I used **Online Retail II** from the UCI Machine Learning Repository, donated by Daqing Chen. It is a real, anonymized transactional dataset from a UK based, non store online retailer selling all occasion gift ware, covering December 2009 to December 2011. The extract has 1,067,371 raw transaction rows across two sheets and is licensed under Creative Commons Attribution 4.0 International.

## Tools and Tech Stack

| Tool | How I used it |
|---|---|
| SQL Server / SSMS | Data import, cleaning, deduplication, and exploratory querying on the full 1M+ row dataset |
| Python (pandas) | RFM calculation, customer scoring, segmentation logic, and churn flagging |
| Jupyter Notebook | Interactive development environment for the Python analysis |
| Power BI Desktop | Three page interactive dashboard: executive summary and RFM deep dive |
| DAX | Measures for customer counts, revenue totals, and average customer value |

## Core Concepts I Applied

- **RFM Analysis**: I scored customers on Recency, Frequency, and Monetary value so customer worth could be compared on the same scale
- **Customer Segmentation**: I translated raw RFM scores into business meaningful groups (Champions, Loyal, At Risk, New, Needs Attention, Lost)
- **Churn Definition and Flagging**: I applied a fixed inactivity threshold to identify customers at risk of lapsing
- **Data Quality Handling**: I resolved mixed date formats, invalid type conversions, and duplicate rows in SQL
- **Dimensional Modeling for BI**: I structured a single unified table so multiple report pages could share one clean source
- **Interactive BI Design**: I used slicers, bookmark based toggles, and a multi page navigation structure inside Power BI

---

## Project Workflow

**Step 1: Business Requirements Document.** I defined scope, business questions, key definitions, and success criteria before any data work began.

**Step 2: SQL, Data Cleaning and Exploration.** I imported both raw sheets into SQL Server, corrected data types, resolved a mixed date format issue affecting over half the dataset, removed 32,907 exact duplicate rows, and validated row counts at every step against the published UCI total.

**Step 3: Python, RFM Segmentation.** I loaded the cleaned data into pandas, calculated Recency, Frequency, and Monetary value per customer, scored each customer on a 1 to 5 scale per dimension, and assigned each of the 5,881 customers to one of six segments. I also added a 90 day churn flag.

**Step 4: Power BI, Dashboard Build.** I merged the segmentation results back onto transaction level data to create a single analysis ready table, then built a three page report.

---

## Dashboard Structure

**Page 1: Home.** I put the project title, navigation to the two report pages, and a glossary defining Recency, Frequency, Monetary, and Churned %.

**Page 2: Business Overview.** I used total customers, total revenue, churn %, and average customer value as headline KPIs, with a revenue/customer toggle, segment breakdowns, and month/quarter/year trend views. The page can be filtered by month, quarter, year, country, segment, and churn status.

**Page 3: RFM Analysis.** I built a segment performance summary table showing customer count, revenue, and average R/F/M score per segment, average customer value by segment, and churn % trended over time.

---

## Sample SQL: Handling Mixed Date Formats

![SQL screenshot: handling mixed date formats](images/sql-date-cleanup.png)

```sql
SELECT
    Invoice, StockCode, Description, Quantity,
    COALESCE(
        TRY_CONVERT(datetime2, InvoiceDate, 120),
        TRY_CONVERT(datetime2, InvoiceDate, 105)
    ) AS InvoiceDate,
    TRY_CONVERT(decimal(10,2), Price) AS Price,
    Customer_ID, Country
INTO dbo.RetailCombined
FROM dbo.[Year 2009-2010];
```

## Sample Python: RFM Scoring

![Python screenshot: RFM scoring](images/python-rfm-scoring.png)

```python
rfm['R_Score'] = pd.qcut(rfm['Recency'], 5, labels=[5, 4, 3, 2, 1]).astype(int)
rfm['F_Score'] = pd.qcut(rfm['Frequency'].rank(method='first'), 5, labels=[1, 2, 3, 4, 5]).astype(int)
rfm['M_Score'] = pd.qcut(rfm['Monetary'], 5, labels=[1, 2, 3, 4, 5]).astype(int)
```

---

## How to Reproduce This Project

1. Download the Online Retail II dataset from the UCI Machine Learning Repository
2. Run the SQL scripts in `01_sql` in order to recreate the cleaned `RetailCleaned` table
3. Export `RetailCleaned` to CSV and run the notebook in `02_python` to generate the segmented dataset
4. Open the Power BI file in `03_powerbi` and point it to the exported Excel file to refresh

---

## Connect

**CHITRANG** · `angrypicnic99@gmail.com`  
GitHub: [github.com/CHITRANGrai/ikea-gifting-rfm-analytics](https://github.com/CHITRANGrai/ikea-gifting-rfm-analytics)

---

## Project file and interview presentation

I wrote a full project file and built an interview presentation so a recruiter can follow the work from the first business question to the final dashboard.

**Project explanation**

- [PROJECT.md](PROJECT.md): my complete project write-up covering the business problem, data cleaning, RFM logic, dashboards, findings, and recommended actions

**Interview presentation**

- [Gamma deck (live)](https://gamma.app/docs/IKEA-Gifting-sm83x7a40xfyrvy): my 24-slide recruiter walkthrough with dashboard screenshots, SQL and Python code, charts, findings, and recommended actions
- [PowerPoint deck](presentation/IKEA-Gifting-Customer-Analytics-RFM.pptx): my 24-slide interview presentation
- [PDF export](presentation/IKEA-Gifting-Customer-Analytics-RFM.pdf): the same PowerPoint deck as a PDF
