# 🚀 Power BI Phase 2 — Lesson 8  
# Errors, Replace Errors, Data Types & Final Cleanup Tricks

---

# 📘 Why This Lesson Matters

Real company data is rarely perfect.

You often receive files with:

❌ Error values  
❌ Wrong data types  
❌ Numbers stored as text  
❌ Invalid dates  
❌ Blank rows  
❌ Null values  
❌ Mixed formatting

If not fixed, dashboards break.

---

# 🎯 In This Lesson You Will Learn

✅ Detect Errors  
✅ Remove Errors  
✅ Replace Errors  
✅ Fix Data Types  
✅ Replace Null Values  
✅ Final Production Cleanup Tricks

---

# 📁 Practice File

Create Excel file:

| Order ID | Customer | Sales | Cost | Order Date | Region |
|---------|----------|------|------|-----------|-------|
| 1001 | Ravi | 1200 | 800 | 01-01-2026 | East |
| 1002 | Neha | text | 700 | 32-01-2026 | West |
| 1003 | Amit | 1500 | null | 03-01-2026 | North |
| 1004 | Pooja | 700 | 650 | blank | South |
| 1005 | John | 2200 | 1400 | 05-01-2026 | null |

Save as:

```text
lesson8_errors_data.xlsx
```

---

# 📥 Step 1: Import to Power Query

1. Power BI → Get Data → Excel  
2. Select:

```text
lesson8_errors_data.xlsx
```

3. Click:

```text
Transform Data
```

---

# 🔹 Part 1: Detect Errors

## Example Problems

```text
Sales = text
Order Date = 32-01-2026
```

When type is changed, Power Query shows:

```text
Error
```

---

# ✅ Steps

1. Select Sales column  
2. Change Type → Whole Number

or

1. Select Order Date  
2. Change Type → Date

Rows with bad values show errors.

---

# 🔹 Part 2: Remove Errors

## Steps

1. Select column with errors  
2. Home → Remove Rows  
3. Click:

```text
Remove Errors
```

---

# 📌 Use When

Bad rows should be discarded.

---

# 🔹 Part 3: Replace Errors

## Steps

1. Right click error column  
2. Choose:

```text
Replace Errors
```

3. Enter replacement value:

```text
0
```

or

```text
Unknown
```

---

# 📊 Example

```text
Sales error → 0
```

---

# 🔹 Part 4: Fix Data Types

## Important Types

| Column | Correct Type |
|------|-------------|
| Order ID | Whole Number |
| Sales | Decimal / Whole Number |
| Cost | Decimal / Whole Number |
| Order Date | Date |
| Customer | Text |

---

# ✅ Steps

Click column icon:

```text
ABC123
```

Choose correct type.

---

# 🔹 Part 5: Replace Null Values

## Example

```text
Region = null
```

Replace with:

```text
Unknown
```

---

# ✅ Steps

1. Select Region column  
2. Transform → Replace Values  
3. Replace:

```text
null → Unknown
```

---

# 🔹 Part 6: Remove Blank Rows

## Steps

Home →

```text
Remove Rows → Remove Blank Rows
```

---

# 🔹 Part 7: Trim / Clean Text

For extra spaces / hidden characters.

## Steps

Select Customer →

```text
Transform → Format → Trim
Transform → Format → Clean
```

---

# 🔹 Part 8: Final Cleanup Checklist

Before loading data:

✅ Correct headers  
✅ Correct types  
✅ No errors  
✅ No duplicate rows  
✅ No blank rows  
✅ Nulls handled  
✅ Text cleaned

---

# 🏢 Real Company Examples

## Banking

Bad dates break ageing reports.

## Retail

Text sales values break totals.

## HR

Null department names affect dashboards.

## Finance

Wrong decimal types break calculations.

---

# 💼 Interview Questions

## Q: Difference between Remove Errors and Replace Errors?

### Answer:

Remove Errors deletes bad rows. Replace Errors keeps row but substitutes value.

---

## Q: Why data type important?

### Answer:

Wrong types break calculations, charts, filters, and joins.

---

## Q: What final checks before loading?

### Answer:

Headers, types, nulls, duplicates, errors, formatting.

---

# ❌ Common Beginner Mistakes

## Ignoring automatic type errors ❌

Always inspect errors.

---

## Replacing everything with zero blindly ❌

Understand business meaning first.

---

## Loading dirty data ❌

Clean first.

---

# 🧪 Practice Tasks

1. Convert Sales to number  
2. Convert Order Date to date  
3. Replace sales errors with 0  
4. Replace null Region with Unknown  
5. Remove blank rows  
6. Load cleaned table

---

# 📌 Golden Rule

```text
A beautiful dashboard with dirty data is still a bad dashboard.
```

---

# 🎉 Phase 2 Completed

You now know:

✅ Cleaning  
✅ Split / Merge Columns  
✅ Append / Merge Queries  
✅ Pivot / Unpivot  
✅ Group By  
✅ Fill Down / Index  
✅ Custom Logic  
✅ Error Handling

---

# 🚀 Next Phase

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