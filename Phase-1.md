# 🚀 Power BI Phase 1 — Lesson 1  
# Beginner Foundation + Step-by-Step Dashboard Project

---

# 📘 What is Power BI?

Power BI is a Microsoft tool used to:

✅ Convert raw data into dashboards  
✅ Create charts and reports  
✅ Track KPIs  
✅ Analyze business trends  
✅ Share reports with management  

### Simple Meaning:

- **Excel** = Spreadsheet tool  
- **Power BI** = Dashboard + Reporting Tool  

---

# 🏢 Where Companies Use Power BI

Used for:

- Sales Dashboard  
- Finance Reports  
- HR Reports  
- Customer Insights  
- Inventory Tracking  
- Executive MIS Reports  

---

# 🖥️ Step 1: Install Power BI Desktop

1. Open browser  
2. Search **Power BI Desktop Download**  
3. Install Microsoft Power BI Desktop  
4. Open software  

---

# 🧭 Step 2: Understand Power BI Screen

When Power BI opens:

## Left Side Icons

1️⃣ **Report View** → Build charts / dashboard page  
2️⃣ **Table View** (older name: Data View) → View rows and create columns  
3️⃣ **Model View** → Relationships between tables  

---

## Right Side Panels (Inside Report View)

### Fields / Data Pane

Shows tables and columns

### Visualizations Pane

Used for charts, cards, tables

### Filters Pane

Used for filtering

---

# 📁 First Practice Project: Student Marks Dashboard

We will use this sample data:

| Student | Math | Science | English |
|--------|------|---------|--------|
| Ravi   | 80   | 75      | 90 |
| Neha   | 95   | 88      | 91 |
| Amit   | 60   | 70      | 65 |
| Pooja  | 85   | 92      | 87 |
| John   | 72   | 68      | 74 |

---

# 📄 Step 3: Create Excel File

Open Excel

Type above data

Save file as:

```text
student_marks.xlsx
```

---

# 📥 Step 4: Import Excel into Power BI

## Click Step-by-Step:

1. Open Power BI Desktop  
2. Click **Home** tab  
3. Click **Get Data**  
4. Select **Excel Workbook**  
5. Browse and choose:

```text
student_marks.xlsx
```

6. Click **Open**  
7. Tick sheet name  
8. Click **Load**

✅ Data imported

---

# 📘 Important Before Dashboard: What is DAX?

DAX stands for:

```text
Data Analysis Expressions
```

It is the formula language used in Power BI.

Just like Excel uses:

```text
=SUM(A1:A10)
```

Power BI uses:

```DAX
SUM(Sheet1[Math])
```

---

# 🎯 Why DAX is Used

Used for:

✅ Totals  
✅ Averages  
✅ Percentages  
✅ Rankings  
✅ Growth %  
✅ KPIs  
✅ Dynamic calculations with filters  

---

# 📌 Where DAX is Used

1. **Measures** → Dynamic calculations  
2. **Calculated Columns** → Row-wise new columns  
3. **Calculated Tables** → New tables

---

# 📘 Basic DAX Syntax Structure

## Column Reference

```DAX
TableName[ColumnName]
```

Example:

```DAX
Sheet1[Math]
```

---

## Function Syntax

```DAX
FUNCTION(argument1, argument2)
```

Example:

```DAX
SUM(Sheet1[Math])
```

---

## Create Formula

```DAX
Total Math = SUM(Sheet1[Math])
```

Left side = Formula Name  
Right side = Logic

---

# 📘 Most Important Basic DAX Functions

## SUM

```DAX
SUM(Sheet1[Math])
```

## AVERAGE

```DAX
AVERAGE(Sheet1[Math])
```

## COUNT

```DAX
COUNT(Sheet1[Math])
```

## COUNTA

```DAX
COUNTA(Sheet1[Student])
```

## MAX

```DAX
MAX(Sheet1[Math])
```

## MIN

```DAX
MIN(Sheet1[Math])
```

---

# 📘 Measure vs Column (Very Important)

## Measure

Dynamic result changes with filters.

```DAX
Total Math = SUM(Sheet1[Math])
```

---

## Calculated Column

Stored row by row.

```DAX
Total Marks = [Math] + [Science] + [English]
```

---

# 📊 Step 5: Create Total Students Card

## Goal:

Show total students count

## Steps:

1. Go to **Report View**  
2. Click blank area on canvas  
3. In Visualizations pane click **Card** icon  
4. Drag **Student** column into card  

## Result:

```text
5
```

---

# 📈 Step 6: Create Math Marks Bar Chart

## Steps:

1. Stay in Report View  
2. Click blank area  
3. Select **Clustered Bar Chart**  
4. Drag **Student** to Axis  
5. Drag **Math** to Values  

---

# 📉 Step 7: Create Science Column Chart

## Steps:

1. Click blank area  
2. Choose **Clustered Column Chart**  
3. Drag **Student** to Axis  
4. Drag **Science** to Values  

---

# 🧮 Step 8: Create Average Math Measure

## What We Are Doing

Creating dynamic formula using DAX.

## Click:

Modeling → New Measure

Type:

```DAX
Average Math = AVERAGE(Sheet1[Math])
```

Press Enter

---

# 📌 Use It in Card

1. Stay in Report View  
2. Click Card visual  
3. Drag **Average Math**

---

# 🏆 Step 9: Create Total Marks Column

## What We Are Doing

Creating row-wise new column.

## Use Modern Version:

Go to **Table View** (older name: Data View)

## Click:

Table View → New Column

Type:

```DAX
Total Marks = [Math] + [Science] + [English]
```

Press Enter

---

# 📋 Step 10: Show Topper Table

## Important:

Now go back to **Report View**

## Steps:

1. Click **Report View**  
2. Click blank area  
3. In Visualizations pane click **Table Visual** (grid icon)  
4. Drag:

- Student  
- Total Marks

5. Click Total Marks header  
6. Sort Descending

## Result:

Topper appears first

---

# 🎨 Step 11: Beautify Dashboard

## Change Title

1. Click chart  
2. Format pane  
3. Title ON  
4. Rename:

```text
Math Performance
```

## Increase Font

Format → Text Size

## Resize Visual

Drag corners

---

# 📌 Final Dashboard Should Have

✅ Total Students Card  
✅ Average Math Card  
✅ Math Bar Chart  
✅ Science Chart  
✅ Topper Table  

---

# 🧠 Important Terms

## Field

Column names

```text
Student
Math
Science
```

---

## Visual

Any chart/card/table shown on dashboard

---

## Measure

Calculation using DAX

```DAX
Total Math = SUM(Sheet1[Math])
```

---

# 💼 Interview Question

## Q: Why Power BI better than Excel?

### Answer:

- Better dashboards  
- Handles large data  
- Easy filtering  
- Live refresh  
- Interactive reports  

---

# 🧪 Practice Task

Create these yourself:

1. English chart  
2. Average Science card  
3. Top 3 students table  

---

# 📁 If You Want Downloadable Practice File

Say:

```text
Send Downloadable File
```

I’ll generate:

✅ Excel dataset  
✅ Power BI starter file  
✅ Practice tasks  

---

# 🚀 Next Lesson

# Power BI Charts Deeply Explained

- Bar chart  
- Pie chart  
- Line chart  
- Table  
- Matrix  
- KPI card  
- Slicer  

Say:

```text
Next Lesson
```