# 🚀 Most Important Excel & DAX Formulas (Nicely Organized)

---

# 📗 EXCEL FORMULAS

# 🔹 Basic Math

### SUM
    =SUM(B2:B10)

### AVERAGE
    =AVERAGE(B2:B10)

### MAX / MIN
    =MAX(B2:B10)
    =MIN(B2:B10)

### ROUND
    =ROUND(B2,2)

---

# 🔹 Logical Formulas

### IF
    =IF(C2>=50,"Pass","Fail")

### Nested IF
    =IF(C2>=90,"A",IF(C2>=75,"B",IF(C2>=50,"C","Fail")))

### IFS
    =IFS(C2>=90,"A",C2>=75,"B",C2>=50,"C",TRUE,"Fail")

### IFERROR
    =IFERROR(A2/B2,0)

### AND / OR
    =IF(AND(B2>=50,C2="Yes"),"Eligible","No")
    =IF(OR(B2>=90,C2="Yes"),"Approved","No")

---

# 🔹 Lookup Formulas

### XLOOKUP
    =XLOOKUP(E2,A:A,B:B,"Not Found")

### VLOOKUP
    =VLOOKUP(E2,A:B,2,FALSE)

### INDEX + MATCH
    =INDEX(B:B,MATCH(E2,A:A,0))

### Two Way Lookup
    =INDEX(B2:F10,MATCH(H2,A2:A10,0),MATCH(H3,B1:F1,0))

---

# 🔹 Sum / Count Formulas

### SUMIF
    =SUMIF(A:A,"East",C:C)

### SUMIFS
    =SUMIFS(C:C,A:A,"East",B:B,"Laptop")

### COUNTIF
    =COUNTIF(A:A,"Yes")

### COUNTIFS
    =COUNTIFS(A:A,"East",B:B,">5000")

### AVERAGEIFS
    =AVERAGEIFS(C:C,A:A,"East")

---

# 🔹 Text Formulas

### CONCAT
    =A2&" "&B2

### TEXTJOIN
    =TEXTJOIN(",",TRUE,A2:A5)

### LEFT / RIGHT / MID
    =LEFT(A2,3)
    =RIGHT(A2,4)
    =MID(A2,2,5)

### LEN
    =LEN(A2)

### TRIM
    =TRIM(A2)

### UPPER / LOWER / PROPER
    =UPPER(A2)
    =LOWER(A2)
    =PROPER(A2)

---

# 🔹 Date Formulas

### TODAY / NOW
    =TODAY()
    =NOW()

### DAY / MONTH / YEAR
    =DAY(A2)
    =MONTH(A2)
    =YEAR(A2)

### EOMONTH
    =EOMONTH(A2,0)

### DATEDIF
    =DATEDIF(A2,B2,"Y")

---

# 🔹 Dynamic Array Formulas (Excel 365)

### FILTER
    =FILTER(A2:C100,C2:C100>5000)

### SORT
    =SORT(A2:C20,3,-1)

### UNIQUE
    =UNIQUE(A2:A100)

### SORT + FILTER
    =SORT(FILTER(A2:C100,B2:B100="East"),3,-1)

---

# 🔥 Advanced Excel Formulas

### Running Total
    =SUM($B$2:B2)

### Rank Highest First
    =RANK(B2,$B$2:$B$20,0)

### Top Employee Name
    =INDEX(A2:A20,MATCH(MAX(B2:B20),B2:B20,0))

### Multi Criteria Lookup
    =INDEX(C:C,MATCH(1,(A:A=H2)*(B:B=H3),0))

### Duplicate Check
    =IF(COUNTIF(A:A,A2)>1,"Duplicate","Unique")

### Last Non Blank Value
    =LOOKUP(2,1/(A:A<>""),A:A)

### Extract Before Dash
    =LEFT(A2,FIND("-",A2)-1)

### Extract After Dash
    =RIGHT(A2,LEN(A2)-FIND("-",A2))

### Financial Year
    =IF(MONTH(A2)>=4,YEAR(A2)&"-"&YEAR(A2)+1,YEAR(A2)-1&"-"&YEAR(A2))

---

# 📙 DAX FORMULAS (Power BI)

# 🔹 Basic Measures

### Total Sales
    Total Sales = SUM(Sales[Amount])

### Total Quantity
    Total Qty = SUM(Sales[Qty])

### Average Sales
    Avg Sales = AVERAGE(Sales[Amount])

### Orders Count
    Orders = COUNTROWS(Sales)

### Unique Customers
    Customers = DISTINCTCOUNT(Sales[CustomerID])

---

# 🔹 Calculated Logic

### Profit
    Profit = SUM(Sales[Sales]) - SUM(Sales[Cost])

### Profit %
    Profit % = DIVIDE(SUM(Sales[Profit]),SUM(Sales[Amount]),0)

### Safe Division
    Margin = DIVIDE([Profit],[Total Sales],0)

---

# 🔹 CALCULATE Formulas

### East Region Sales
    East Sales =
    CALCULATE(
        SUM(Sales[Amount]),
        Sales[Region]="East"
    )

### Laptop Sales
    Laptop Sales =
    CALCULATE(
        SUM(Sales[Amount]),
        Sales[Product]="Laptop"
    )

---

# 🔹 Time Intelligence

### YTD Sales
    YTD Sales =
    TOTALYTD(
        SUM(Sales[Amount]),
        Calendar[Date]
    )

### Previous Month Sales
    Prev Month =
    CALCULATE(
        SUM(Sales[Amount]),
        PREVIOUSMONTH(Calendar[Date])
    )

### Previous Year Sales
    Prev Year =
    CALCULATE(
        [Total Sales],
        SAMEPERIODLASTYEAR(Calendar[Date])
    )

### YoY Growth %
    YoY % =
    DIVIDE(
        [Total Sales]-[Prev Year],
        [Prev Year],
        0
    )

---

# 🔹 Ranking

### Customer Rank
    Rank Customer =
    RANKX(
        ALL(Sales[Customer]),
        [Total Sales]
    )

### Product Rank
    Rank Product =
    RANKX(
        ALL(Sales[Product]),
        [Total Sales]
    )

---

# 🔹 Conditional DAX

### Sales Status
    Sales Status =
    IF([Total Sales]>100000,"Good","Low")

### Multi Condition
    Grade =
    SWITCH(
        TRUE(),
        [Total Sales]>200000,"A",
        [Total Sales]>100000,"B",
        "C"
    )

---

# 🔥 Must Master First

## Excel:
XLOOKUP, IF, SUMIFS, INDEX MATCH, FILTER, UNIQUE, Pivot support formulas

## DAX:
SUM, CALCULATE, DIVIDE, YTD, SAMEPERIODLASTYEAR, RANKX, SWITCH