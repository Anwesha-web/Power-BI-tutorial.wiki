# 🚀 Power BI Phase 3 — Lesson 9
# LOOKUPVALUE() (Power BI VLOOKUP)

---

# 📘 Why This Lesson Matters

Sometimes you need to bring a value from another table.

Example:

```text
Bring Region using Customer ID
Bring Product Name using Product ID
Bring Manager Name using Employee ID
```

Usually relationships help.

But sometimes:

```text
No relationship exists
Special lookup needed
Need direct key match
```

That is where:

```text
LOOKUPVALUE()
```

helps.

---

# 🎯 What We Learn

✅ What is LOOKUPVALUE()  
✅ Syntax  
✅ VLOOKUP style logic  
✅ Step-by-step examples  
✅ When to use vs RELATED()

---

# 📊 Example Tables

## Customers

| Customer ID | Customer Name | Region |
|------------|--------------|-------|
| C101 | Ravi | East |
| C102 | Neha | West |
| C103 | Amit | North |

---

## Sales

| Order ID | Customer ID | Sales |
|---------|------------|------|
| 1001 | C101 | 1200 |
| 1002 | C102 | 900 |
| 1003 | C103 | 700 |

---

# 🔹 Part 1: What is LOOKUPVALUE()?

Simple meaning:

```text
Find matching row and return a value
```

Very similar to:

```text
Excel VLOOKUP / XLOOKUP
```

---

# 📌 Syntax

```DAX
LOOKUPVALUE(
    result_column,
    search_column1, search_value1,
    search_column2, search_value2
)
```

---

# 📘 Meaning

```text
Return result_column
where search_column = search_value
```

---

# 🔹 Part 2: Bring Region into Sales Table

## Steps

1. Select:

```text
Sales
```

2. Modeling tab  
3. Click:

```text
New Column
```

4. Paste:

```DAX
Region =
LOOKUPVALUE(
    Customers[Region],
    Customers[Customer ID], Sales[Customer ID]
)
```

5. Press Enter

---

# 📊 Result

| Order ID | Customer ID | Sales | Region |
|---------|------------|------|-------|
| 1001 | C101 | 1200 | East |
| 1002 | C102 | 900 | West |
| 1003 | C103 | 700 | North |

---

# 📘 Meaning

Power BI checks:

```text
Find Sales[Customer ID]
Match in Customers[Customer ID]
Return Customers[Region]
```

---

# 🔹 Part 3: Bring Customer Name

```DAX
Customer Name =
LOOKUPVALUE(
    Customers[Customer Name],
    Customers[Customer ID], Sales[Customer ID]
)
```

---

# 🔹 Part 4: Multiple Conditions Example

```DAX
LOOKUPVALUE(
    Table[Result],
    Table[Key1], Value1,
    Table[Key2], Value2
)
```

# 🔹 LOOKUPVALUE() Multiple Conditions Example

---

# 📘 Why Multiple Conditions?

Sometimes one key is not enough.

Example:

```text
Same Product sold in different Regions
Same Employee in different Years
Same Customer in different Accounts
```

So we match using **2 or more conditions**.

---

# 📊 Example Table: Price Master

| Product ID | Region | Price |
|-----------|-------|------|
| P01 | East | 1200 |
| P01 | West | 1250 |
| P02 | East | 300 |
| P02 | West | 320 |

---

# 📊 Sales Table

| Order ID | Product ID | Region |
|---------|-----------|-------|
| 1001 | P01 | East |
| 1002 | P01 | West |
| 1003 | P02 | East |

---

# 🎯 Goal

Bring correct price into Sales table.

---

# 📌 Formula

```DAX
Price =
LOOKUPVALUE(
    PriceMaster[Price],
    PriceMaster[Product ID], Sales[Product ID],
    PriceMaster[Region], Sales[Region]
)
```

---

# 📘 Meaning

Find row where:

```text
Product ID matches
AND
Region matches
```

Then return:

```text
Price
```

---

# 📊 Result

| Order ID | Product ID | Region | Price |
|---------|-----------|-------|------|
| 1001 | P01 | East | 1200 |
| 1002 | P01 | West | 1250 |
| 1003 | P02 | East | 300 |

---

# 🔹 Another Example: Employee Bonus

## Bonus Table

| Emp ID | Year | Bonus |
|------|------|------|
| E01 | 2025 | 10000 |
| E01 | 2026 | 15000 |
| E02 | 2026 | 12000 |

---

## Formula

```DAX
Bonus =
LOOKUPVALUE(
    BonusTable[Bonus],
    BonusTable[Emp ID], Employees[Emp ID],
    BonusTable[Year], Employees[Year]
)
```

---

# 📌 Golden Rule

```text
One key not enough?
Add more search_column, search_value pairs.
```

---

# 📌 Syntax Pattern

```DAX
LOOKUPVALUE(
    result_column,
    key1, value1,
    key2, value2,
    key3, value3
)
```

Use when one key is not enough.

---

# 🔹 Part 5: LOOKUPVALUE vs RELATED

| Function | Use |
|--------|-----|
| RELATED() | Relationship already exists |
| LOOKUPVALUE() | Direct lookup by matching key |

---

# 📌 Best Practice

If relationship exists:

```text
Prefer RELATED()
```

If no relationship / special case:

```text
Use LOOKUPVALUE()
```

---

# 🔹 Part 6: Real Company Uses

## Banking

```text
Bring branch name from branch table
```

## Retail

```text
Bring product category from product master
```

## HR

```text
Bring manager name using employee ID
```

---

# 🔹 Part 7: Common Errors

## Duplicate matches ❌

If multiple rows match same key, may error or ambiguity.

---

## Wrong data type ❌

Text key vs numeric key mismatch.

---

## Typo in columns ❌

Use exact table/column names.

---

# 🔹 Part 8: Interview Questions

## Q: What is LOOKUPVALUE()?

Returns a value from another table by matching one or more search conditions.

---

## Q: Difference from RELATED()?

RELATED uses model relationship. LOOKUPVALUE performs direct lookup logic.

---

# 🧪 Practice Tasks

Create:

```DAX
Region
Customer Name
```

inside Sales table using LOOKUPVALUE().

---

# 📌 Golden Rule

```text
Need VLOOKUP style result in DAX?
Use LOOKUPVALUE().
```

---

# 🚀 Next Lesson

# Phase 3 Lesson 10 — SUMX() & AVERAGEX()

You’ll learn:

✅ Row by row calculations  
✅ Qty × Price totals  
✅ Weighted logic  
✅ Why X functions are powerful

Say:

```text
Next Lesson
```