# 🚀 Power BI Phase 2 — Lesson 2  
# Split Columns, Merge Columns, Replace Values & Conditional Columns

---

# 📘 Why This Lesson Matters

Real company data is often messy like:

```text
Ravi Kumar
East-India
Pending
N/A
```

You need to split, merge, replace, and create logic columns before reporting.

This is daily analyst work.

---

# 🎯 In This Lesson You Will Learn

✅ Split Column  
✅ Merge Columns  
✅ Replace Values  
✅ Conditional Column  
✅ Add Custom Column  
✅ Real business examples

---

# 📁 Practice File

Create Excel file:

| Full Name | Region Code | Status | Sales |
|----------|-------------|--------|------|
| Ravi Kumar | East-01 | Pending | 1200 |
| Neha Paul | West-02 | Done | 900 |
| Amit Das | North-03 | Pending | 0 |
| Pooja Sen | South-04 | Cancelled | 1500 |

Save as:

```text
employee_sales.xlsx
```

---

# 📥 Step 1: Load into Power Query

1. Power BI → Get Data → Excel  
2. Select:

```text
employee_sales.xlsx
```

3. Click:

```text
Transform Data
```

---

# 🔹 1. Split Column

# What is Split Column?

One column becomes multiple columns.

Example:

```text
Ravi Kumar
```

becomes:

```text
Ravi | Kumar
```

---

# 🎯 Use Case 1: Full Name

## Steps:

1. Select **Full Name** column  
2. Transform tab → Split Column  
3. By Delimiter  
4. Choose:

```text
Space
```

5. OK

---

# Result

| Full Name.1 | Full Name.2 |
|------------|------------|
| Ravi | Kumar |
| Neha | Paul |

Rename to:

```text
First Name
Last Name
```

---

# 🎯 Use Case 2: Region Code

Split:

```text
East-01
```

by:

```text
-
```

Result:

```text
East | 01
```

---

# 🔹 2. Merge Columns

# What is Merge?

Combine multiple columns into one.

Example:

```text
Ravi + Kumar = Ravi Kumar
```

---

# Steps

1. Select First Name + Last Name  
2. Transform → Merge Columns  
3. Separator:

```text
Space
```

4. Name:

```text
Employee Name
```

---

# 🔹 3. Replace Values

# What is Replace?

Change one value into another everywhere.

---

# Example 1

```text
Pending → In Progress
```

## Steps:

1. Select Status column  
2. Right click  
3. Replace Values

Find:

```text
Pending
```

Replace With:

```text
In Progress
```

---

# Example 2

```text
0 → null
```

for invalid sales.

---

# 🔹 4. Conditional Column

# What is It?

Create new column using IF logic.

---

# Example:

If Sales > 1000 then High else Low

---

# Steps

1. Add Column tab  
2. Conditional Column

Set:

| Column | Operator | Value | Output |
|-------|----------|------|-------|
| Sales | is greater than | 1000 | High |

Else:

```text
Low
```

---

# Result

| Sales | Category |
|------|----------|
| 1200 | High |
| 900 | Low |
| 1500 | High |

---

# 🔹 5. Custom Column

# What is It?

Write formula manually.

---

# Example

Add Bonus:

```text
Sales * 0.10
```

## Steps

1. Add Column  
2. Custom Column

Formula:

```text
[Sales] * 0.10
```

---

# Result

| Sales | Bonus |
|------|------|
| 1200 | 120 |

---

# 🏢 Real Company Examples

## HR

Split Full Name

## Sales

Split Region Code

## Operations

Replace Pending statuses

## Finance

Create High/Low revenue band

---

# 💼 Interview Questions

## Q: Why use Split Column?

### Answer:

To separate combined fields like full name, city-state, region-code for easier analysis.

---

## Q: Why Conditional Column?

### Answer:

To classify data such as High/Low sales, Risk/No Risk, Active/Inactive.

---

# ❌ Common Beginner Mistakes

## Wrong delimiter selected ❌

Always preview first.

---

## Replacing values in wrong column ❌

Select correct column.

---

## Conditional text mismatch ❌

Check exact spelling.

---

# 🧪 Practice Tasks

1. Split Full Name  
2. Split Region Code  
3. Replace Pending with In Progress  
4. Create Sales Category  
5. Add Bonus column  
6. Close & Apply

---

# 📌 Golden Rule

```text
Split to analyze.
Merge to display.
Replace to standardize.
Conditional columns to classify.
```

---

# 🚀 Next Lesson

# Phase 2 Lesson 3 — Append Files, Merge Queries & Folder Automation

You’ll learn:

✅ Combine monthly files  
✅ Join customer master + sales  
✅ Folder refresh automation  
✅ Real company reporting workflow

Say:

```text
Next Lesson
```