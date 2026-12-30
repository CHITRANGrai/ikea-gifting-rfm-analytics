# IKEA Gifting: Customer Analytics and RFM Segmentation

**Author:** CHITRANG  
**Email:** angrypicnic99@gmail.com  
**Repository:** https://github.com/CHITRANGrai/ikea-gifting-rfm-analytics

This file explains the full project: the business problem, the data, the cleaning and scoring logic, the Power BI dashboards, the findings, and the recommended actions. It is written so a recruiter or interviewer can follow the work from the first business question to the final dashboard.

---

## 1. What this project is

This is an end-to-end customer analytics project for a fictional UK gifting and home-decor ecommerce brand called **IKEA Gifting**. The work starts with a business requirements document, then cleans more than one million messy transaction rows, scores every identified customer with RFM, flags churn, and delivers a three-page Power BI dashboard.

IKEA Gifting is a fictional company created for this portfolio project. It is not affiliated with the real IKEA corporation. The figures below come from a public anonymized dataset, not from any real company's accounts. The dashboard uses a blue-and-yellow retail theme for storytelling only.

**Tools:** SQL Server, Python (pandas), Jupyter, Power BI, DAX  
**Dataset:** Online Retail II, UCI Machine Learning Repository  
**Customers scored:** 5,881  
**Headline results:** $17.4M revenue, 50.86% churn, Champions = 22% of customers and 68% of revenue

---

## 2. Why I started with the business problem

Most portfolio projects start with a CSV and invent questions afterwards. I reversed that. I wrote a Business Requirements Document first, then made every technical step answer one of those questions.

Leadership had no structured view of customer value. Retention work was reactive. The analysis had to show:

1. Who the most valuable customers are, and how much revenue they contribute
2. Which customers have gone quiet and are at risk of churning
3. How customer value and retention change by month, quarter, and year
4. How value and churn differ across markets
5. What action the business should take for each segment

**In scope:** SQL cleaning, Python RFM scoring, a 90-day churn flag, and a three-page Power BI report.  
**Out of scope:** predictive churn models, product recommendations, real-time scoring, and campaign execution.

**Stakeholders:** Marketing, CRM and Retention, and Business Leadership.

**Success criteria:** segment sizes and revenue contribution are obvious, churn is defined in a way the business can defend, and every finding can be traced back to the source data.

---

## 3. The data

**Source:** Online Retail II, donated by Daqing Chen, UCI Machine Learning Repository, CC BY 4.0.

| Item | Detail |
|---|---|
| Business type | UK non-store online retailer selling giftware |
| Period | December 2009 to December 2011 |
| Raw rows | 1,067,371 across two sheets |
| Sheet 1 | 541,910 rows |
| Sheet 2 | 525,461 rows |
| Fields | Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country |

This dataset is less common in public portfolios than Olist, and it is genuinely messy. That is useful: the project has to solve real data-quality problems, not just plot a clean file.

Typical issues:

- Mixed invoice date formats
- Invalid type conversions
- Exact duplicate rows
- Missing customer identifiers
- Returns and cancelled invoices mixed into the same extract

---

## 4. Workflow

```text
BRD  ->  SQL cleaning  ->  Python RFM + churn  ->  Power BI dashboard  ->  segment actions
```

### Step 1. Business requirements

I defined the questions, the 90-day churn rule, the six segments, and the dashboard pages before opening the data.

### Step 2. SQL cleaning

Both raw sheets were imported into SQL Server. Dates were converted with `TRY_CONVERT` so mixed formats did not break the load. Exact duplicates were removed: **32,907** rows. Row counts were checked against the published UCI total at each step.

Sample date-handling logic:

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

### Step 3. Python RFM and churn

The cleaned table was loaded into pandas. For each customer I calculated:

- **Recency:** days since the last purchase
- **Frequency:** number of distinct invoices
- **Monetary:** total revenue

Each measure was scored from 1 to 5 with `pd.qcut`. Recency is reversed so a recent buyer scores 5. Frequency uses a ranked qcut so tied purchase counts still split cleanly.

```python
rfm['R_Score'] = pd.qcut(rfm['Recency'], 5, labels=[5, 4, 3, 2, 1]).astype(int)
rfm['F_Score'] = pd.qcut(rfm['Frequency'].rank(method='first'), 5, labels=[1, 2, 3, 4, 5]).astype(int)
rfm['M_Score'] = pd.qcut(rfm['Monetary'], 5, labels=[1, 2, 3, 4, 5]).astype(int)
```

Each of the **5,881** customers was assigned to one of six segments. A customer with no purchase in the trailing **90 days** was flagged as churned.

### Step 4. Power BI

Segmentation results were merged back to transaction-level data so the report could use one analysis table. The dashboard has three pages, slicers, and a revenue/customer toggle.

---

## 5. RFM segments

| Segment | Meaning | Customers | Revenue | Avg customer value | Avg R / F / M |
|---|---|---:|---:|---:|---|
| Champions | Recent, frequent, high spend | 1,291 | $11,836,648 | 9,169 | 4.71 / 4.88 / 4.84 |
| Loyal | Consistent buyers with solid value | 1,416 | $2,701,267 | 1,908 | 3.48 / 4.00 / 3.90 |
| At Risk | Previously valuable, recency has dropped | 821 | $1,586,359 | 1,932 | 1.72 / 3.92 / 3.85 |
| Lost | Little recent or repeat activity | 1,524 | $653,885 | 429 | 1.45 / 1.56 / 2.10 |
| New | Recent first-time or early buyers | 442 | $392,022 | 887 | 4.42 / 1.78 / 2.47 |
| Needs Attention | Moderate recency, low frequency | 387 | $204,624 | 529 | 3.00 / 1.59 / 2.56 |

Definitions used in the BRD:

- **Champions:** high recency, frequency, and monetary value
- **Loyal:** consistent purchase history with moderate to high value
- **At Risk:** previously valuable customers whose recency has dropped
- **New:** recent first-time customers not yet established as repeat buyers
- **Needs Attention:** moderate recency but low purchase frequency
- **Lost:** no meaningful activity for an extended period

---

## 6. Dashboard

### Page 1 — Home

Navigation page with the project title, links to the two analysis pages, and a glossary for Churned %, Recency, Frequency, Monetary, and Customer Value.

![Home dashboard](images/dashboard-home.png)

### Page 2 — Business Overview

Headline KPIs: **5,881** customers, **$17.4M** revenue, **50.86%** churn, **2,954** average customer value. Charts cover revenue by segment, retention versus churned revenue, and revenue by month, quarter, and year. Slicers: month, quarter, year, country, segment, churn status.

![Business Overview dashboard](images/dashboard-overview.png)

### Page 3 — RFM Analysis

Segment performance table, average customer value by segment, and churn % by month, quarter, and year.

![RFM Analysis dashboard](images/dashboard-rfm.png)

---

## 7. Key findings

1. **Champions dominate revenue.** 1,291 Champions are about 22% of customers and generate $11.8M, close to 68% of total revenue. This is a clear concentration, not a mild skew.
2. **Churn is a core business risk.** 50.86% of customers meet the 90-day inactivity rule. Retention cannot be treated as a side campaign.
3. **Customer value is uneven.** Champions average 9,169. Lost customers average 429. A single retention offer for every customer would waste spend.
4. **At Risk customers are still valuable.** 821 At Risk customers average 1,932, close to Loyal customers at 1,908. They used to buy often; they have simply gone quiet.
5. **Lost is the largest segment.** 1,524 customers, but only $0.7M revenue. Win-back should be cheap and selective.
6. **Seasonality is real.** Quarterly revenue rises from $3.4M in Q1 to $6.2M in Q4. Year revenue is $0.7M in 2009 (partial year), $8.4M in 2010, and $8.3M in 2011.
7. **Churn moves through the year.** Quarterly churn is 48.02% in Q1, 34.14% in Q2, 37.97% in Q3, and 45.51% in Q4. Yearly churn is 40.21% in 2009, 31.52% in 2010, and 56.30% in 2011.

![KPI cards](images/charts/kpi-cards.png)

![Champions share](images/charts/champions-share.png)

![Revenue by segment](images/charts/revenue-by-segment.png)

![Average customer value by segment](images/charts/avg-value-by-segment.png)

---

## 8. Recommended actions

| Segment | What the numbers say | Action |
|---|---|---|
| Champions | Highest value, highest scores | Protect them: early access, service recovery, wholesale account care |
| Loyal | Large, consistent, second in revenue | Grow basket and frequency with bundles and replenishment reminders |
| At Risk | High past value, weak recency | Priority win-back: personal outreach before they become Lost |
| New | Recent, low frequency | Onboarding sequence to earn a second purchase |
| Needs Attention | Still buying, but rarely | Light-touch offers and product education |
| Lost | Largest group, lowest value | Low-cost reactivation only; do not spend Champions-level budget here |

The commercial point for an interviewer: **spend follows value and risk, not headcount.** Lost customers are numerous. Champions and At Risk customers are where revenue actually sits.

---

## 9. Skills this project demonstrates

- Writing a BRD before touching data
- Cleaning a million-row retail extract in SQL
- Handling mixed date formats with `TRY_CONVERT` and `COALESCE`
- Deduplicating with a documented row-count check
- Building RFM scores and business segments in pandas
- Defining churn with a fixed, explainable threshold
- Designing a three-page Power BI report with slicers, KPIs, and a glossary
- Turning segment metrics into actions a marketing or CRM team can use

---

## 10. Repository contents

| File | Role |
|---|---|
| `README.md` | Project overview and dashboard screenshots |
| `PROJECT.md` | Full written explanation |
| `IKEA Gifting BRD.docx` | Business requirements |
| `IKEA Gifting Dataset.zip` | Source extract |
| `Ikea Dashboard as PDF.pdf` | Exported Power BI pages |
| `IKEA Project Theme.json` | Power BI theme |
| `images/` | Dashboard, code, chart, and story visuals |
| `presentation/` | Interview deck (PowerPoint and PDF) |
| Gamma | Live interview presentation: https://gamma.app/docs/IKEA-Gifting-sm83x7a40xfyrvy |

The README still describes the original SQL / Python / Power BI folder layout used to reproduce the analysis. The GitHub repository currently stores the brief, dataset, dashboard export, screenshots, this project file, and the presentation.

---

## 11. How to talk through this in an interview

1. Start with the business problem: no structured view of customer value, reactive retention.
2. Show the messy data: 1,067,371 rows, mixed dates, duplicates, missing customer IDs.
3. Explain RFM in one sentence: recency, frequency, and spend, scored 1 to 5.
4. Open the Business Overview page and land on Champions: 22% of customers, 68% of revenue.
5. Open the RFM page and point at At Risk: still valuable, already going quiet.
6. Close with the action table: protect Champions, win back At Risk, nurture New, spend carefully on Lost.
7. Be ready for the follow-up: why 90 days, why six segments, why not a predictive model. The BRD kept the first version interpretable for marketing and CRM.

---

## 12. Disclaimer

IKEA Gifting is fictional. The analysis uses Online Retail II, a public UCI dataset. Dashboard branding is for portfolio storytelling only and does not represent IKEA.
