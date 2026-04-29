# 🚀 Most Important Power BI HOW TOs
# Practical Quick Guide (Interview + Real Work)

---

# 📘 1. How to Import Excel File

```text
Home → Get Data → Excel Workbook
Select file → Open → Load
```

If cleaning needed:

```text
Transform Data
```

---

# 📘 2. How to Import CSV

```text
Home → Get Data → Text/CSV
Select file → Load
```

---

# 📘 3. How to Connect SQL Server

```text
Home → Get Data → SQL Server
Enter Server Name
Database Name (optional)
Import / DirectQuery
Connect
```

---

# 📘 4. How to Open Power Query

```text
Home → Transform Data
```

Used for:

```text
Cleaning
Joins
Unpivot
Grouping
Data shaping
```

---

# 📘 5. How to Remove Duplicates

```text
Power Query →
Select column(s)
Home → Remove Rows → Remove Duplicates
```

---

# 📘 6. How to Remove Blank Rows

```text
Power Query →
Home → Remove Rows → Remove Blank Rows
```

---

# 📘 7. How to Change Data Type

```text
Select column →
Top left datatype icon →
Text / Whole Number / Decimal / Date
```

---

# 📘 8. How to Rename Columns

```text
Double click column header
```

or

```text
Right click → Rename
```

---

# 📘 9. How to Split Column

Example:

```text
Ravi Kumar
```

to:

```text
Ravi | Kumar
```

Steps:

```text
Select column →
Transform → Split Column → By Delimiter
```

---

# 📘 10. How to Merge Columns

```text
Select columns →
Transform → Merge Columns
```

---

# 📘 11. How to Unpivot Columns

When months are columns:

| Product | Jan | Feb |

Convert to rows.

```text
Select Product column →
Transform → Unpivot Other Columns
```

---

# 📘 12. How to Pivot Column

Rows to columns:

```text
Select column →
Transform → Pivot Column
Choose values column
Aggregation = Sum
```

---

# 📘 13. How to Group By

```text
Select Region →
Transform/Home → Group By
```

Use:

```text
Sum Sales
Count Rows
Average Sales
```

---

# 📘 14. How to Fill Down

```text
Select column →
Transform → Fill → Down
```

Used for blank repeated headers.

---

# 📘 15. How to Add Index Column

```text
Add Column → Index Column → From 1
```

---

# 📘 16. How to Merge Queries (Join Tables)

```text
Home → Merge Queries
Choose Table 1 + Table 2
Select common columns
Choose Join Type
OK
```

---

# 📘 17. How to Append Queries (Union Rows)

```text
Home → Append Queries
Choose tables
OK
```

---

# 📘 18. How to Close & Load Data

```text
Home → Close & Apply
```

---

# 📘 19. How to Create Relationship

```text
Model View →
Drag Customer ID from Customers to Sales
```

Usually:

```text
One-to-Many
Single Direction
```

---

# 📘 20. How to Create Date Table

```DAX
Dates =
CALENDAR(DATE(2026,1,1), DATE(2026,12,31))
```

Create via:

```text
Modeling → New Table
```

---

# 📘 21. How to Mark as Date Table

```text
Select Dates table →
Table Tools → Mark as Date Table →
Choose Date column
```

---

# 📘 22. How to Create New Measure

```text
Modeling → New Measure
```

Example:

```DAX
Total Sales = SUM(Sales[Sales])
```

---

# 📘 23. How to Create Calculated Column

```text
Modeling → New Column
```

Example:

```DAX
Tax = Sales[Sales] * 0.1
```

---

# 📘 24. How to Create Card Visual

```text
Report View →
Select Card visual →
Drag measure to Values
```

---

# 📘 25. How to Create Bar Chart

```text
Axis = Region
Values = Total Sales
```

---

# 📘 26. How to Create Line Chart

```text
Axis = Month
Values = Total Sales
```

---

# 📘 27. How to Add Slicer

```text
Select Slicer visual
Drag Year / Region
```

---

# 📘 28. How to Sort Month Name Correctly

If Jan, Feb wrong order:

Create:

```DAX
Month No = MONTH(Dates[Date])
```

Then:

```text
Select Month Name column →
Column Tools → Sort by Column →
Month No
```

---

# 📘 29. How to Filter Top 5 Customers

```text
Select visual →
Filters Pane →
Customer Name →
Top N →
Top 5 by Total Sales →
Apply
```

---

# 📘 30. How to Show Drill Through

```text
Create new page
Drag Region into Drill-through field
```

Then right click region on main page.

---

# 📘 31. How to Add Back Button

```text
Insert → Buttons → Back
```

---

# 📘 32. How to Create Tooltip Page

```text
New Page →
Page Size = Tooltip
Allow use as tooltip = On
```

---

# 📘 33. How to Apply Dynamic Title

Create measure:

```DAX
Title =
"Sales Dashboard - " &
SELECTEDVALUE(Customers[Region], "All Regions")
```

Then:

```text
Title → fx → Field Value
```

---

# 📘 34. How to Conditional Format Color

Create color measure:

```DAX
IF([Growth %] >= 0,"Green","Red")
```

Apply:

```text
Data label color → fx
```

---

# 📘 35. How to Reset Filters

```text
Set default state →
View → Bookmarks →
Add Bookmark →
Insert Button →
Action = Bookmark
```

---

# 📘 36. How to Open Mobile Layout

```text
View → Mobile Layout
```

---

# 📘 37. How to Publish Report

```text
Home → Publish
Choose Workspace
```

---

# 📘 38. How to Refresh Data

Manual:

```text
Home → Refresh
```

Published:

```text
Schedule Refresh in Power BI Service
```

---

# 📘 39. How to Export Data

```text
Visual → More Options (...) →
Export Data
```

---

# 📘 40. How to Fix Slow Report

```text
Reduce visuals
Optimize DAX
Use star schema
Remove unused columns
Use summary tables
```

---

# 🚀 Most Important DAX HOW TOs

## Total Sales

```DAX
Total Sales = SUM(Sales[Sales])
```

## YTD

```DAX
YTD = TOTALYTD([Total Sales], Dates[Date])
```

## Previous Month

```DAX
Prev Month =
CALCULATE([Total Sales], PREVIOUSMONTH(Dates[Date]))
```

## Rank

```DAX
Rank =
RANKX(ALL(Customers[Name]), [Total Sales], , DESC)
```

---

# 📌 Golden Rule

```text
Power BI job = Import → Clean → Model → Measure → Visualize → Share
```