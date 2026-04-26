# 🚀 Power BI Phase 2 — Lesson 7  
# Custom Columns, Date Columns & Real Business Rules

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
```

These business logic columns are built in **Power Query** before loading.

---

# 🎯 In This Lesson You Will Learn

✅ Custom Columns  
✅ Date-based Columns  
✅ Profit / Margin logic  
✅ Conditional Flags  
✅ Real business transformations

---

# 📁 Practice File

Create Excel file:

| Order ID | Customer | Sales | Cost | Order Date | Due Date |
|---------|----------|------|------|-----------|---------|
| 1001 | Ravi | 1200 | 800 | 01-01-2026 | 05-01-2026 |
| 1002 | Neha | 900 | 700 | 02-01-2026 | 03-01-2026 |
| 1003 | Amit | 1500 | 950 | 03-01-2026 | 10-01-2026 |
| 1004 | Pooja | 700 | 650 | 04-01-2026 | 06-01-2026 |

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

# 🔹 Part 1: Custom Column (Profit)

# Goal

```text
Profit = Sales - Cost
```

---

# ✅ Steps

1. Add Column tab  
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

5. OK

---

# 📊 Result

| Sales | Cost | Profit |
|------|------|-------|
| 1200 | 800 | 400 |

---

# 🔹 Part 2: Margin %

# Goal

```text
Profit / Sales
```

---

# ✅ Steps

Add another Custom Column:

Name:

```text
Margin %
```

Formula:

```text
([Sales] - [Cost]) / [Sales]
```

Then change type to Decimal / Percentage later.

---

# 🔹 Part 3: Ageing Days

# Goal

Days between Due Date and Order Date

---

# ✅ Steps

Add Custom Column:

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

# 🔹 Part 4: Month Name

# Goal

Extract month from Order Date

---

# ✅ Steps

1. Select Order Date column  
2. Add Column → Date → Month → Name of Month

---

# Result

```text
January
```

---

# 🔹 Part 5: Year / Quarter

## Steps

Select Order Date →

```text
Add Column → Date → Year → Year
Add Column → Date → Quarter → Quarter Of Year
```

---

# 🔹 Part 6: Risk Flag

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

# 🔹 Part 7: Weekend Flag

# Goal

Identify weekend orders.

---

# Steps

Select Order Date →

```text
Add Column → Date → Day → Day Of Week Name
```

Then classify Saturday/Sunday if needed.

---

# 🏢 Real Company Examples

## Finance

Profit, Margin %

## Operations

SLA ageing

## Banking

Pending cases older than 7 days

## Retail

Month trends

---

# 💼 Interview Questions

## Q: Why create columns in Power Query instead of DAX?

### Answer:

For row-level static transformations done once during load, improving model simplicity.

---

## Q: When use Custom Column?

### Answer:

When logic needs formulas like arithmetic, text combine, durations, business rules.

---

## Q: Why ageing important?

### Answer:

Used for SLA tracking, overdue tasks, pending cases, receivables.

---

# ❌ Common Beginner Mistakes

## Date columns not converted to Date type ❌

Then date formulas fail.

---

## Divide by zero ignored ❌

Check Sales values before Margin %.

---

## Using DAX for everything ❌

Simple row logic often better in Power Query.

---

# 🧪 Practice Tasks

1. Add Profit  
2. Add Margin %  
3. Add Ageing Days  
4. Add Month Name  
5. Add Risk Flag  
6. Load report

---

# 📌 Golden Rule

```text
Use Power Query for row logic during load.
Use DAX for dynamic report calculations.
```

---

# 🚀 Next Lesson

# Phase 3 — Data Modeling in Power BI

You’ll learn:

✅ Relationships  
✅ Star Schema  
✅ Fact vs Dimension  
✅ One-to-many joins  
✅ Why models break

Say:

```text
Start Phase 3
```