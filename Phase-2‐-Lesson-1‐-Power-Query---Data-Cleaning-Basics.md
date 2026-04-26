# 🚀 Power BI Phase 2 — Lesson 1  
# Power Query Data Cleaning from scratch

---

# 📘 What is Power Query?

Power Query is the **data cleaning + transformation engine** in Power BI.

Used to:

✅ Clean messy files  
✅ Remove duplicates  
✅ Fix data types  
✅ Standardize text  
✅ Filter bad rows  
✅ Automate monthly refresh

---

# 🎯 Why Correct Order Matters

Wrong order can cause:

❌ Errors  
❌ Wrong rows removed  
❌ Duplicate issues  
❌ Type conversion failures

Correct order saves time.

---

# 📁 Practice File

Create Excel file:

| Order ID | Customer Name | Region | Sales | Order Date |
|---------|---------------|--------|------|-----------|
| 1001 | Ravi  | East | 1200 | 01-01-2026 |
| 1002 | neha | West | 900 | 01-02-2026 |
| 1002 | neha | West | 900 | 01-02-2026 |
| 1003 |  Amit | North | text | 03-01-2026 |
| null | Pooja | South | 1500 | 04-01-2026 |
| 1005 | JOHN | East | 1800 | null |

Save as:

```text
messy_sales.xlsx
```

---

# 📥 Step 1: Import to Power Query

1. Power BI → Home  
2. Get Data → Excel  
3. Select:

```text
messy_sales.xlsx
```

4. Click:

```text
Transform Data
```

---

# 🧭 Correct Cleaning Serial Order

```text
1. Promote Headers
2. Rename Columns
3. Trim / Clean Text
4. Set Data Types
5. Handle Errors
6. Remove Null Key Rows
7. Remove Duplicates
8. Close & Apply
```

---

# 🔹 Step 2: Promote Headers

If first row became data:

```text
Home / Transform → Use First Row as Headers
```

---

# 🔹 Step 3: Rename Columns

Rename clearly:

```text
Customer Name → Customer
Order Date → Date
```

---

# 🔹 Step 4: Trim / Clean Text

## Why?

Fix:

```text
Ravi__
 Amit
JOHN
neha
```

---

## Steps

Select **Customer** column:

```text
Transform → Format → Trim
Transform → Format → Clean
Transform → Format → Capitalize Each Word
```

---

# Result

```text
Ravi
Amit
John
Neha
```

---

# 🔹 Step 5: Set Data Types

| Column | Type |
|------|------|
| Order ID | Whole Number |
| Customer | Text |
| Region | Text |
| Sales | Whole Number / Decimal |
| Date | Date |

---

## Steps

Click column → Data Type icon.

---

# 🔹 Step 6: Handle Errors

## Problem

Sales has:

```text
text
```

after converting to number = Error

---

## Fix Options

### Best for practice:

Select Sales →

```text
Replace Errors → null
```

### Alternative:

```text
Replace Errors → 0
```

---

# 🔹 Step 7: Remove Null Key Rows

# Remove Null Order ID

## Steps

Order ID filter ▼

Choose:

```text
Remove Empty
```

or untick null.

---

# Remove Null Date

## Steps

Date filter ▼

Choose:

```text
Remove Empty
```

or untick null.

---

# Meaning

Removes incomplete rows like:

```text
Pooja (null Order ID)
John (null Date)
```

---

# 🔹 Step 8: Remove Duplicates

Duplicate row:

```text
1002 Neha West 900
```

---

## Steps

1. Select all columns  
2. Home → Remove Rows  
3. Remove Duplicates

---

# 🔹 Step 9: Close & Apply

```text
Home → Close & Apply
```

Loads clean data into model.

---

# 📊 Expected Final Clean Data

| Order ID | Customer | Region | Sales | Date |
|---------|----------|--------|------|------|
| 1001 | Ravi | East | 1200 | 01-01-2026 |
| 1002 | Neha | West | 900 | 01-02-2026 |
| 1003 | Amit | North | null | 03-01-2026 |

(If Sales error replaced with null)

---

# 🏢 Why This Order Is Best

## Clean Text Before Duplicates

So:

```text
neha
Neha
NEHA
```

becomes same first.

---

## Set Types Before Filtering Dates

Date logic works properly.

---

## Remove Duplicates Near End

After data is standardized.

---

# 💼 Interview Questions

## Q: Why Power Query over Excel manual cleaning?

### Answer:

It records reusable steps and automates future monthly refreshes.

---

## Q: Why remove duplicates last?

### Answer:

After text cleanup and standardization to catch true duplicates accurately.

---

## Q: What if number conversion creates errors?

### Answer:

Use Replace Errors, fix source values, or remove invalid rows.

---

# ❌ Common Mistakes

## Remove duplicates too early ❌

May miss duplicates due to casing/spaces.

---

## Wrong data types ❌

Dates and numbers break later logic.

---

## Manual monthly cleanup in Excel ❌

Use reusable Power Query steps.

---

# 🧪 Practice Tasks

1. Build messy_sales.xlsx  
2. Follow exact serial order  
3. Keep Amit as null Sales  
4. Remove Pooja + John  
5. Remove duplicate Neha  
6. Close & Apply

---

# 📌 Golden Rule

```text
Standardize first.
Validate second.
Filter bad rows third.
Deduplicate near the end.
```

---

# 🚀 Next Lesson

# Phase 2 Lesson 2 — Split Columns, Merge Columns, Replace Values, Conditional Columns

Say:

```text
Next Lesson
```