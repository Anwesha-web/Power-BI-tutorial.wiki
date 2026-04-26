# 🚀 Power BI Phase 2 — Lesson 3  
# Append Files, Merge Queries & Folder Automation

---

# 📘 Why This Lesson Matters

In real companies, data rarely comes in one clean file.

You often receive:

```text
Jan_Sales.xlsx
Feb_Sales.xlsx
Mar_Sales.xlsx
```

And separate master files:

```text
Customer_Master.xlsx
Product_Master.xlsx
Region_Master.xlsx
```

Your job is to combine them automatically.

---

# 🎯 In This Lesson You Will Learn

✅ Append Queries (stack rows)  
✅ Merge Queries (join tables)  
✅ Combine files from folder  
✅ Monthly refresh automation  
✅ Real business workflow

---

# 📌 First Understand Difference

| Need | Use |
|------|-----|
| Add rows from same structure files | Append |
| Add columns from matching key | Merge |

---

# 📁 Practice Files

## File 1: Jan_Sales.xlsx

| Order ID | Customer ID | Sales |
|---------|------------|------|
| 1001 | C101 | 1200 |
| 1002 | C102 | 900 |

---

## File 2: Feb_Sales.xlsx

| Order ID | Customer ID | Sales |
|---------|------------|------|
| 1003 | C101 | 1500 |
| 1004 | C103 | 800 |

---

## File 3: Customer_Master.xlsx

| Customer ID | Customer Name | Region |
|------------|--------------|-------|
| C101 | Ravi | East |
| C102 | Neha | West |
| C103 | Amit | North |

---

# 🔹 Part 1: Append Queries

# What is Append?

Combine rows vertically.

```text
Jan rows
+
Feb rows
=
One sales table
```

---

# ✅ Steps

1. Load Jan_Sales and Feb_Sales into Power BI  
2. Home → Transform Data  
3. Power Query → Home tab  
4. Click:

```text
Append Queries
```

5. Choose:

```text
Two Tables
```

6. Select:

```text
Jan_Sales
Feb_Sales
```

7. OK

---

# 📊 Result

| Order ID | Customer ID | Sales |
|---------|------------|------|
| 1001 | C101 | 1200 |
| 1002 | C102 | 900 |
| 1003 | C101 | 1500 |
| 1004 | C103 | 800 |

---

# 🔥 Use Case

Monthly files with same columns.

---

# 🔹 Part 2: Merge Queries

# What is Merge?

Join tables using common key.

Example:

```text
Sales + Customer Master
using Customer ID
```

---

# ✅ Steps

1. Select Sales query  
2. Home → Merge Queries  
3. First table:

```text
Sales
```

4. Second table:

```text
Customer_Master
```

5. Click matching columns in both:

```text
Customer ID
```

6. Join Kind:

```text
Left Outer
```

7. OK

---

# 📌 Expand Added Table

After merge, new column appears with table icon.

Click expand icon.

Choose:

```text
Customer Name
Region
```

---

# 📊 Final Result

| Order ID | Customer ID | Sales | Customer Name | Region |
|---------|------------|------|--------------|-------|
| 1001 | C101 | 1200 | Ravi | East |
| 1002 | C102 | 900 | Neha | West |

---

# 🔥 Most Common Join Types

| Join | Meaning |
|------|--------|
| Left Outer | Keep all sales rows |
| Inner | Only