# 🚀 Power BI Phase 2 — Lesson 1  
# Power Query Basics + Data Cleaning from Scratch

---

# 📘 What is Power Query?

Power Query is the **data cleaning and transformation engine** inside Power BI.

Think:

```text
Excel formulas clean after data loads
Power Query cleans before report loads
```

It is used to prepare messy raw data into clean analysis-ready tables.

---

# 🎯 Why Companies Use Power Query

Raw data usually has:

❌ Blank rows  
❌ Duplicate records  
❌ Wrong date formats  
❌ Extra spaces  
❌ Mixed upper/lower case  
❌ Numbers stored as text  
❌ Multiple files to combine  

Power Query fixes these professionally.

---

# 🧠 Why Learn This Before More DAX?

Golden workflow:

```text
Bad data + good DAX = bad report
Clean data + simple DAX = strong report
```

---

# 🎯 In This Lesson You Will Learn

✅ Open Power Query Editor  
✅ Understand panes  
✅ Remove rows  
✅ Remove duplicates  
✅ Change data type  
✅ Trim/Clean text  
✅ Rename columns  
✅ Close & Apply  

---

# 📁 Practice File (Messy Sales Data)

Create Excel file:

| Order ID | Customer Name | Region | Sales | Order Date |
|---------|---------------|--------|------|-----------|
| 1001 | Ravi  | East | 1200 | 1/1/26 |
| 1002 | neha | West | 900 | 01-02-2026 |
| 1002 | neha | West | 900 | 01-02-2026 |
| 1003 |  Amit | North | text | 3 Jan 2026 |
|  | Pooja | South | 1500 | 04/01/2026 |
| 1005 | JOHN | East | 1800 | null |

Save as:

```text
messy_sales.xlsx
```

---

# 📥 Step 1: Import File

1. Open Power BI  
2. Home → Get Data → Excel  
3. Choose:

```text
messy_sales.xlsx
```

4. Click:

```text
Transform Data
```

(Not Load)

---

# 📘 Step 2: Power Query Screen Explained

You will see:

## Left Side

Queries list (tables)

## Center

Data preview rows

## Right Side

Applied Steps

## Top Ribbon

Transform tools

---

# 📌 Why Applied Steps Matter

Every cleaning action gets recorded.

Example:

```text
Source
Changed Type
Removed Duplicates
Renamed Columns
```

Reusable automation.

---

# 🧹 Step 3: Remove Blank Rows

## Example Problem

Blank Order ID row exists.

## Steps

1. Select table  
2. Home → Remove Rows  
3. Remove Blank Rows

---

# 🧹 Step 4: Remove Duplicate Rows

Duplicate:

```text
1002 Neha West 900
```

appears twice.

## Steps

1. Select all columns (Ctrl + A)  
2. Home → Remove Rows  
3. Remove Duplicates

---

# 🔢 Step 5: Change Data Types

## Problem

Sales may be text.

Date mixed formats.

---

## Steps for Sales

1. Click Sales column  
2. Data Type icon (ABC/123)  
3. Choose:

```text
Whole Number
```

or

```text
Decimal Number
```

---

## Steps for Date

1. Click Order Date  
2. Choose:

```text
Date
```

---

# 📌 If Errors Come

Use:

```text
Replace Errors
```

or fix source values.

---

# ✂️ Step 6: Clean Customer Names

Problems:

```text
Ravi__
 Amit
JOHN
neha
```

---

## Trim Spaces

1. Select Customer Name  
2. Transform → Format → Trim

---

## Clean Hidden Characters

Transform → Format → Clean

---

## Proper Case (Optional)

Transform → Format → Capitalize Each Word

Result:

```text
Ravi
Amit
John
Neha
```

---

# 🏷️ Step 7: Rename Columns

Double click column name.

Example:

```text
Customer Name → Customer
Order Date → Date
```

---

# 🔍 Step 8: Filter Null Values

Example Date has null.

1. Click filter icon in Date column  
2. Untick:

```text
null
```

---

# 💾 Step 9: Close & Apply

After cleaning:

1. Home  
2. Click:

```text
Close & Apply
```

Power BI loads clean data model.

---

# 📊 Final Clean Table Should Look Like

| Order ID | Customer | Region | Sales | Date |
|---------|----------|--------|------|------|
| 1001 | Ravi | East | 1200 | valid |
| 1002 | Neha | West | 900 | valid |
| 1003 | Amit | North | fixed |
| 1005 | John | East | 1800 | blank removed/fixed |

---

# 🏢 Real Company Example

Monthly branch files arrive messy.

Power Query steps saved once.

Next month:

```text
Replace file → Refresh
```

Everything auto-cleans.

That is why companies love Power Query.

---

# 💼 Interview Questions

## Q: Why use Transform Data instead of Load?

### Answer:

To clean and shape data before loading into report model.

---

## Q: What are Applied Steps?

### Answer:

Recorded transformations that can be refreshed automatically on new data.

---

## Q: Why remove duplicates?

### Answer:

To avoid inflated totals and wrong reporting.

---

# ❌ Common Beginner Mistakes

## Loading dirty data first ❌

Clean first.

---

## Wrong data types ❌

Dates/numbers break visuals.

---

## Manual Excel cleaning every month ❌

Automate in Power Query.

---

# 🧪 Practice Tasks

1. Create messy_sales.xlsx  
2. Remove duplicates  
3. Convert Sales to number  
4. Clean names  
5. Remove null date rows  
6. Close & Apply

---

# 📌 Golden Rule

```text
Spend more time cleaning than charting.
Good reports start with good data.
```

---

# 🚀 Next Lesson

# Phase 2 Lesson 2 — Split Columns, Merge Columns, Replace Values, Add Conditional Columns

You’ll learn advanced cleaning used in real jobs.

Say:

```text
Next Lesson
```