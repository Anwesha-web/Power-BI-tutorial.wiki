# 🚀 Power BI Phase 3 — Lesson 3 (Rebuilt Simply)
# Date Table from Scratch — What, Why, How

---

# 📘 First Understand Why We Need This

Imagine your sales data:

| Order ID | Date | Sales |
|---------|------|------|
| 1001 | 01-Jan | 1200 |
| 1002 | 03-Jan | 900 |
| 1003 | 07-Jan | 1500 |

Looks okay.

But company asks:

```text
Show January sales
Show Q1 sales
Show Last Month sales
Show YTD sales
Compare this month vs previous month
```

Now problem:

Your sales file only has dates when sales happened.

Missing dates:

```text
02-Jan
04-Jan
05-Jan
06-Jan
```

That creates messy reporting.

---

# 🎯 What Are We Doing?

We are building a **calendar brain** for Power BI.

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

So we create a separate **Calendar Table**.

Also called:

```text
Date Table
```

This table contains every date continuously.

---

# 📊 Example Date Table

| Date | Month | Quarter | Year |
|------|------|---------|------|
| 01-Jan | January | Q1 | 2026 |
| 02-Jan | January | Q1 | 2026 |
| 03-Jan | January | Q1 | 2026 |
| 04-Jan | January | Q1 | 2026 |

Now Power BI understands time properly.

---

# 📌 Why This Helps

Without Date Table:

❌ Missing dates in charts  
❌ Hard to calculate YTD  
❌ Month sorting issues

With Date Table:

✅ Proper monthly reports  
✅ Last month comparison  
✅ Full timeline charts  
✅ Easy filters

---

# 🔹 Step 1: Create Date Table

## In Power BI

1. Go to:

```text
Modeling
```

2. Click:

```text
New Table
```

3. Paste:

```DAX
Dates2 = CALENDAR(DATE(2026,1,1), DATE(2026,12,31))
```

4. Press Enter

---

# 📊 Result

New table:

```text
Dates2
```

with 365 rows.

---

# 🔹 Step 2: Add Month Name

Click:

```text
New Column
```

Paste:

```DAX
Month Name = FORMAT(Dates2[Date], "MMMM")
```

---

# 🔹 Step 3: Add Year

```DAX
Year = YEAR(Dates2[Date])
```

---

# 🔹 Step 4: Add Quarter

```DAX
Quarter = "Q" & FORMAT(Dates2[Date], "Q")
```

---

# 🔹 Step 5: Mark as Date Table

## Steps

1. Select:

```text
Dates2
```

2. Go to:

```text
Table tools
```

3. Click:

```text
Mark as Date Table
```

4. Choose:

```text
Date
```

---

# 📌 Why Important?

Enables proper time intelligence functions.

Examples:

```text
YTD
Previous Month
MTD
QTD
```

---

# 🔹 Step 6: Create Relationship

Go to Model View.

Connect:

```text
Dates2[Date] → Sales[Date]
```

Usually choose:

```text
One-to-Many
Single Direction
```

Meaning:

```text
One date can have many sales rows
```

---

# 🎯 What Do You Do With Date Table?

Use Date table columns in visuals.

---

# 🔥 Use Case 1: Monthly Sales Chart

## Axis:

```text
Dates2[Month Name]
```

## Values:

```text
Sales[Sales]
```

Power BI uses relationship and shows:

```text
January = 3600
```

---

# 🔥 Use Case 2: Year Filter

Use slicer:

```text
Dates2[Year]
```

Choose:

```text
2026
```

Then all charts filter.

---

# 🔥 Use Case 3: Quarterly Sales

Use:

```text
Dates2[Quarter]
```

See:

```text
Q1 Sales
Q2 Sales
```

---

# 🔥 Use Case 4: YTD Sales

Formula meaning:

```text
Jan + Feb + Mar till today
```

Needs Date table.

---

# 🔥 Use Case 5: Show Zero Sales Dates

If no sales on 2 Jan:

Without Date table:

```text
2 Jan missing
```

With Date table:

```text
2 Jan visible with 0
```

---

# 📌 Most Important Realization

You don’t open Date table and manually inspect sales.

Instead:

```text
Use Date table fields in charts, slicers, filters, DAX formulas.
```

---

# 🔹 Step 7: First Time Intelligence Measure

## Total Sales

```DAX
Total Sales = SUM(Sales[Sales])
```

---

## YTD Sales

```DAX
YTD Sales = TOTALYTD([Total Sales], Dates2[Date])
```

---

# 📊 Example

If March selected:

```text
YTD = Jan + Feb + Mar
```

---

# 🔹 Step 8: Previous Month Sales

```DAX
Previous Month Sales =
CALCULATE(
    [Total Sales],
    PREVIOUSMONTH(Dates2[Date])
)
```

---

# 🚀 How to Create Total Sales, YTD Sales & Previous Month Sales (Step-by-Step)

---

# 📘 First Understand What We Are Doing

We are creating **Measures**.

A Measure is a formula that calculates results dynamically.

Example:

```text
If you filter Year = 2026
Measure changes automatically
```

---

# 🎯 Where To Create These?

In Power BI:

```text
Home / Modeling tab → New Measure
```

---

# 🔹 Step 1: Create Total Sales

## Click Steps

1. In right Fields pane, click table:

```text
Sales
```

2. Top ribbon click:

```text
Modeling
```

3. Click:

```text
New Measure
```

4. Formula bar opens on top.

5. Paste:

```DAX
Total Sales = SUM(Sales[Sales])
```

6. Press Enter

---

# 📌 Meaning

```text
Add all sales values
```

Example:

```text
1200 + 900 + 1500 = 3600
```

---

# 🔹 Step 2: Create YTD Sales

## Click Again

1. Modeling  
2. New Measure

Paste:

```DAX
YTD Sales = TOTALYTD([Total Sales], Dates2[Date])
```

Press Enter

---

# 📌 Meaning

YTD = Year To Date

If current month is March:

```text
Jan + Feb + Mar sales
```

If current month is June:

```text
Jan to June sales
```

---

# 📊 Example

| Month | Sales |
|------|------|
| Jan | 1000 |
| Feb | 2000 |
| Mar | 1500 |

Then in March:

```text
YTD = 4500
```

---

# 🔹 Step 3: Create Previous Month Sales

1. Modeling  
2. New Measure

Paste:

```DAX
Previous Month Sales =
CALCULATE(
    [Total Sales],
    PREVIOUSMONTH(Dates2[Date])
)
```

Press Enter

---

# 📌 Meaning

If viewing March:

```text
Shows February Sales
```

If viewing June:

```text
Shows May Sales
```

---

# 🔥 Why Useful?

Business asks:

```text
This month sales?
Last month sales?
Growth vs previous month?
```

This formula helps.

---

# 🎯 How to Use These Measures in Report

## Card Visual

Drag:

```text
Total Sales
```

Shows total amount.

---

## Table Visual

Add:

```text
Dates2[Month Name]
Total Sales
YTD Sales
Previous Month Sales
```

Now you'll see monthly comparison.

---

# 📌 If Formula Bar Not Visible

Go:

```text
View → Formula Bar
```

---

# ❌ Common Errors

## Error: Table not found

Check table name exactly:

```text
Sales
Dates2
```

---

## Error: Column not found

Check:

```text
Sales[Sales]
Dates2[Date]
```

---

## YTD not working

Make sure:

```text
Dates2 marked as Date Table
Relationship exists with Sales
```

---

# 🧪 Practice Now

Create these 3 measures:

```DAX
Total Sales
YTD Sales
Previous Month Sales
```

Then add them in a table visual.

---

# 📌 Golden Rule

```text
Columns store data.
Measures calculate answers.
```
---

# 💼 Real Company Example

Boss asks:

```text
Show monthly trend last 12 months
```

You drag:

```text
Dates2[Month Name]
```

Done.

---

# 🎯 Right Now What Should You Do?

## Build Visual

1. Go to Report View  
2. Insert chart

## Axis:

```text
Dates2[Month Name]
```

## Values:

```text
[Total Sales]
```

Now you’ll FEEL the use.

---

# 📌 Golden Rule

```text
Sales table stores transactions.
Date table stores calendar intelligence.
```

---

# 🚀 Next Lesson

# Phase 3 Lesson 4 — Measures vs Columns (Very Important)

You’ll finally understand:

✅ SUM vs Measure  
✅ Dynamic calculations  
✅ Why DAX exists

Say:

```text
Next Lesson
```