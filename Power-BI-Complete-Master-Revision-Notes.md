# 🚀 Power BI Complete Master Revision Notes
# Phase 1 to Phase 5 (Full Detailed Quick Revision)

---

# 📘 POWER BI COMPLETE FLOW

```text
Get Data → Clean Data → Model Tables → Create DAX Measures → Build Dashboard → Publish Insights
```

---

# ✅ Phase 1 — Power BI Basics & Visuals

# 🔹 What is Power BI?

Microsoft Business Intelligence tool used for:

```text
Reporting
Dashboards
Automation
Data Analysis
KPI Monitoring
Decision Making
```

---

# 🔹 Main Components

| Component | Purpose |
|----------|--------|
| Power BI Desktop | Build reports |
| Power BI Service | Publish/share |
| Power Query | Clean data |
| DAX | Calculations |
| Gateway | Refresh on-premise data |

---

# 🔹 Main Views

| View | Use |
|------|-----|
| Report View | Build charts |
| Data View | Inspect tables |
| Model View | Relationships |

---

# 🔹 Import Data

```text
Home → Get Data
```

Sources:

```text
Excel
CSV
SQL Server
Folder
Web
SharePoint
```

---

# 🔹 Important Visuals

| Visual | Use |
|------|-----|
| Card | One KPI |
| Multi-row Card | Many KPIs |
| Table | Rows |
| Matrix | Pivot style |
| Bar/Column | Comparison |
| Line | Trend |
| Combo | Trend + bars |
| Pie/Donut | Share |
| Map | Geography |
| Slicer | Filters |

---

# 🔹 How To Create

## Card

```text
Select Card → Drag measure
```

## Slicer

```text
Select Slicer → Drag Region/Year
```

## Bar Chart

```text
Axis = Region
Values = Sales
```

## Line Chart

```text
Axis = Month
Values = Sales
```

---

# 🔹 Formatting Basics

```text
Format Pane →
Title
Background
Data Labels
Colors
Borders
Padding
```

---

# 🔹 Sorting

```text
Visual → More options → Sort by Sales Desc
```

---

# 🔹 Edit Interactions

Control one slicer affecting visuals.

```text
Format → Edit Interactions
```

---

# 🔹 First Dashboard Example

```text
Cards: Revenue, Orders
Bar: Region Sales
Line: Monthly Trend
Slicer: Year
```

---

# 📌 Interview Line

```text
Built interactive dashboards using KPI cards, charts, slicers and user-driven filters.
```

---

# ✅ Phase 2 — Power Query (Transformation Layer)

# 🔹 Open Power Query

```text
Home → Transform Data
```

---

# 🔹 Common Cleanup

## Remove Duplicates

```text
Select columns → Remove Duplicates
```

## Remove Blank Rows

```text
Home → Remove Rows → Remove Blank Rows
```

## Replace Values

```text
Transform → Replace Values
```

## Trim / Clean Text

```text
Transform → Format → Trim / Clean
```

---

# 🔹 Change Data Types

```text
Whole Number
Decimal
Date
Text
True/False
```

---

# 🔹 Split Columns

```text
Home → Split Column
```

Example:

```text
Full Name → First / Last
```

---

# 🔹 Merge Columns

```text
Transform → Merge Columns
```

---

# 🔹 Pivot / Unpivot

## Wide Data

| Product | Jan | Feb |

## Unpivot

```text
Select Product → Unpivot Other Columns
```

Result:

| Product | Month | Sales |

---

# 🔹 Group By

```text
Select Region → Group By
```

Create:

```text
Total Sales
Count Orders
Average Sales
Max Sales
Min Sales
```

---

# 🔹 Index Column

```text
Add Column → Index Column
```

Use:

```text
Serial No
Custom Sorting
Unique row id
```

---

# 🔹 Fill Down / Fill Up

Messy group headers:

```text
East
null
null
```

Fill Down → East, East, East

---

# 🔹 Conditional Column

```text
If Sales > 1000 = High
Else Low
```

---

# 🔹 Custom Column

```text
Profit = Sales - Cost
Margin = Profit / Sales
```

---

# 🔹 Merge Queries (Join)

```text
Sales + Customers
Sales + Products
```

Join types:

```text
Inner
Left Outer
Right Outer
Full Outer
Anti Join
```

---

# 🔹 Append Queries

```text
Jan Sales + Feb Sales
```

---

# 🔹 Close & Apply

Loads transformed data into model.

---

# 📌 Interview Line

```text
Used Power Query for cleaning, reshaping, joining, appending and business rule transformations.
```

---

# ✅ Phase 3 — Data Modeling + DAX Foundations

# 🔹 Fact vs Dimension

## Fact

```text
Sales
Orders
Transactions
Tickets
```

## Dimension

```text
Customer
Product
Date
Region
Employee
```

---

# 🔹 Star Schema

```text
Center = Fact table
Around = Dimension tables
```

Best model design.

---

# 🔹 Relationships

Example:

```text
Customers[ID] → Sales[Customer ID]
Products[ID] → Sales[Product ID]
Dates[Date] → Sales[Date]
```

Types:

```text
One-to-Many
Many-to-One
One-to-One
Many-to-Many
```

---

# 🔹 Cross Filter Direction

```text
Single = safer
Both = special use cases
```

---

# 🔹 Date Table

```DAX
Dates2 = CALENDAR(DATE(2026,1,1), DATE(2026,12,31))
```

Columns:

```DAX
Month Name = FORMAT(Dates2[Date],"MMMM")
Month No = MONTH(Dates2[Date])
Year = YEAR(Dates2[Date])
Quarter = "Q" & FORMAT(Dates2[Date],"Q")
```

Sort:

```text
Month Name by Month No
```

Mark as Date Table.

---

# 🔹 Measures vs Columns

## Column

```DAX
Tax = Sales[Sales] * 0.1
```

Stored row-wise.

## Measure

```DAX
Total Sales = SUM(Sales[Sales])
```

Dynamic.

---

# 🔹 Filter Context

Measure changes with:

```text
Slicer
Chart row
Page filter
Visual filter
```

---

# 🔹 Row Context

Calculated columns evaluate row by row.

---

# 🔹 Important DAX

## CALCULATE

```DAX
East Sales =
CALCULATE([Total Sales], Customers[Region]="East")
```

## ALL

```DAX
Grand Total =
CALCULATE([Total Sales], ALL(Sales))
```

## REMOVEFILTERS

```DAX
CALCULATE([Total Sales], REMOVEFILTERS(Sales))
```

## RELATED

```DAX
Region = RELATED(Customers[Region])
```

## RELATEDTABLE

```DAX
COUNTROWS(RELATEDTABLE(Sales))
```

## LOOKUPVALUE

```DAX
LOOKUPVALUE(Customers[Region],
Customers[ID], Sales[Customer ID])
```

## SUMX

```DAX
Revenue =
SUMX(Sales, Sales[Qty]*Sales[Price])
```

## AVERAGEX

```DAX
AVERAGEX(Sales, Sales[Qty]*Sales[Price])
```

## VAR / RETURN

```DAX
VAR Rev=[Total Sales]
RETURN Rev
```

## RANKX

```DAX
RANKX(ALL(Customers[Name]), [Total Sales], , DESC)
```

---

# 🔹 Debugging DAX

Check:

```text
Syntax
Relationships
Filter context
Blank vs Zero
Wrong table names
```

---

# 📌 Interview Line

```text
Designed star schema model and created reusable DAX measures for KPIs, ranking and filter logic.
```

---

# ✅ Phase 4 — Advanced KPIs & Time Intelligence

# 🔹 Till-Date Measures

```DAX
YTD = TOTALYTD([Total Sales], Dates2[Date])
MTD = TOTALMTD([Total Sales], Dates2[Date])
QTD = TOTALQTD([Total Sales], Dates2[Date])
```

---

# 🔹 Previous Period

```DAX
Prev Month =
CALCULATE([Total Sales], PREVIOUSMONTH(Dates2[Date]))

Prev Year =
CALCULATE([Total Sales], PREVIOUSYEAR(Dates2[Date]))
```

---

# 🔹 Growth %

```DAX
MoM Growth % =
VAR Cur=[Total Sales]
VAR Prev=[Prev Month]
RETURN DIVIDE(Cur-Prev,Prev)
```

---

# 🔹 Running Total

```DAX
Running Total =
CALCULATE(
[Total Sales],
FILTER(
ALL(Dates2[Date]),
Dates2[Date] <= MAX(Dates2[Date])
))
```

---

# 🔹 Moving Average

```DAX
Moving Avg =
AVERAGEX(
DATESINPERIOD(Dates2[Date], MAX(Dates2[Date]), -3, MONTH),
[Total Sales]
)
```

---

# 🔹 Contribution %

```DAX
Share % =
DIVIDE(
[Total Sales],
CALCULATE([Total Sales], ALL(Sales))
)
```

---

# 🔹 Dynamic Titles

```DAX
Title =
"Sales Dashboard - " &
SELECTEDVALUE(Customers[Region], "All Regions")
```

---

# 🔹 KPI Color Logic

```DAX
IF([Growth %] >=0, "Green", "Red")
```

---

# 🔹 KPI Switch

Selector:

```text
Sales
Profit
Orders
```

```DAX
SWITCH(
SELECTEDVALUE('Selector'[KPI]),
"Sales",[Total Sales],
"Profit",[Profit],
"Orders",[Orders]
)
```

---

# 🔹 Top N

```text
Visual Filter → Top N → Top 5 by Sales
```

---

# 📌 Interview Line

```text
Built YTD, growth, contribution, ranking and dynamic KPI selector dashboards.
```

---

# ✅ Phase 5 — Dashboard Design & Storytelling

# 🔹 Layout Formula

```text
Top = KPI Cards
Middle = Main Charts
Bottom = Details
Left/Top = Filters
```

---

# 🔹 KPI Card Design

Use:

```text
Large number
Small label
Arrow ▲▼
Green/Red color
Rounded clean style
```

---

# 🔹 Slicer Design

Use only needed:

```text
Year
Month
Region
Category
```

Types:

```text
Dropdown
Between
Relative Date
List
```

---

# 🔹 Buttons / Navigation

```text
Insert → Buttons
Page navigation
Back button
```

---

# 🔹 Bookmarks

Use for:

```text
Reset filters
Show/hide panels
Navigation states
```

---

# 🔹 Drill Through

Right click Region → Region Detail Page

---

# 🔹 Tooltips

Hover extra info:

```text
Sales
Profit
Growth
```

Custom tooltip pages supported.

---

# 🔹 Executive Summary Page

```text
Title + Refresh Date
KPI Cards
Trend
Region Chart
Top Customers
Risk Notes
```

---

# 🔹 Mobile Layout

```text
View → Mobile Layout
```

Stack visuals vertically.

---

# 🔹 Publish Ready Checklist

```text
Correct numbers
No blank visuals
Good colors
Sorted months
Fast loading
Readable fonts
Working filters
```

---

# 📌 Interview Line

```text
Designed executive-ready dashboards with storytelling layout, drill-through, mobile view and user-friendly navigation.
```

---

# 🚀 Top 25 DAX to Remember

```DAX
SUM
AVERAGE
COUNTROWS
DISTINCTCOUNT
DIVIDE
CALCULATE
ALL
REMOVEFILTERS
RELATED
LOOKUPVALUE
SUMX
AVERAGEX
VAR
RETURN
RANKX
TOTALYTD
TOTALMTD
TOTALQTD
PREVIOUSMONTH
PREVIOUSYEAR
FORMAT
IF
SWITCH
SELECTEDVALUE
COALESCE
```

---

# 🚀 Real Interview Questions

## Q: Why Power Query?

Data cleaning and shaping before loading.

## Q: Why star schema?

Better performance and easier reporting.

## Q: Difference measure vs column?

Column = stored row values.  
Measure = dynamic calc.

## Q: Why CALCULATE?

Changes filter context.

## Q: Why Date Table?

Time intelligence.

## Q: What makes great dashboard?

Clear KPIs, simple layout, fast filters, strong story.

---

# 🚀 1-Minute Project Speech

```text
I extracted data from Excel/SQL sources, transformed it in Power Query using joins, unpivoting, grouping and cleansing. I designed a star schema model with date, customer and product dimensions, created DAX measures for YTD, MoM growth, contribution %, rankings and KPI switching, then built executive dashboards with drill-through, slicers, tooltips, navigation buttons and mobile layouts for stakeholders.
```

---

# 📌 Golden Rule of Power BI

```text
Clean data first
Model smartly
Calculate correctly
Design clearly
Tell story simply
```