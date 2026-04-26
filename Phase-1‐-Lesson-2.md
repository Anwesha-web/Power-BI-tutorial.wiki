# 🚀 Power BI Phase 1 — Lesson 2  
# Power BI Charts Deeply Explained (Beginner to Practical)

---

# 📘 Why Learn Charts Properly?

In Power BI, charts are used to convert numbers into insights.

Example:

```text
Excel rows = hard to understand
Power BI chart = easy decisions
```

Companies expect you to choose the **right chart for the right problem**.

---

# 🎯 In This Lesson You Will Learn

✅ Bar Chart  
✅ Column Chart  
✅ Line Chart  
✅ Pie / Donut Chart  
✅ Card KPI  
✅ Table  
✅ Matrix  
✅ Slicer  
✅ When to use each chart  
✅ Real examples  
✅ Step-by-step practice

---

# 📁 Use Same File

```text
student_marks.xlsx
```

Load it in Power BI.

---

# 📊 1. Bar Chart

## Best For:

Comparing categories horizontally.

Examples:

- Student vs Math Marks  
- Product vs Sales  
- Region vs Revenue

---

## Why Use Bar Instead of Column?

When names are long:

```text
North East Region
South West Region
```

Bar chart fits labels better.

---

## Build Step-by-Step

1. Report View  
2. Click blank area  
3. Select **Clustered Bar Chart**  
4. Drag:

- Student → Y Axis
- Math → X Values

---

## Output:

```text
Neha   █████████
Pooja  ████████
Ravi   ███████
```

---

# 📈 2. Column Chart

## Best For:

Vertical comparison.

Examples:

- Student vs Science
- Month vs Sales
- Branch vs Customers

---

## Build Steps

1. Click blank area  
2. Select **Clustered Column Chart**  
3. Drag:

- Student → X Axis
- Science → Values

---

# 📉 3. Line Chart

## Best For:

Trend over time.

Examples:

- Monthly sales
- Daily visitors
- Quarterly profit

---

## Important Rule

Use line chart mostly when X-axis has:

```text
Date / Month / Year
```

---

## Build Practice

Create sample data:

| Month | Sales |
|------|------|
| Jan | 10 |
| Feb | 14 |
| Mar | 18 |
| Apr | 15 |

Use:

- Month → X Axis  
- Sales → Y Axis

---

# 🍩 4. Pie Chart / Donut Chart

## Best For:

Share of total.

Examples:

- Region contribution %
- Product category %
- Expense split %

---

## Example:

```text
Math = 80
Science = 75
English = 90
```

Shows subject share.

---

## Warning

Do not use pie chart with many categories.

Bad:

```text
20 students in pie chart ❌
```

Good:

```text
3 subjects ✅
```

---

# 🧾 5. Card KPI

## Best For:

Single important number.

Examples:

- Total Sales
- Avg Marks
- Total Students
- Profit %

---

## Build Steps

1. Select Card visual  
2. Drag:

```text
Average Math
```

---

# 📋 6. Table Visual

## Best For:

Detailed rows.

Examples:

- Student + Total Marks
- Orders list
- Customer transactions

---

## Build Steps

1. Select Table visual  
2. Drag:

- Student
- Total Marks

---

# 🧮 7. Matrix Visual

## Best For:

Pivot table style summary.

Examples:

- Region vs Product sales
- Department vs Month performance

---

## Difference

## Table:

Normal rows list

## Matrix:

Grouped summary with rows + columns

---

# 🎛️ 8. Slicer

## Best For:

Interactive filtering.

Example:

Select:

```text
Neha
```

All visuals show only Neha.

---

## Build Steps

1. Select Slicer visual  
2. Drag:

```text
Student
```

---

# 📌 Which Chart to Use? (Golden Rule)

| Need | Use |
|------|-----|
| Compare categories | Bar / Column |
| Trend over time | Line |
| Share of total | Pie / Donut |
| One KPI number | Card |
| Detailed rows | Table |
| Summary cross-tab | Matrix |
| Filtering | Slicer |

---

# 🏢 Real Company Examples

## Sales Team

- Monthly sales → Line chart
- Region sales → Bar chart
- Total revenue → Card

## HR Team

- Department headcount → Column chart
- Attrition % → Card

## Finance

- Expense split → Donut chart

---

# ❌ Common Beginner Mistakes

## Wrong:

Monthly sales in Pie chart ❌

## Correct:

Monthly sales in Line chart ✅

---

## Wrong:

50 customers in Pie chart ❌

## Correct:

Top 10 customers in Bar chart ✅

---

# 🧪 Practice Task

Using student_marks.xlsx create:

1. Math → Bar chart  
2. Science → Column chart  
3. Avg Math → Card  
4. Total Marks → Table  
5. Student → Slicer

---

# 💼 Interview Question

## Q: When would you use a line chart?

### Answer:

To show trends over time such as monthly sales, yearly revenue, or daily traffic.

---

# 🚀 Next Lesson

# Phase 1 Lesson 3 — Filters, Slicers & Interactions Mastery

You’ll learn:

✅ Visual filter  
✅ Page filter  
✅ Report filter  
✅ Multi-select slicer  
✅ Sync slicers  
✅ How charts affect each other

Say:

```text
Next Lesson
```