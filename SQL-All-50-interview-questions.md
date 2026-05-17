# SQL Interview Questions for Power BI Developer (Complete Preparation)

For Power BI Developer interviews, SQL questions usually focus on:

- Data extraction
- Data cleaning
- Joins
- Aggregations
- Window functions
- CTEs
- Performance optimization
- Real-time business scenarios
- ETL process understanding
- Query writing
- Reporting logic

---

# 1. Basic SQL Interview Questions

---

## Q1. Difference between WHERE and HAVING

### WHERE
Filters rows before aggregation.

```sql
SELECT *
FROM sales
WHERE amount > 1000;
```

### HAVING
Filters after GROUP BY aggregation.

```sql
SELECT customer_id, SUM(amount)
FROM sales
GROUP BY customer_id
HAVING SUM(amount) > 5000;
```

---

## Q2. Difference between DELETE, DROP, and TRUNCATE

| Command | Removes Data | Removes Structure | Rollback |
|---|---|---|---|
| DELETE | Yes | No | Yes |
| TRUNCATE | Yes | No | Limited |
| DROP | Yes | Yes | No |

---

## Q3. Difference between CHAR and VARCHAR

| CHAR | VARCHAR |
|---|---|
| Fixed length | Variable length |
| Faster | Saves space |

---

## Q4. What is Primary Key?

- Uniquely identifies rows
- Cannot contain NULL
- Only one primary key per table

---

## Q5. What is Foreign Key?

Used to maintain relationship between tables.

```sql
orders.customer_id → customers.customer_id
```

---

# 2. JOIN Interview Questions

---

## Q6. Types of Joins

| Join | Purpose |
|---|---|
| INNER JOIN | Matching records |
| LEFT JOIN | All left + matching right |
| RIGHT JOIN | All right + matching left |
| FULL JOIN | All records |
| CROSS JOIN | Cartesian product |
| SELF JOIN | Table joins itself |

---

## Q7. INNER JOIN Example

```sql
SELECT c.customer_name,
       o.order_id
FROM customers c
INNER JOIN orders o
ON c.customer_id = o.customer_id;
```

---

## Q8. LEFT JOIN Example

```sql
SELECT c.customer_name,
       o.order_id
FROM customers c
LEFT JOIN orders o
ON c.customer_id = o.customer_id;
```

Returns customers even without orders.

---

## Q9. Difference between INNER and LEFT JOIN

| INNER | LEFT |
|---|---|
| Only matching | All left records |
| Missing rows removed | Missing rows shown as NULL |

---

## Q10. SELF JOIN Example

```sql
SELECT e1.employee_name,
       e2.employee_name AS manager
FROM employees e1
JOIN employees e2
ON e1.manager_id = e2.employee_id;
```

---

# 3. GROUP BY + Aggregation Questions

---

## Q11. Why GROUP BY is used?

Used for aggregation.

```sql
SELECT department,
       AVG(salary)
FROM employees
GROUP BY department;
```

---

## Q12. Can GROUP BY exist without SELECT column?

Yes.

```sql
SELECT MIN(id)
FROM customers
GROUP BY email;
```

SQL allows grouping columns without showing them in SELECT.

---

## Q13. Difference between COUNT(*) and COUNT(column)

| COUNT(*) | COUNT(column) |
|---|---|
| Counts all rows | Ignores NULLs |

---

## Q14. Find duplicate records

```sql
SELECT email,
       COUNT(*)
FROM customers
GROUP BY email
HAVING COUNT(*) > 1;
```

---

## Q15. Remove duplicate records

```sql
DELETE FROM customers
WHERE id NOT IN (
    SELECT MIN(id)
    FROM customers
    GROUP BY email
);
```
or

```sql
WITH cte AS (
    SELECT *,
           ROW_NUMBER() OVER (
               PARTITION BY email
               ORDER BY id
           ) rn
    FROM customers
)
DELETE FROM cte
WHERE rn > 1;
```

---

# 4. Window Function Interview Questions

Very important for Power BI SQL rounds.

---

## Q16. What are window functions?

Perform calculations without collapsing rows.

Examples:
- ROW_NUMBER
- RANK
- DENSE_RANK
- LEAD
- LAG
- SUM OVER

---

## Q17. ROW_NUMBER Example

```sql
SELECT employee_name,
       salary,
       ROW_NUMBER() OVER (
           ORDER BY salary DESC
       ) rn
FROM employees;
```

---

## Q18. Difference between RANK and DENSE_RANK

| RANK | DENSE_RANK |
|---|---|
| Skips numbers | No skips |

Example:

| Salary | RANK | DENSE_RANK |
|---|---|---|
| 100 | 1 | 1 |
| 100 | 1 | 1 |
| 90 | 3 | 2 |

---

## Q19. Find 2nd highest salary

### Method 1

```sql
SELECT MAX(salary)
FROM employees
WHERE salary < (
    SELECT MAX(salary)
    FROM employees
);
```

### Method 2 (Preferred)

```sql
SELECT salary
FROM (
    SELECT salary,
           DENSE_RANK() OVER (
               ORDER BY salary DESC
           ) rnk
    FROM employees
) x
WHERE rnk = 2;
```

---

## Q20. Running Total

```sql
SELECT order_date,
       sales_amount,
       SUM(sales_amount)
       OVER (
           ORDER BY order_date
       ) running_total
FROM sales;
```

---

## Q21. Rolling Average

```sql
SELECT order_date,
       AVG(sales_amount)
       OVER (
           ORDER BY order_date
           ROWS BETWEEN 2 PRECEDING
           AND CURRENT ROW
       ) rolling_avg
FROM sales;
```

---

# 5. CTE Interview Questions

---

## Q22. What is CTE?

Common Table Expression.

Temporary result set.

```sql
WITH sales_cte AS (
    SELECT *
    FROM sales
    WHERE amount > 1000
)
SELECT *
FROM sales_cte;
```

---

## Q23. Advantages of CTE

- Improves readability
- Reusable logic
- Recursive queries
- Better than nested subqueries

---

# 6. Subquery Interview Questions

---

## Q24. What is subquery?

Query inside another query.

```sql
SELECT *
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

---

## Q25. Correlated vs Non-Correlated Subquery

| Correlated | Non-Correlated |
|---|---|
| Runs per row | Runs once |
| Slower | Faster |

---

## Q26. Correlated Subquery Example

```sql
SELECT employee_name,
       salary
FROM employees e1
WHERE salary > (
    SELECT AVG(salary)
    FROM employees e2
    WHERE e1.department = e2.department
);
```

---

# 7. Real-Time SQL Scenario Questions

---

## Q27. Top 3 customers by sales

```sql
SELECT customer_id,
       SUM(amount) total_sales
FROM sales
GROUP BY customer_id
ORDER BY total_sales DESC
LIMIT 3;
```

---

## Q28. Monthly sales report

```sql
SELECT YEAR(order_date) yr,
       MONTH(order_date) mn,
       SUM(amount) total_sales
FROM sales
GROUP BY YEAR(order_date),
         MONTH(order_date);
```

---

## Q29. Find customers without orders

```sql
SELECT c.customer_name
FROM customers c
LEFT JOIN orders o
ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

---

## Q30. Find repeated transactions

```sql
SELECT customer_id,
       amount,
       COUNT(*)
FROM transactions
GROUP BY customer_id, amount
HAVING COUNT(*) > 1;
```

---

# 8. SQL Performance Optimization Questions

Very important for senior Power BI developer interviews.

---

## Q31. How to optimize SQL query?

### Common answers:
- Use indexes
- Avoid SELECT *
- Use proper joins
- Filter early
- Avoid unnecessary subqueries
- Partition large tables
- Use CTE/window wisely
- Use query execution plan

---

## Q32. What is indexing?

Improves search speed.

```sql
CREATE INDEX idx_customer
ON customers(customer_id);
```

---

## Q33. Clustered vs Non-Clustered Index

| Clustered | Non-Clustered |
|---|---|
| Physically sorts data | Separate structure |
| One per table | Multiple allowed |

---

## Q34. Why SELECT * is bad?

- Pulls unnecessary columns
- Slower
- More memory usage
- Bad for Power BI refresh performance

---

# 9. SQL + Power BI Integration Questions

---

## Q35. Why use SQL when Power Query exists?

SQL handles:
- Large data transformation
- Faster filtering
- Aggregation at source
- Reduced Power BI load

---

## Q36. What transformations do you usually do in SQL before Power BI?

### Common answer:
- Joins
- Aggregations
- Null handling
- Duplicate removal
- Derived columns
- Date formatting
- Filtering old data
- KPI calculations

---

## Q37. Which is better — SQL or DAX?

| SQL | DAX |
|---|---|
| Source-level transformation | Reporting calculations |
| Better for ETL | Better for visuals |

---

## Q38. What is query folding?

Power BI pushes transformations back to SQL source.

Improves performance.

---

## Q39. Difference between Import and DirectQuery

| Import | DirectQuery |
|---|---|
| Faster | Real-time |
| Stores data in PBIX | Queries database live |

---

## Q40. Why SQL knowledge is important for Power BI developers?

Because developers:
- Extract data
- Build datasets
- Create KPIs
- Optimize reports
- Handle ETL logic
- Troubleshoot refresh issues

---

# 10. Advanced SQL Questions

---

## Q41. Difference between UNION and UNION ALL

| UNION | UNION ALL |
|---|---|
| Removes duplicates | Keeps duplicates |
| Slower | Faster |

---

## Q42. What are ACID properties?

- Atomicity
- Consistency
- Isolation
- Durability

---

## Q43. What is normalization?

Dividing large tables into smaller to reduce redundancy.

Normal forms:
- 1NF
- 2NF
- 3NF

---

## Q44. What is denormalization?

Combining tables for faster reads/reporting.

Very common in BI systems.

---

## Q45. What are stored procedures?

Reusable SQL programs.

```sql
CREATE PROCEDURE GetSales
AS
BEGIN
   SELECT * FROM sales;
END;
```

---

# 11. Power BI SQL Process Questions (Very Common)

---

## Q46. Explain end-to-end SQL process in your project

### Sample Answer

> First, I connected Power BI with SQL Server. Then I analyzed business requirements and identified required tables. I used SQL queries for joins, filtering, aggregations, duplicate removal, and KPI calculations. I created optimized datasets and loaded them into Power BI. After that, I built data models, DAX measures, dashboards, and scheduled refreshes. I also optimized queries using indexing and query folding for better report performance.

---

## Q47. How do you handle large datasets?

### Answer
- Use SQL aggregation
- Incremental refresh
- Query folding
- Indexing
- Star schema
- Reduce unnecessary columns
- Use summary tables

---

## Q48. Explain your SQL usage in daily work

### Sample Answer

> I use SQL daily for extracting data from multiple tables, writing joins and aggregations, validating business data, troubleshooting missing records, creating reusable views, handling duplicates and null values, and preparing optimized datasets for Power BI dashboards.

---

# 12. Most Asked SQL Coding Questions

---

## Find nth highest salary

```sql
SELECT salary
FROM (
    SELECT salary,
           DENSE_RANK() OVER (
               ORDER BY salary DESC
           ) rnk
    FROM employees
) x
WHERE rnk = 3;
```

---

## Find employees earning above department average

```sql
SELECT employee_name,
       department,
       salary
FROM employees e1
WHERE salary > (
    SELECT AVG(salary)
    FROM employees e2
    WHERE e1.department = e2.department
);
```

---

## Find latest order per customer

```sql
SELECT *
FROM (
    SELECT *,
           ROW_NUMBER() OVER (
               PARTITION BY customer_id
               ORDER BY order_date DESC
           ) rn
    FROM orders
) x
WHERE rn = 1;
```

---

## Find consecutive login days

```sql
SELECT user_id,
       login_date,
       LAG(login_date)
       OVER (
           PARTITION BY user_id
           ORDER BY login_date
       ) prev_login
FROM logins;
```

---

# 13. HR + Scenario SQL Questions

---

## Q49. Have you optimized a slow query?

### Sample Answer

> Yes. One sales query was taking around 5 minutes because of multiple joins and SELECT *. I optimized it by removing unnecessary columns, adding filters early, using proper indexing, and replacing nested subqueries with CTEs. Query time reduced significantly.

---

## Q50. How do you validate SQL data before dashboarding?

### Answer
- Row count checks
- NULL validation
- Duplicate validation
- Aggregate comparisons
- Reconciliation with source reports
- Business rule validation

---

# Most Important Topics for Power BI SQL Interviews

Focus heavily on:

✅ Joins  
✅ Window functions  
✅ CTE  
✅ Subqueries  
✅ Aggregations  
✅ Performance tuning  
✅ Real-time scenarios  
✅ SQL + Power BI integration  
✅ Query optimization  
✅ Data cleaning  
✅ Ranking queries  
✅ Running totals  
✅ Duplicate handling  
✅ KPI calculations  
✅ Date functions  
✅ Stored procedures  
✅ Views  
✅ Incremental loading concepts