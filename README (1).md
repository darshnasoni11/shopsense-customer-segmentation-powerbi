# ShopSense: Retail Customer Segmentation Dashboard

**An interactive Power BI dashboard that segments 793 retail customers with RFM analysis in DAX, showing who drives revenue, who is slipping away, and where the business should act.**

![Dashboard preview](images/dashboard.png)

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-1B6B7A)
![Analysis](https://img.shields.io/badge/Analysis-RFM%20Segmentation-0F3D47)

---

## Table of contents
1. [Business problem](#business-problem)
2. [Dataset](#dataset)
3. [Approach](#approach)
4. [RFM segmentation](#rfm-segmentation)
5. [Data model](#data-model)
6. [Dashboard features](#dashboard-features)
7. [Key findings](#key-findings)
8. [Recommendations](#recommendations)
9. [Repository structure](#repository-structure)
10. [How to open the project](#how-to-open-the-project)
11. [Limitations](#limitations)
12. [Author](#author)

---

## Business problem
Treating every customer the same wastes marketing budget. This project answers four questions:

- Which customers generate the most revenue?
- Which customers are at risk of leaving?
- Which regions and product categories perform best, and which lose ground?
- Where should retention and discount decisions focus?

## Dataset
| Item | Detail |
|---|---|
| Source | Sample Superstore dataset (Kaggle) |
| Period | January 2014 to December 2017 |
| Size | 9,994 order lines, 21 columns |
| Scope | 5,009 orders, 793 customers, 4 regions, 3 categories |
| Revenue | $2,297,200.86 |
| Profit | $286,397 (12.47% margin) |

The dataset is a public sample dataset used for learning. It is not real company data.

## Approach
1. **Load and clean** the CSV in Power Query (set date columns to the US locale, check types).
2. **Build a Calendar table** for time analysis and mark it as the date table.
3. **Build a Customers table** (one row per customer) and calculate Recency, Frequency and Monetary columns in DAX.
4. **Score each customer** into an RFM segment with a rule-based `SWITCH`.
5. **Create DAX measures** for KPIs and month-over-month change.
6. **Design the report** with a custom teal theme, background, logo and four charts.

## RFM segmentation
Each customer is scored on three measures:

- **Recency:** days since the last order (reference date: 31 Dec 2017)
- **Frequency:** number of distinct orders
- **Monetary:** total sales

| Segment | Rule | Customers | Share of customers | Revenue | Share of revenue | Avg. spend |
|---|---|---|---|---|---|---|
| Champions | Recency <= 90 days and Frequency >= 7 | 244 | 30.8% | $923,352 | 40.2% | $3,784 |
| Loyal | Frequency >= 6 | 220 | 27.7% | $757,776 | 33.0% | $3,444 |
| Potential | Recency <= 90 days | 136 | 17.2% | $282,218 | 12.3% | $2,075 |
| At Risk | All other customers | 115 | 14.5% | $193,384 | 8.4% | $1,682 |
| Lost | Recency > 365 days | 78 | 9.8% | $140,470 | 6.1% | $1,801 |

Rules are evaluated top to bottom, so a customer lands in the first segment that matches. The thresholds are rule-based choices made for this dataset and can be tuned.

## Data model
Star-style model with one fact table and two dimension tables:

```
Calendar (Date)  1 ----- *  Superstore (Order Date)
Customers (Customer ID)  1 ----- *  Superstore (Customer ID)
```

- `Calendar`: generated with `CALENDAR`, with Year, Month and Month Num columns
- `Customers`: built with `SUMMARIZE`, holding Frequency, Monetary, Last Order, Recency Days and RFM Segment
- `Superstore`: the order lines, plus all report measures

All DAX is in [`docs/dax_measures.md`](docs/dax_measures.md).

## Dashboard features
- **Slicers:** Year, Month, Region (and RFM Segment on the filter-ready version)
- **KPI cards with month-over-month change:** Total Orders, Total Revenue, Profit Margin %, Total Customers
- **Charts:**
  - Revenue by Month (line)
  - Customer Segment Contribution (donut)
  - Revenue by Category (bar)
  - Top 5 Customers by Revenue (column)
- **Custom design:** teal theme (`theme/ShopSense_Theme.json`), custom canvas background and logo

## Key findings
- **A small group carries the business.** Champions are 31% of customers but 40% of revenue. With Loyal customers, they bring 73% of revenue.
- **Value differs sharply by segment.** A Champion spends about $3,784 on average, more than double an At Risk customer ($1,682).
- **Win-back opportunity.** At Risk and Lost customers total 193 people (24% of customers) and about $334K of revenue (14.5%).
- **West leads, South lags.** West earns $725K (31.6% of revenue) at a 14.9% margin. South earns $392K (17.1%) with the fewest orders (822).
- **Central has a margin problem.** Its margin is 7.9%, the lowest of any region, and it has the heaviest average discount (24%, against 11% in West).
- **Same revenue, very different profit.** Furniture ($742K) and Technology ($836K) sell in similar amounts, but Furniture earns a 2.5% margin against 17.4% for Technology. Tables lose about $17.7K.
- **Growth with seasonality.** Revenue grew 51% from 2014 ($484K) to 2017 ($733K), with 20% growth in 2017 alone. September, November and December are the peak months; Nov and Dec together are about 30% of annual revenue.

| Region | Revenue | Share | Margin |
|---|---|---|---|
| West | $725,458 | 31.6% | 14.9% |
| East | $678,781 | 29.5% | 13.5% |
| Central | $501,240 | 21.8% | 7.9% |
| South | $391,722 | 17.1% | 11.9% |

## Recommendations
These are suggestions drawn from the findings, not outputs of a predictive model.

1. **Protect Champions and Loyal customers** with early access and loyalty rewards, since they carry about 73% of revenue.
2. **Run a win-back campaign** for the 115 At Risk customers before they become Lost.
3. **Review the discount policy in Central**, where heavy discounting goes with the weakest margin.
4. **Rework Furniture pricing and the Tables range**, which drag down profit.
5. **Plan stock and campaigns around Sep, Nov and Dec**, the peak months.

## Repository structure
```
shopsense-customer-segmentation-powerbi/
├── README.md
├── LICENSE
├── ShopSense_Customer_Segmentation.pbix
├── data/
│   └── Sample_-_Superstore.csv
├── theme/
│   └── ShopSense_Theme.json
├── assets/
│   ├── shopsense_logo.svg
│   └── background.png
├── images/
│   └── dashboard.png
└── docs/
    └── dax_measures.md
```

## How to open the project
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Download `ShopSense_Customer_Segmentation.pbix`.
3. Open it. If Power BI asks for the data location, go to Home, Transform data, Data source settings, and point it at `data/Sample_-_Superstore.csv`.
4. To reuse the colours in another report, import `theme/ShopSense_Theme.json` through View, Themes, Browse for themes.

## Limitations
- The data is a sample dataset covering 2014 to 2017, so findings illustrate the method and are not claims about a real business.
- RFM thresholds are fixed rules, not statistical clusters. Quintile scoring or k-means would be a natural next step.
- RFM columns are calculated once on the full data, so they do not change when a Year or Region slicer is applied.
- Recency is measured against 31 Dec 2017, the end of the data.

## Author
**[Your Name]**
Data Analyst | Power BI | DAX | SQL
[LinkedIn](https://www.linkedin.com/in/your-profile) | [GitHub](https://github.com/your-username)

## Acknowledgements
Dataset: Sample Superstore, available on Kaggle (https://www.kaggle.com/datasets/vivek468/superstore-dataset-final).
