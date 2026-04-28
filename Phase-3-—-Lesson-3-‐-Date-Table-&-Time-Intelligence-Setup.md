# 🚀 Power BI Phase 3 — Lesson 3  
# Date Table & Time Intelligence Setup

---

# 📘 Why This Lesson Matters

Many beginners use the **Sales Date column directly** in charts.

That works sometimes, but causes problems:

❌ Missing months in charts  
❌ Wrong YTD totals  
❌ Poor month sorting  
❌ Weak time comparisons  
❌ Messy models

Professional Power BI reports use a dedicated **Date Table**.

---

# 🎯 In This Lesson You Will Learn

✅ What is a Date Table  
✅ Why not use Sales Date directly  
✅ Create Calendar Table  
✅ Add Year / Month / Quarter  
✅ Month sorting  
✅ Mark as Date Table  
✅ Intro to Time Intelligence

---

# 📌 What is a Date Table?

A separate table containing **every date continuously**.

Example:

| Date | Year | Month | Quarter |
|------|------|-------|--------|
| 01-Jan-2026 | 2026 | January | Q1 |
| 02-Jan-2026 | 2026 | January | Q1 |
| 03-Jan-2026 | 2026 | January | Q1 |

---

# 🏢 Why Companies Use It

We are building a calendar brain for Power BI.
Instead of random sales dates, we give Power BI a full calendar.

Why?

Because business asks:

```text
This month sales?
Last month sales?
YTD sales?
Quarterly sales?
Sales in March?
```

A company may have no sales on Sunday.

If you use Sales table dates only:

```text
Sunday disappears from charts
```

Date Table keeps all dates.

---

# 🔹 Part 1: Create Date Table Using DAX

## Steps

1. Modeling tab  
2. Click:

```text
New Table
```

3. Enter:

```DAX
Dates = CALENDAR(DATE(2026,1,1), DATE(2026,12,31))
```

Press Enter.

---

# 📊 Result

New table with all dates from Jan 1 to Dec 31.

---

# 🔹 Part 2: Add Year Column

## Steps

Select Dates table → New Column:

```DAX
Year = YEAR(Dates[Date])
```

---

# 🔹 Part 3: Add Month Name

```DAX
Month Name = FORMAT(Dates[Date], "MMMM")
```

Result:

```text
January
February
```

---

# 🔹 Part 4: Add Month Number

```DAX
Month No = MONTH(Dates[Date])
```

Needed for sorting.

---

# 🔹 Part 5: Add Quarter

```DAX
Quarter = "Q" & FORMAT(Dates[Date], "Q")
```

---

# 🔹 Part 6: Sort Month Name Properly

Without sorting:

```text
April
August
December
February
```

Alphabetical wrong order.

---

# ✅ Fix Steps

1. Click `Month Name` column  
2. Column tools → Sort by Column  
3. Choose:

```text
Month No
```

Now:

```text
January, February, March...
```

---

# 🔹 Part 7: Mark as Date Table

## Steps

1. Select Dates table  
2. Table tools → Mark as Date Table  
3. Choose:

```text
Date
```

---

# 📌 Why Important?

Enables proper time intelligence functions.

---

# 🔹 Part 8: Create Relationship

Connect:

```text
Dates[Date] → Sales[Date]
```

Usually:

```text
One-to-Many
Single Direction
```

---

# 🔹 Part 9: First Time Intelligence Measure

## Total Sales

```DAX
Total Sales = SUM(Sales[Sales])
```

---

## YTD Sales

```DAX
YTD Sales = TOTALYTD([Total Sales], Dates[Date])
```

---

# 📊 Example

If March selected:

```text
YTD = Jan + Feb + Mar
```

---

# 🔹 Part 10: Previous Month Sales

```DAX
Previous Month Sales =
CALCULATE(
    [Total Sales],
    PREVIOUSMONTH(Dates[Date])
)
```

---

# 🏢 Real Company Uses

## Finance

YTD revenue

## Retail

Last month vs current month

## HR

Monthly hiring trends

## Banking

Quarterly transactions

---

# 💼 Interview Questions

## Q: Why create Date Table?

### Answer:

To support complete calendar analysis, sorting, and time intelligence.

---

## Q: Why not use Sales Date directly?

### Answer:

Transaction dates may be incomplete or inconsistent.

---

## Q: Why Month Number needed?

### Answer:

To sort month names in correct order.

---

# ❌ Common Beginner Mistakes

## Using Auto Date/Time only ❌

Better to create dedicated Date table.

---

## Forgetting Mark as Date Table ❌

Some functions may misbehave.

---

## Not sorting Month Name ❌

Months show alphabetical order.

---

# 🧪 Practice Tasks

1. Create Dates table  
2. Add Year, Month Name, Month No  
3. Sort Month Name  
4. Mark as Date Table  
5. Relate to Sales  
6. Create YTD Sales

---

# 📌 Golden Rule

```text
Every serious Power BI model should have a Date Table.
```

---

# 🚀 Next Lesson

# Phase 3 Lesson 4 — DAX Measures Deep Dive (CALCULATE, FILTER, ALL)

You’ll learn:

✅ Measures vs Columns  
✅ Filter context  
✅ CALCULATE power  
✅ Dynamic KPIs

Say:

```text
Next Lesson
```