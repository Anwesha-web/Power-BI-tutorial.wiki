# 🚀 Important “How To” Questions in Excel, Power BI & Power Query
_With Step-by-Step Answers_

---

# 📗 EXCEL – Important How To Questions

## 1. How to Remove Duplicates in Excel?

### Steps:
1. Select your data table  
2. Go to **Data** tab  
3. Click **Remove Duplicates**  
4. Select columns to check duplicates  
5. Click **OK**

---

## 2. How to Create Drop Down List?

### Steps:
1. Select cells  
2. Go to **Data** tab  
3. Click **Data Validation**  
4. Choose **List**  
5. Select source range  
6. Click **OK**

---

## 3. How to Freeze Top Row?

### Steps:
1. Go to **View** tab  
2. Click **Freeze Panes**  
3. Select **Freeze Top Row**

---

## 4. How to Apply Formula to Entire Column?

### Steps:
1. Write formula in first row  
2. Double-click fill handle  

**OR**

1. Select data  
2. Press **Ctrl + T**  
3. Enter formula once

---

## 5. How to Create Pivot Table?

### Steps:
1. Select data  
2. Click **Insert** → **Pivot Table**  
3. Choose worksheet  
4. Drag fields into Rows / Values / Columns

---

## 6. How to Highlight Duplicate Values?

### Steps:
1. Select column  
2. Home → Conditional Formatting  
3. Highlight Cells Rules  
4. Duplicate Values

---

## 7. How to Lock Formula with `$` Sign?

### Example:

    =A2*$B$1

Press **F4** after selecting cell reference.

---

## 8. How to Use XLOOKUP?

### Formula:

    =XLOOKUP(E2,A:A,B:B,"Not Found")

Find value in E2 from column A and return matching result from column B.

---

# 📘 POWER QUERY – Important How To Questions

## 1. How to Open Power Query?

### Steps:
1. Data tab  
2. Get Data  
3. From Table/Range OR From Excel/CSV

---

## 2. How to Remove Blank Rows?

### Steps:
1. Open Power Query  
2. Home tab  
3. Remove Rows  
4. Remove Blank Rows

---

## 3. How to Remove Duplicates?

### Steps:
1. Select column(s)  
2. Home → Remove Rows  
3. Remove Duplicates  

**OR** Right-click column → Remove Duplicates

---

## 4. How to Split Column?

### Steps:
1. Select column  
2. Transform tab  
3. Split Column  
4. By Delimiter

Example: Name-City split using "-"

---

## 5. How to Merge Two Tables?

### Steps:
1. Home → Merge Queries  
2. Select Table 1  
3. Select Table 2  
4. Choose matching column  
5. Choose Join Type  
6. Expand result

---

## 6. How to Append Tables?

### Steps:
1. Home → Append Queries  
2. Choose tables  
3. Click **OK**

Used when same columns but more rows.

---

## 7. How to Change Data Type?

### Steps:
1. Select column  
2. Home / Transform  
3. Data Type dropdown  
4. Choose Date / Decimal / Whole Number

---

## 8. How to Load Back to Excel?

### Steps:
1. Home  
2. Close & Load

---

# 📙 POWER BI – Important How To Questions

## 1. How to Import Excel Data?

### Steps:
1. Open Power BI Desktop  
2. Home → Get Data  
3. Excel Workbook  
4. Select file  
5. Load

---

## 2. How to Create Bar Chart?

### Steps:
1. Click blank canvas  
2. Choose Bar Chart visual  
3. Drag Category field to Axis  
4. Drag Sales to Values

---

## 3. How to Add Slicer?

### Steps:
1. Click Slicer visual  
2. Drag Region / Month field

Used for filtering dashboard.

---

## 4. How to Create Card KPI?

### Steps:
1. Select Card visual  
2. Drag Sales field

Shows single KPI number.

---

## 5. How to Create Measure?

### Steps:
1. Right click table  
2. New Measure  

### Example:

    Total Sales = SUM(Sales[Amount])

---

## 6. How to Change Chart Title?

### Steps:
1. Select visual  
2. Format pane  
3. Title ON  
4. Change text

---

## 7. How to Create Relationship?

### Steps:
1. Model view  
2. Drag common column from one table to another

Example: CustomerID → Customer Table

---

## 8. How to Publish Report?

### Steps:
1. Home → Publish  
2. Choose workspace  
3. Open Power BI Service

---

# 🔥 Best Topics to Master First

## Excel:
Pivot Table, XLOOKUP, SUMIFS, IF, Tables

## Power Query:
Merge, Append, Split, Remove Duplicates, Refresh

## Power BI:
Charts, Slicer, Card, Measure, Relationships