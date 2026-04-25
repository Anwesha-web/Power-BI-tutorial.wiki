# Nestlé Client Project Experience  
## 8 Years Experience – Operations Analyst / Business Analyst / Data Analyst  
## FMCG / Supply Chain / Sales Analytics Reporting Version

---

# Project Overview

After working in Travel & Hospitality and Banking domains, I worked for the **Nestlé** client in the **FMCG (Fast-Moving Consumer Goods), Sales Operations, Supply Chain, and Business Intelligence** domain.

The project focused on improving sales reporting, distributor performance, inventory visibility, demand forecasting, supply chain efficiency, trade promotion tracking, and executive dashboards.

As Nestlé is a global consumer goods company, multiple business functions depended on accurate reporting such as:

- Sales Operations  
- Regional Distribution Teams  
- Supply Chain & Logistics  
- Procurement  
- Finance  
- Trade Marketing  
- Customer Service  
- Manufacturing Plants  
- Senior Leadership / Executives  

Data came from multiple systems such as:

- SAP / ERP systems  
- Distributor management systems  
- Sales order platforms  
- Inventory systems  
- Warehouse reports  
- Excel trackers  
- CSV files  
- SQL databases  
- Finance systems  

My role was to manage end-to-end MIS reporting, automate recurring reports, analyze business trends, improve data accuracy, and provide insights for decision-making.

I used **Excel, SQL, Power BI, Power Query, DAX, VBA (where needed), and Python automation**.

---

# My Core Responsibilities (8 Years Level)

- Owned end-to-end MIS and KPI reporting  
- Created sales and supply chain dashboards  
- Performed demand and inventory analysis  
- Automated recurring reports  
- Supported monthly business reviews  
- Tracked distributor performance  
- Improved reporting turnaround time  
- Worked with business stakeholders globally  
- Mentored junior analysts  
- Supported audits and reconciliations  

---

# Daily Responsibilities

## 1. Daily Sales Operations Dashboard

Every morning, I published reports covering:

- Total sales orders received  
- Invoiced orders  
- Pending dispatches  
- Out-of-stock SKUs  
- Distributor sales volume  
- Region-wise revenue  
- Order fill rate  
- Returns / claims  
- Customer escalations  
- Daily target vs actual  

### SQL Example

```sql
SELECT order_date,
       region,
       COUNT(order_id) AS total_orders,
       SUM(net_sales) AS revenue,
       SUM(CASE WHEN dispatch_status='Pending' THEN 1 ELSE 0 END) AS pending_dispatch,
       SUM(CASE WHEN stock_status='OOS' THEN 1 ELSE 0 END) AS out_of_stock
FROM sales_orders
WHERE order_date = CURRENT_DATE
GROUP BY order_date, region;
```

### Excel Final Report Preparation

Used formulas such as:

```excel
=SUMIFS()
=COUNTIFS()
=XLOOKUP()
=IFERROR()
=TEXT()
=TODAY()
=NETWORKDAYS()
```

### Example

```excel
=SUMIFS(Sales,Region,"East")
=COUNTIFS(Status,"Pending")
=XLOOKUP(A2,SKU_Code,Product_Name)
```

---

## 2. Data Quality & Control Checks

Validated:

- Duplicate order IDs  
- Missing customer codes  
- Wrong SKU mapping  
- Negative sales values  
- Invalid delivery dates  
- Dispatch mismatch  
- Duplicate invoices  

### Excel Example

```excel
=COUNTIF(A:A,A2)>1
=ISBLANK(B2)
```

---

## 3. Stakeholder Ad-hoc Requests

Business users often asked:

- Why sales dropped this week?  
- Which region missed target?  
- Which distributor underperformed?  
- Which products are out of stock?  
- Why return rate increased?  

Used SQL extracts + Pivot analysis.

---

# Weekly Responsibilities

## 1. Weekly Business Review Dashboard

Prepared management packs showing:

- Week-on-week sales trend  
- Region performance  
- Distributor ranking  
- Fill rate %  
- Inventory health  
- Return trend  
- Target achievement %  
- Top / low performing SKUs  

### Power BI Dashboard

Created dashboards using:

- KPI cards  
- Line charts  
- Bar charts  
- Slicers  
- Matrix reports  
- Drill-through pages  

### DAX Example

```DAX
Total Sales = SUM(Sales[Net_Sales])
Order Count = COUNTROWS(Sales)
Target Achievement % = DIVIDE([Total Sales],[Sales Target])
Fill Rate % = DIVIDE([Delivered Orders],[Total Orders])
```

---

## 2. Root Cause Analysis

When metrics dropped, I investigated.

### Example Findings:

- Distributor stock shortage  
- Delayed dispatches  
- Forecast mismatch  
- Seasonal demand drop  
- Pricing issues  
- Promotion ended  
- Plant production delays  

Then shared action plans with managers.

---

# Monthly Responsibilities

## 1. Executive MIS Pack

Prepared monthly leadership reports including:

- Total revenue  
- Volume sold  
- Region-wise growth %  
- Gross margin trend  
- Target vs actual  
- Trade promotion impact  
- Inventory aging  
- Forecast next month demand  

---

## 2. Demand Forecasting

Used historical trends to estimate:

- Next month product demand  
- Seasonal spikes  
- Regional replenishment needs  
- Safety stock requirement  

Used Excel Forecast Sheet + Power BI trend visuals.

---

## 3. Reconciliation / Audit Support

Supported finance teams with:

- Sales vs invoice reconciliation  
- Credit note reports  
- Return claims reports  
- Margin variance reports  
- Historical evidence reports  

---

# Nestlé Sales Specific Responsibilities

Worked on analytics such as:

- Sales by category  
- Sales by brand  
- Channel performance  
- Distributor productivity  
- Promotion uplift  
- Return %  
- Market coverage  

### SQL Example

```sql
SELECT brand,
       SUM(net_sales) AS revenue,
       SUM(quantity) AS units_sold
FROM sales_orders
GROUP BY brand;
```

---

# Supply Chain Specific Responsibilities

Worked on operational reporting such as:

- Inventory aging  
- Warehouse stock levels  
- Fill rate %  
- OTIF (On Time In Full)  
- Backorder volume  
- Dispatch delays  
- Plant utilization  

### SQL Example

```sql
SELECT warehouse,
       SUM(stock_qty) AS inventory,
       SUM(CASE WHEN aging_days > 90 THEN stock_qty ELSE 0 END) AS slow_moving_stock
FROM inventory
GROUP BY warehouse;
```

---

# Tools Used

## Excel

Used for:

- Final MIS packs  
- Reconciliation  
- Sales trackers  
- What-if analysis  
- Ad-hoc reporting  

## SQL

Used for:

- Large data extraction  
- Sales trend analysis  
- Supply chain KPIs  
- Historical reporting  
- Joins across systems  

## Power BI

Used for:

- Executive dashboards  
- Regional scorecards  
- Self-service analytics  
- Drill-through reporting  

## Python

Used for repetitive reporting tasks:

```python
import pandas as pd

df = pd.read_csv("sales.csv")
df.drop_duplicates(inplace=True)
df.fillna(0, inplace=True)
```

---

# Automation Improvements Delivered

Previously many reports were manual and time-consuming.

I improved them using:

- Power Query auto-refresh  
- SQL scheduled extracts  
- Power BI dashboards  
- Dynamic templates  
- Standard KPI definitions  
- VBA where required  

### Business Impact

- Reporting time reduced from 5 hours to 1 hour  
- Manual errors reduced significantly  
- Faster business decisions  
- Better inventory visibility  
- Improved sales planning  

---

# Leadership Responsibilities

As an experienced analyst, I also:

- Reviewed junior analysts’ reports  
- Standardized templates  
- Coordinated with IT for source issues  
- Gathered new requirements from stakeholders  
- Presented findings in review meetings  
- Suggested process improvements  

---

# Real Scenario Example

A major product category missed monthly target by **14%**.

I analyzed trends and found:

- Two key regions had stock shortages  
- Dispatch delays from one warehouse  
- Promotion campaign ended mid-month  

I proposed:

- Emergency replenishment plan  
- Temporary stock transfer  
- New trade promotion support  

### Result

- Sales recovered by **9%** next month  
- Fill rate improved from **87% to 96%**

---

# Strong Interview Closing Line

My role was not limited to reporting. I acted as a bridge between operations, supply chain, sales, and management by converting Nestlé business data into insights, automation opportunities, demand visibility, and measurable performance improvements.