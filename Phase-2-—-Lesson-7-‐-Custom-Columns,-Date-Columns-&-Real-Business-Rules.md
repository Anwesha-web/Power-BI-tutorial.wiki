# 🚀 Power BI Phase 2 — Lesson 7  
# Conditional Columns, Custom Columns, Date Columns & Real Business Rules

---

# 📘 Why This Lesson Matters

In real projects, raw data is rarely enough.

You often need to create:

```text
Profit
Margin %
Ageing Days
Month Name
Risk Flag
Weekend Indicator
High / Low Sales Band
Region Category
```

These business logic columns are best created in **Power Query** before loading data.

---

# 🎯 In This Lesson You Will Learn

✅ Conditional Columns  
✅ Custom Columns  
✅ Profit / Margin logic  
✅ Date-based Columns  
✅ IF / ELSE rules  
✅ Sales categories  
✅ Risk flags  
✅ Real business transformations

---

# 📁 Practice File

Create Excel file:

| Order ID | Customer | Region | Sales | Cost | Order Date | Due Date |
|---------|----------|--------|------|------|-----------|---------|
| 1001 | Ravi | East | 1200 | 800 | 01-01-2026 | 05-01-2026 |
| 1002 | Neha | West | 900 | 700 | 02-01-2026 | 03-01-2026 |
| 1003 | Amit | North | 1500 | 950 | 03-01-2026 | 10-01-2026 |
| 1004 | Pooja | South | 700 | 650 | 04-01-2026 | 06-01-2026 |
| 1005 | John | East | 2200 | 1400 | 05-01-2026 | 12-01-2026 |

Save as:

```text
business_rules.xlsx
```

---

# 📥 Step 1: Import to Power Query

1. Power BI → Get Data → Excel  
2. Select:

```text
business_rules.xlsx
```

3. Click:

```text
Transform Data
```

---

# 🔹 Part 1: Conditional Column (Sales Band)

# Goal

```text
If Sales > 1000 then High else Low
```

---

# ✅ Steps

1. Add Column tab  
2. Click:

```text
Conditional Column
```

3. New Column Name:

```text
Sales Band
```

4. Rule:

| Column | Operator | Value | Output |
|------|----------|------|-------|
| Sales | is greater than | 1000 | High |

Else:

```text
Low
```

---

# 📊 Result

| Customer | Sales | Sales Band |
|---------|------|-----------|
| Ravi | 1200 | High |
| Pooja | 700 | Low |

---

# 🔹 Part 2: Multi-Level Sales Category

# Goal

```text
> 1800 = Premium
> 1000 = Medium
Else Low
```

---

# ✅ Steps

Use Conditional Column with multiple clauses.

---

# 📊 Result

| Sales | Category |
|------|----------|
| 2200 | Premium |
| 1500 | Medium |
| 700 | Low |

---

# 🔹 Part 3: Custom Column (Profit)

# Goal

```text
Profit = Sales - Cost
```

---

# ✅ Steps

1. Add Column  
2. Click:

```text
Custom Column
```

3. Column Name:

```text
Profit
```

4. Formula:

```text
[Sales] - [Cost]
```

---

# 📊 Result

| Sales | Cost | Profit |
|------|------|-------|
| 1200 | 800 | 400 |

---

# 🔹 Part 4: Margin %

# Goal

```text
Profit / Sales
```

---

# ✅ Add Custom Column

Name:

```text
Margin %
```

Formula:

```text
([Sales] - [Cost]) / [Sales]
```

Then change type to Percentage.

---

# 📊 Result

| Profit | Sales | Margin % |
|-------|------|---------|
| 400 | 1200 | 33.33% |

---

# 🔹 Part 5: Ageing Days

# Goal

Days between Due Date and Order Date

---

# ✅ Add Custom Column

Name:

```text
Ageing Days
```

Formula:

```text
Duration.Days([Due Date] - [Order Date])
```

---

# 📊 Result

| Order Date | Due Date | Ageing Days |
|-----------|---------|------------|
| 01-01 | 05-01 | 4 |

---

# 🔹 Part 6: Month Name / Year / Quarter

## Steps

Select Order Date →

```text
Add Column → Date → Month → Name of Month
Add Column → Date → Year → Year
Add Column → Date → Quarter → Quarter Of Year
```

---

# 📊 Result

```text
January
2026
Q1
```

---

# 🔹 Part 7: Risk Flag

# Goal

If Ageing Days > 5 then High Risk else Normal

---

# ✅ Steps

Add Column → Conditional Column

Rule:

| Column | Operator | Value | Output |
|------|----------|------|-------|
| Ageing Days | is greater than | 5 | High Risk |

Else:

```text
Normal
```

---

# 🔹 Part 8: Weekend Indicator

# Goal

Identify weekend orders.

---

# ✅ Steps

Select Order Date →

```text
Add Column → Date → Day → Day Of Week Name
```

Then classify Saturday / Sunday if needed.

---

# 🔹 Part 9: Region Category

# Goal

East = Zone A, Others = Zone B

---

# ✅ Custom Column Formula

```text
if [Region] = "East" then "Zone A" else "Zone B"
```

---

# 🔹 Part 10: Combine Text

# Goal

Create:

```text
Customer - Region
```

---

# ✅ Formula

```text
[Customer] & " - " & [Region]
```

---

# 🏢 Real Company Examples

## Finance

Profit, Margin %

## Operations

SLA ageing

## Banking

Pending cases older than 7 days

## Retail

Month trends, premium customers

## Logistics

Weekend orders

---

# 💼 Interview Questions

## Q: Conditional Column vs Custom Column?

### Answer:

Conditional Column uses menu-based IF rules. Custom Column uses formulas for advanced logic.

---

## Q: Why create columns in Power Query instead of DAX?

### Answer:

For static row-level transformations done during load, simplifying the model.

---

## Q: Why ageing important?

### Answer:

Used for SLA tracking, overdue tasks, pending cases, receivables.

---

# ❌ Common Beginner Mistakes

## Date columns not converted to Date type ❌

Date formulas fail.

---

## Divide by zero ignored ❌

Check Sales before Margin %.

---

## Using DAX for everything ❌

Simple row logic is often better in Power Query.

---

# 🧪 Practice Tasks

1. Add Sales Band  
2. Add Sales Category  
3. Add Profit  
4. Add Margin %  
5. Add Ageing Days  
6. Add Month Name  
7. Add Risk Flag  
8. Add Region Category  
9. Load report

---

# 📌 Golden Rule

```text
Use Power Query for row logic during load.
Use DAX for dynamic report calculations.
```

---

# 🚀 Next Lesson

# Phase 2 Lesson 8 — Errors, Replace Errors, Data Types & Final Cleanup Tricks

Say:

```text
Next Lesson
```