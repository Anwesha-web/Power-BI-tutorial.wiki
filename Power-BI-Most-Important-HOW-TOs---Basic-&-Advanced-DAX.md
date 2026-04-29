# 🚀 Most Important Power BI HOW TOs + Basic & Advanced DAX
# Practical Quick Guide (Interview + Real Work)

---

# 📘 MOST IMPORTANT BASIC DAX

# 🔹 1. SUM()

Adds numeric values.

```DAX
Total Sales = SUM(Sales[Sales])
```

Example:

```text
100 + 200 + 300 = 600
```

---

# 🔹 2. AVERAGE()

Average of values.

```DAX
Avg Sales = AVERAGE(Sales[Sales])
```

---

# 🔹 3. COUNTROWS()

Counts rows.

```DAX
Order Count = COUNTROWS(Sales)
```

If 150 rows:

```text
150
```

---

# 🔹 4. DISTINCTCOUNT()

Counts unique values.

```DAX
Unique Customers =
DISTINCTCOUNT(Sales[Customer ID])
```

---

# 🔹 5. MIN() / MAX()

```DAX
Min Sale = MIN(Sales[Sales])
Max Sale = MAX(Sales[Sales])
```

---

# 🔹 6. DIVIDE()

Safer than `/`

```DAX
Profit % =
DIVIDE([Profit], [Total Sales])
```

---

# 🔹 7. IF()

```DAX
Status =
IF([Total Sales] > 5000, "Good", "Low")
```

---

# 🔹 8. SWITCH()

Multiple conditions.

```DAX
Grade =
SWITCH(
TRUE(),
[Total Sales] > 5000, "A",
[Total Sales] > 3000, "B",
"C"
)
```

---

# 🔹 9. FORMAT()

```DAX
Month Text =
FORMAT(MAX(Dates[Date]), "MMMM")
```

Returns:

```text
January
```

---

# 🔹 10. COALESCE()

Blank to value.

```DAX
Safe Sales =
COALESCE([Total Sales], 0)
```

---

# 📘 MOST IMPORTANT INTERMEDIATE DAX

# 🔹 11. CALCULATE()

Changes filter context.

```DAX
East Sales =
CALCULATE(
[Total Sales],
Customers[Region] = "East"
)
```

---

# 🔹 12. ALL()

Removes filters.

```DAX
Grand Total =
CALCULATE(
[Total Sales],
ALL(Sales)
)
```

---

# 🔹 13. REMOVEFILTERS()

Cleaner alternative.

```DAX
Grand Total =
CALCULATE(
[Total Sales],
REMOVEFILTERS(Sales)
)
```

---

# 🔹 14. FILTER()

Custom filtering.

```DAX
High Sales =
CALCULATE(
[Total Sales],
FILTER(
Sales,
Sales[Sales] > 1000
))
```

---

# 🔹 15. SELECTEDVALUE()

Gets selected slicer value.

```DAX
Chosen Region =
SELECTEDVALUE(
Customers[Region],
"All Regions"
)
```

---

# 🔹 16. VALUES()

Unique visible values.

```DAX
Visible Regions =
COUNTROWS(VALUES(Customers[Region]))
```

---

# 🔹 17. HASONEVALUE()

Checks single selection.

```DAX
Only One Region? =
HASONEVALUE(Customers[Region])
```

---

# 🔹 18. RELATED()

Bring parent table value.

```DAX
Region =
RELATED(Customers[Region])
```

---

# 🔹 19. LOOKUPVALUE()

VLOOKUP style.

```DAX
Region =
LOOKUPVALUE(
Customers[Region],
Customers[Customer ID],
Sales[Customer ID]
)
```

---

# 📘 ADVANCED DAX

# 🔹 20. SUMX()

Row by row then sum.

```DAX
Revenue =
SUMX(
Sales,
Sales[Qty] * Sales[Price]
)
```

Example:

```text
2×100 + 3×200 = 800
```

---

# 🔹 21. AVERAGEX()

Average row logic.

```DAX
Avg Revenue =
AVERAGEX(
Sales,
Sales[Qty] * Sales[Price]
)
```

---

# 🔹 22. RANKX()

Ranking.

```DAX
Customer Rank =
RANKX(
ALL(Customers[Name]),
[Total Sales],
,
DESC
)
```

---

# 🔹 23. VAR / RETURN

Cleaner formulas.

```DAX
Profit % =
VAR Rev = [Total Sales]
VAR Cost = [Total Cost]
RETURN
DIVIDE(Rev - Cost, Rev)
```

---

# 🔹 24. TOPN()

Top rows.

```DAX
TOPN(
5,
Customers,
[Total Sales],
DESC
)
```

---

# 🔹 25. CONCATENATEX()

Combine text rows.

```DAX
Top Regions =
CONCATENATEX(
VALUES(Customers[Region]),
Customers[Region],
", "
)
```

---

# 📘 TIME INTELLIGENCE DAX

# 🔹 26. TOTALYTD()

```DAX
YTD Sales =
TOTALYTD(
[Total Sales],
Dates[Date]
)
```

---

# 🔹 27. TOTALMTD()

```DAX
MTD Sales =
TOTALMTD(
[Total Sales],
Dates[Date]
)
```

---

# 🔹 28. TOTALQTD()

```DAX
QTD Sales =
TOTALQTD(
[Total Sales],
Dates[Date]
)
```

---

# 🔹 29. PREVIOUSMONTH()

```DAX
Prev Month =
CALCULATE(
[Total Sales],
PREVIOUSMONTH(Dates[Date])
)
```

---

# 🔹 30. PREVIOUSYEAR()

```DAX
Prev Year =
CALCULATE(
[Total Sales],
PREVIOUSYEAR(Dates[Date])
)
```

---

# 🔹 31. DATEADD()

Shift dates.

```DAX
Last Month Sales =
CALCULATE(
[Total Sales],
DATEADD(Dates[Date], -1, MONTH)
)
```

---

# 📘 KPI / DASHBOARD DAX

# 🔹 32. Growth %

```DAX
MoM Growth % =
VAR Cur = [Total Sales]
VAR Prev = [Prev Month]
RETURN
DIVIDE(Cur - Prev, Prev)
```

---

# 🔹 33. Contribution %

```DAX
Share % =
DIVIDE(
[Total Sales],
CALCULATE([Total Sales], ALL(Sales))
)
```

---

# 🔹 34. Dynamic Title

```DAX
Title =
"Sales Dashboard - " &
SELECTEDVALUE(
Customers[Region],
"All Regions"
)
```

---

# 🔹 35. KPI Switch

```DAX
Selected KPI =
SWITCH(
SELECTEDVALUE('Selector'[KPI]),
"Sales",[Total Sales],
"Profit",[Profit],
"Orders",[Orders]
)
```

---

# 📘 INTERVIEW FAVORITES

# 🔹 Top 5 Customers

```DAX
Customer Rank =
RANKX(
ALL(Customers[Name]),
[Total Sales],
,
DESC
)
```

Filter:

```text
Rank <= 5
```

---

# 🔹 Running Total

```DAX
Running Total =
CALCULATE(
[Total Sales],
FILTER(
ALL(Dates[Date]),
Dates[Date] <= MAX(Dates[Date])
))
```

---

# 🔹 Moving Average

```DAX
Moving Avg =
AVERAGEX(
DATESINPERIOD(
Dates[Date],
MAX(Dates[Date]),
-3,
MONTH
),
[Total Sales]
)
```

---

# 📌 Golden Rule

```text
Basic DAX = SUM, COUNT, IF
Core DAX = CALCULATE, ALL, FILTER
Advanced DAX = SUMX, RANKX, VAR
Business DAX = YTD, Growth %, Share %
```