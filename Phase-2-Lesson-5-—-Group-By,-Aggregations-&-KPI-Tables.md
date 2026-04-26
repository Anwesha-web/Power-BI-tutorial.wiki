# 🚀 Power BI Phase 2 — Lesson 4  
# Pivot, Unpivot & Real Messy Excel Reshaping

---

# 📘 Why This Lesson Matters

Many real Excel files come like this:

| Product | Jan | Feb | Mar |
|--------|----|----|----|
| Laptop | 1200 | 1500 | 1400 |
| Mouse | 300 | 350 | 320 |

Looks okay in Excel, but poor for dashboards.

Power BI prefers:

| Product | Month | Sales |
|--------|------|------|
| Laptop | Jan | 1200 |
| Laptop | Feb | 1500 |

This conversion is called:

```text
Unpivot
```

---

# 🎯 In This Lesson You Will Learn

✅ Pivot vs Unpivot  
✅ Wide to Long format  
✅ Month columns to rows  
✅ Rows to columns  
✅ Real analyst reshaping

---

# 📁 Practice File

Create Excel file:

| Product | Jan | Feb | Mar |
|--------|----|----|----|
| Laptop | 1200 | 1500 | 1400 |
| Mouse | 300 | 350 | 320 |
| Keyboard | 500 | 600 | 550 |

Save as:

```text
monthly_sales.xlsx
```

---

# 📥 Step 1: Import to Power Query

1. Power BI → Get Data → Excel  
2. Select:

```text
monthly_sales.xlsx
```

3. Click:

```text
Transform Data
```

---

# 🔹 Part 1: What is Unpivot?

Convert many columns into rows.

From:

| Product | Jan | Feb | Mar |

To:

| Product | Month | Sales |

---

# ✅ Steps to Unpivot Month Columns

## Method Best Practice

1. Select **Product** column only  
2. Right-click Product  
3. Choose:

```text
Unpivot Other Columns
```

---

# 📊 Result

| Product | Attribute | Value |
|--------|----------|------|
| Laptop | Jan | 1200 |
| Laptop | Feb | 1500 |
| Laptop | Mar | 1400 |

---

# 🔹 Rename Columns

Rename:

```text
Attribute → Month
Value → Sales
```

---

# 🎯 Why This Method Best?

If future file adds:

```text
Apr
May
```

they auto-unpivot too.

---

# 🔹 Part 2: What is Pivot?

Rows become columns.

Example source:

| Product | Month | Sales |
|--------|------|------|
| Laptop | Jan | 1200 |
| Laptop | Feb | 1500 |

Pivot creates:

| Product | Jan | Feb |

---

# ✅ Steps to Pivot

1. Select **Month** column  
2. Transform → Pivot Column  
3. Values Column:

```text
Sales
```

4. Aggregation:

```text
Sum
```

5. OK

---

# 📊 Result

Rows converted back to month columns.

---

# 🔹 Part 3: Real Company Example

# Survey Data

| Emp | Question | Answer |
|----|---------|-------|
| Ravi | Rating | 5 |
| Ravi | Recommend | Yes |

Pivot gives:

| Emp | Rating | Recommend |

Useful for HR reporting.

---

# 🔹 Part 4: Why Analysts Love Unpivot

Power BI charts need:

```text
Month field
Sales field
```

Then line charts become easy.

---

# 📈 Example Dashboard

Axis:

```text
Month
```

Values:

```text
Sales
```

Legend:

```text
Product
```

Creates trend chart instantly.

---

# 💼 Interview Questions

## Q: Why Unpivot important?

### Answer:

Many Excel files come in wide format. Unpivot converts them into analysis-friendly normalized structure.

---

## Q: Why use Unpivot Other Columns?

### Answer:

It dynamically handles future new month columns during refresh.

---

## Q: When use Pivot?

### Answer:

When converting row categories into separate columns for reporting.

---

# ❌ Common Beginner Mistakes

## Selecting month columns manually ❌

Future new columns won't auto-handle.

Use:

```text
Unpivot Other Columns
```

---

## Wrong aggregation in Pivot ❌

Choose Sum / Count correctly.

---

# 🧪 Practice Tasks

1. Create monthly_sales.xlsx  
2. Unpivot Jan-Feb-Mar  
3. Rename Month / Sales  
4. Build line chart by Month  
5. Pivot back for testing

---

# 📌 Golden Rule

```text
Excel likes wide data.
Power BI likes long data.
Use Unpivot often.
```

---

# 🚀 Next Lesson

# Phase 2 Lesson 5 — Group By, Aggregations & KPI Tables

You’ll learn:

✅ Sum by Region  
✅ Count Orders  
✅ Average Sales  
✅ Top categories  
✅ Real summary tables

Say:

```text
Next Lesson
```