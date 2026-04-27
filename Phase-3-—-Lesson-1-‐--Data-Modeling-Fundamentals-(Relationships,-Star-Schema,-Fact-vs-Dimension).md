# 🚀 Power BI Phase 3 — Lesson 1  
# Data Modeling Fundamentals (Relationships, Star Schema, Fact vs Dimension)

---

# 📘 Why Data Modeling Matters

Many beginners import tables and build charts immediately.

Then problems happen:

❌ Wrong totals  
❌ Duplicate counts  
❌ Filters not working  
❌ Slow dashboards  
❌ Confusing fields everywhere  

Good **Data Modeling** fixes this.

---

# 🎯 In This Lesson You Will Learn

✅ What is Data Modeling  
✅ Relationships  
✅ Fact Table  
✅ Dimension Table  
✅ Star Schema  
✅ One-to-Many  
✅ Single vs Both filter direction  
✅ Common mistakes

---

# 📌 What is Data Modeling?

It means organizing multiple tables so they work together logically.

Example:

```text
Sales table
Customer table
Product table
Date table
```

Connected using keys.

---

# 🏢 Real Company Example

A company stores:

## Transactions

| Order ID | Date | Customer ID | Product ID | Sales |
|---------|------|------------|-----------|------|
| 1001 | 01-Jan | C101 | P01 | 1200 |
| 1002 | 02-Jan | C102 | P02 | 900 |
| 1003 | 03-Jan | C101 | P03 | 1500 |

---

## Customers

| Customer ID | Customer Name | Region |
|------------|---------------|-------|
| C101 | Ravi | East |
| C102 | Neha | West |
| C103 | Amit | North |

---

## Products

| Product ID | Product Name | Category |
|-----------|--------------|---------|
| P01 | Laptop | Electronics |
| P02 | Mouse | Accessories |
| P03 | Keyboard | Accessories |

---

## Dates

| Date | Month | Quarter | Year |
|------|------|--------|------|
| 01-Jan | Jan | Q1 | 2026 |

---

# 🔹 What is a Fact Table?

Large table containing measurable transactions.

Examples:

- Sales  
- Orders  
- Payments  
- Clicks  
- Tickets  

---

# 📊 Example Fact Table

| Order ID | Customer ID | Product ID | Date | Sales |
|---------|------------|-----------|------|------|
| 1001 | C101 | P01 | 01-Jan | 1200 |

---

# 🔹 What is a Dimension Table?

Smaller lookup table describing the fact table.

Examples:

- Customer names  
- Product categories  
- Region names  
- Calendar dates  

---

# 📊 Example Dimension Tables

## Customer Dimension

| Customer ID | Customer Name | Region |
|------------|---------------|-------|
| C101 | Ravi | East |

## Product Dimension

| Product ID | Product Name | Category |
|-----------|--------------|---------|
| P01 | Laptop | Electronics |

---

# 🔹 What is a Relationship?

A connection between two tables using common key columns.

Example:

```text
Sales[Customer ID] → Customers[Customer ID]
Sales[Product ID] → Products[Product ID]
Sales[Date] → Dates[Date]
```

---

# 🔹 How to Create Relationships in Power BI

## Steps

1. Load all tables  
2. Go to:

```text
Model View
```

3. Drag:

```text
Sales[Customer ID]
```

to:

```text
Customers[Customer ID]
```

4. Repeat for Product and Date.

---

# 📊 Final Model Looks Like

```text
Customers
    |
Products — Sales — Dates
```

Sales is center table.

---

# 🔹 What is Star Schema?

Best-practice model where:

✅ One central fact table  
✅ Multiple surrounding dimension tables  

Looks like a star.

```text
         Customers
             |
Products --- Sales --- Dates
             |
         Stores
```

---

# 🎯 Why Star Schema Best

✅ Fast queries  
✅ Easier DAX  
✅ Clean fields list  
✅ Better filtering  
✅ Industry standard

---

# 🔹 One-to-Many Relationship

Most common relationship.

Example:

```text
One Customer → Many Sales Rows
```

```text
Customers (1) → Sales (*)
```

Because one customer can place many orders.

---

# 🔹 Filter Direction

Controls how filters move between tables.

---

## Single Direction (Recommended)

```text
Dimension → Fact
```

Example:

```text
Customers filters Sales
```

Safe and fast.

---

## Both Direction

```text
Dimension ↔ Fact
```

Use only when needed.

Can create confusion or performance issues.

---

# 📌 Example

Select Region slicer:

```text
East
```

Then Sales table shows only East customers.

---

# 🔹 Common Beginner Mistakes

## Importing one giant flat table ❌

Hard to manage.

---

## Duplicate keys in dimension ❌

Customer ID repeated in Customers table.

---

## Wrong data types ❌

Text ID in one table, number ID in another.

---

## Using Both direction everywhere ❌

Can cause ambiguity.

---

## No Date table ❌

Time intelligence becomes weak.

---

# 🏢 Real Company Models

## Retail

Fact:

```text
Sales
```

Dimensions:

```text
Customer
Product
Store
Date
```

---

## Banking

Fact:

```text
Transactions
```

Dimensions:

```text
Customer
Account
Branch
Date
```

---

## HR

Fact:

```text
Attendance
```

Dimensions:

```text
Employee
Department
Date
```

---

# 💼 Interview Questions

## Q: What is Star Schema?

### Answer:

A model with one central fact table connected to multiple dimension tables.

---

## Q: Fact vs Dimension?

### Answer:

Fact stores transactions/measures. Dimension stores descriptive attributes.

---

## Q: Why relationships important?

### Answer:

They enable correct filtering, aggregations, and combining multiple tables.

---

## Q: Single vs Both filter direction?

### Answer:

Single is preferred for simplicity/performance. Both only for special scenarios.

---

# 🧪 Practice Tasks

1. Create Sales, Customer, Product tables  
2. Build relationships  
3. Make Sales by Region chart  
4. Make Sales by Category chart  
5. Test slicer using Region

---

# 📌 Golden Rule

```text
Good dashboards start with good models.
Bad models create bad reports.
```

---

# 🚀 Next Lesson

# Phase 3 Lesson 2 — Cardinality, Many-to-Many & Cross Filter Direction Deep Dive

Say:

```text
Next Lesson
```