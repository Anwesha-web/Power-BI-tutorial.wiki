# 🚀 Power BI Phase 2 — Lesson 5  
# Group By, Aggregations & KPI Summary Tables

---

# 📘 Why This Lesson Matters

Raw transaction data has many rows.

Example:

| Order ID | Region | Product | Sales |
|---------|--------|--------|------|
| 1001 | East | Laptop | 1200 |
| 1002 | East | Mouse | 300 |
| 1003 | West | Laptop | 900 |

Management does **not** want raw rows.

They want:

```text
Total Sales by Region
Order Count
Average Sales
Top Product
```

That is where **Group By** is used.

---

# 🎯 In This Lesson You Will Learn

✅ Group By basics  
✅ Sum totals  
✅ Count rows  
✅ Average values  
✅ Multi-aggregation tables  
✅ KPI summary creation

---

# 📁 Practice File

Create Excel file:

| Order ID | Region | Product | Sales |
|---------|--------|--------|------|
| 1001 | East | Laptop | 1200 |
| 1002 | East | Mouse | 300 |
| 1003 | West | Laptop | 900 |
| 1004 | North | Keyboard | 700 |
| 1005 | East | Laptop | 1500 |
| 1006 | West | Mouse | 400 |

Save as:

```text
sales_summary.xlsx
```

---

# 📥 Step 1: Import to Power Query

1. Power BI → Get Data → Excel  
2. Select:

```text
sales_summary.xlsx
```

3. Click:

```text
Transform Data
```

---

# 🔹 Part 1: What is Group By?

Combine rows based on category and summarize.

Example:

```text
East rows combined
West rows combined
```

---

# 🔹 Part 2: Total Sales by Region

## Steps

1. Select **Region** column  
2. Home / Transform tab → **Group By**

---

## In Popup

### Group By:

```text
Region
```

### New Column Name:

```text
Total Sales
```

### Operation:

```text
Sum
```

### Column:

```text
Sales
```

Click OK.

---

# 📊 Result

| Region | Total Sales |
|-------|------------|
| East | 3000 |
| West | 1300 |
| North | 700 |

---

# 🔹 Part 3: Count Orders by Region

Open Group By again.

### Operation:

```text
Count Rows
```

---

# 📊 Result

| Region | Order Count |
|-------|------------|
| East | 3 |
| West | 2 |
| North | 1 |

---

# 🔹 Part 4: Average Sales by Region

### Operation:

```text
Average
```

Column:

```text
Sales
```

---

# 📊 Result

| Region | Avg Sales |
|-------|----------|
| East | 1000 |
| West | 650 |
| North | 700 |

---

# 🔹 Part 5: Advanced Group By (Multiple Metrics)

Use **Advanced** option in Group By popup.

Add:

1. Total Sales = Sum Sales  
2. Order Count = Count Rows  
3. Avg Sales = Average Sales

---

# 📊 Final KPI Table

| Region | Total Sales | Order Count | Avg Sales |
|-------|------------|------------|----------|
| East | 3000 | 3 | 1000 |
| West | 1300 | 2 | 650 |
| North | 700 | 1 | 700 |

---

# 🔹 Part 6: Group By Product

Use Product column.

Find top-selling product totals.

---

# 📊 Example

| Product | Total Sales |
|--------|------------|
| Laptop | 3600 |
| Mouse | 700 |
| Keyboard | 700 |

---

# 🏢 Real Company Use Cases

## Sales Team

Sales by Region

## Finance

Average order value

## Operations

Order volume by branch

## HR

Employees by department

---

# 💼 Interview Questions

## Q: What is Group By in Power Query?

### Answer:

Used to summarize rows into totals, counts, averages by categories before loading data.

---

## Q: Why use Group By in Power Query instead of report visual?

### Answer:

Pre-aggregates data, improves model efficiency, creates reusable summary tables.

---

## Q: Count Rows vs Count Column?

### Answer:

Count Rows counts records. Count column counts non-null values in selected column.

---

# ❌ Common Beginner Mistakes

## Grouping wrong column ❌

Choose category field like Region/Product.

---

## Summing text column ❌

Use numeric columns only.

---

## Forgetting Advanced option ❌

Use for multiple KPIs.

---

# 🧪 Practice Tasks

1. Group by Region → Total Sales  
2. Group by Region → Order Count  
3. Group by Product → Total Sales  
4. Create advanced KPI table  
5. Load into Power BI

---

# 📌 Golden Rule

```text
Raw rows for detail.
Group By for management summary.
```

---

# 🚀 Next Lesson

# Phase 2 Lesson 6 — Index Column, Fill Down/Up & Running Serial Logic

You’ll learn:

✅ Add serial numbers  
✅ Fill missing categories  
✅ Carry forward values  
✅ Real messy file cleanup tricks

Say:

```text
Next Lesson
```